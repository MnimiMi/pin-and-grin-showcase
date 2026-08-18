# 📌 Pin & Grin — 3D Voodoo Doll

> Live: **[pin-grin.tell.guru](https://pin-grin.tell.guru)** 
>
> Name a 3D voodoo doll after your problems and stick pins in it. Grudge therapy, now interactive.

> ℹ️ **Portfolio showcase.** This repository presents the architecture and selected
> engineering of a live product. It is **source-available, not open-source** — see
> [LICENSE](./LICENSE). The full working code, assets and infrastructure are private.

---

## What is this?

An interactive **3D voodoo doll** in the browser: a **Vue 3 + three.js (TresJS)** frontend where you
rotate the doll, click to stick pins into the exact spot you clicked (with surface normals, so pins
sit *in* the doll, not on a flat overlay), pick doll designs and backgrounds — backed by a
**Java 21 / Spring Boot** REST API with **PostgreSQL**.

The product is **anonymous-first**: you can torment your doll with zero friction — state lives in
localStorage. Passwordless **magic-link** login then *claims* your anonymous doll — needles and all —
into a real account with multiple doll slots, synced across devices.

---

## Architecture

```mermaid
graph TD
    A[Internet] --> B["Traefik v3<br/>TLS · routing · /api stripprefix"]

    B -->|pin-grin.tell.guru| E["pin-grin-nginx<br/>Vue 3 SPA · TresJS/three.js"]
    B -->|"pin-grin.tell.guru/api"| D["pin-grin-api<br/>Spring Boot · Java 21"]

    E -->|"same-origin /api · Bearer JWT<br/>HttpOnly refresh cookie"| D

    D --> F[("PostgreSQL 17<br/>Flyway migrations")]
    D --> I["Resend<br/>magic-link email"]

    H["autoheal"] -.->|"restarts unhealthy<br/>(actuator on private port)"| D

    style B fill:#7F77DD,color:#fff
    style D fill:#378ADD,color:#fff
    style E fill:#9B59B6,color:#fff
    style F fill:#639922,color:#fff
    style I fill:#D4537E,color:#fff
    style H fill:#555,color:#fff
```

---

## Tech Stack

### Backend
![Java](https://img.shields.io/badge/Java-21_·_virtual_threads-437291?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169e1?logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-migrations-CC0200?logo=flyway&logoColor=white)
![JJWT](https://img.shields.io/badge/JJWT-HS256-000000)
![Bucket4j](https://img.shields.io/badge/Bucket4j_+_Caffeine-rate_limiting-2b5b84)
![Resend](https://img.shields.io/badge/Resend-email-000000?logo=resend&logoColor=white)

### Frontend
![Vue 3](https://img.shields.io/badge/Vue-3-42b883?logo=vue.js&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-build-646cff?logo=vite&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-persisted_state-ffd859?logo=pinia&logoColor=black)
![three.js](https://img.shields.io/badge/three.js-TresJS-000000?logo=threedotjs&logoColor=white)
![i18n](https://img.shields.io/badge/vue--i18n-en·ru·uk-42b883)

### Infrastructure
![Docker](https://img.shields.io/badge/Docker-Compose-2496ed?logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-v3_TLS-FF4500?logo=traefikproxy&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-unprivileged-009639?logo=nginx&logoColor=white)

---

## Services

| Service | URL | Description |
|---|---|---|
| `pin-grin-api` | `pin-grin.tell.guru/api` | Spring Boot REST — auth, dolls, needles, catalog |
| `pin-grin-nginx` | `pin-grin.tell.guru` | Vue 3 SPA + full security-header set |
| `pin-grin-db` | internal only | PostgreSQL 17 (private Docker network) |
| `traefik` | — | Reverse proxy, TLS, `/api` stripprefix |
| `autoheal` | — | Restarts containers that fail their health check |

---

## Engineering highlights

A few problems I found interesting to solve. Snippets below are **trimmed and sanitised** for
illustration — they are not the full implementation.

### 🔄 Refresh-token rotation with a race grace window

Sessions are a 15-minute access JWT (memory only) + a 30-day refresh JWT in an **HttpOnly, Secure,
SameSite=Strict cookie scoped to the auth path**. Every refresh **rotates** the token: the old one
goes into a SHA-256 **denylist** and a fresh pair is issued, so a stolen token dies the moment either
side refreshes.

Naive rotation, however, produces spurious logouts: a double reload, a second tab, or a response cut
off by a timeout all replay the just-rotated token. The fix is a short **grace window** — reuse
within seconds of rotation is a race, reuse later is treated as theft:

```java
RevokedRefreshToken revoked = denylist.findById(tokenHash).orElse(null);
if (revoked != null) {
    if (revoked.getCreatedAt().isBefore(Instant.now().minus(ROTATION_GRACE))) {
        log.warn("Already-used refresh token presented for user {}", userId);
        throw new UnauthorizedException("Refresh token was revoked");   // theft
    }
    // reused seconds after rotation: double reload / second tab / timed-out
    // response — a race, not an attack; forgive and issue a fresh pair
} else {
    denylist.save(revocationOf(tokenHash, userId, claims.getExpiration()));
}
return issueFreshPair(userId);
```

A scheduled job sweeps expired denylist rows daily, so the table doesn't grow forever.

### ✉️ Magic-link login that can't be replayed or enumerated

No passwords. The login link's token is stored **hashed**, is **single-use** (flipped inside the
same transaction — no check-then-use race), expires in 15 minutes, and requesting a new link
invalidates the old ones. The endpoint answers identically whether or not the email has an account,
and is rate-limited **per email and per IP independently** (Bucket4j + Caffeine).

```java
@Transactional
public User verify(String rawToken) {
    MagicLinkToken token = tokens.findByTokenHash(sha256(rawToken))
            .orElseThrow(() -> new UnauthorizedException("Invalid or expired login link"));
    if (token.isUsed() || token.getExpiresAt().isBefore(Instant.now())) {
        throw new UnauthorizedException("Invalid or expired login link");
    }
    token.setUsed(true);   // same transaction as the lookup — no use-twice window
    return token.getUser();
}
```

Email itself is treated as PII: stored **AES-256-GCM encrypted** with an independent
**HMAC-SHA256 hash** for lookups — two separate keys, so the cipher key can rotate without
invalidating every user's lookup hash. Logs only ever see masked addresses.

### 🪤 The nginx `add_header` inheritance trap

Security headers (CSP, HSTS, nosniff, Permissions-Policy…) are set at `server` level — but nginx
**silently drops all of them** in any `location` that adds its own header, because `add_header`
inheritance is all-or-nothing. Static-asset locations set `Cache-Control`, so every such location
must re-include the full set:

```nginx
# add_header inheritance is "all or nothing": one local add_header and every
# server-level header vanishes for this location. Re-include them explicitly.
location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable" always;
    include /etc/nginx/snippets/security-headers.conf;
}
```

Easy to miss, invisible in the browser until you `curl -I` the one path that lost its CSP.

### Other things worth a mention

- **Anonymous-first claim flow** — the whole localStorage doll (needles included) is handed to the
  backend in one `POST /dolls/claim` on first login; returning users get their server doll instead.
- **Catalog as single source of truth** — valid doll designs and backgrounds live in one backend
  catalog served via `GET /catalog`; the frontend derives asset paths by naming convention, and DB
  `CHECK` constraints back the whitelist. Adding a doll design touches one list.
- **Honest 401 vs 403** — a custom `AuthenticationEntryPoint` returns 401 for "not authenticated"
  (Spring's default without form-login is a misleading 403), which is what lets the frontend
  interceptor refresh sessions silently: expired token → 401 → refresh → transparent retry.
- **Zombie-state defence** — persisted client state can outlive a session; on boot, a saved doll id
  without a live session is reset, and needle syncs require live authentication, killing
  401-request loops before they start.
- **Ops hygiene** — actuator health on a **non-published management port** (checked from inside the
  container only), autoheal restarts on unhealthy, virtual threads on, non-root containers.

---

## Security

- Passwordless **magic-link** auth: hashed single-use tokens, short TTL, older links invalidated,
  no account enumeration, per-email **and** per-IP rate limits.
- **JWT** sessions: 15-min access token in memory only; 30-day refresh token in an HttpOnly +
  Secure + SameSite=Strict cookie scoped to the auth path; **rotation on every refresh** with a
  denylist and a short race-grace window.
- Email **encrypted at rest** (AES-256-GCM) + HMAC lookup hash, independent keys, masked in logs.
- Full security-header set (CSP, HSTS, nosniff, Referrer-Policy, Permissions-Policy) on **every**
  response — including the static-asset locations nginx tries to quietly exempt.
- Input whitelisting through a server-side catalog + Bean Validation + DB `CHECK` constraints.
- PostgreSQL on an internal-only Docker network; secrets fail loudly if missing; non-root containers.

---

## Screenshots

All four doll models are original 3D assets made in-house.

| | | | |
|---|---|---|---|
| ![Doll 1](docs/doll1.jpg) | ![Doll 2](docs/doll2.jpg) | ![Doll 3](docs/doll3.jpg) | ![Doll 4](docs/doll4.jpg) |

| Pins up close |
|---|
| ![Needles](docs/needles.jpg) |

---

## What's next

Sharing a doll is the feature being built now. The backend groundwork is in place —
`SecureRandom` share slugs (so public dolls can't be enumerated) and a public read-only
endpoint that leaks no owner data — and the interesting part is the preview: a share link
should unfurl in a messenger with the doll on it.

The plan avoids trusting the client with the image. A canvas screenshot would mean accepting
arbitrary bytes from anyone with `curl`, so the preview is generated **server-side from data
the backend already owns** (design, background, needle coordinates) — the client contributes
nothing to the rendered pixels. Bot-vs-human User-Agent sniffing is skipped too: `/d/{slug}`
routes through the API for everyone, which injects OG tags into the SPA's own `index.html`.

---

## Related

- 📌 [pin-grin.tell.guru](https://pin-grin.tell.guru) — live app
- 🔮 [tell.guru](https://tell.guru) — sibling product, AI tarot
- 🍺 [beer.tell.guru](https://beer.tell.guru) — sibling product, beer prophecies
