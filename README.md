# 📌 Pin & Grin: a 3D voodoo doll

> Live: **[pin-grin.tell.guru](https://pin-grin.tell.guru)**
>
> Name a 3D voodoo doll after your problems and stick pins in it. Grudge therapy, now interactive.

> ℹ️ **Portfolio showcase.** This repository shows the architecture and some of the engineering of a live product. It is **source-available, not open-source**: see [LICENSE](./LICENSE). The snippets are trimmed from the real code. The full code and the 3D assets are private.

---

## What it is

A 3D voodoo doll in the browser. You turn it around, click, and a pin goes in exactly where you clicked. The pin sits *in* the doll, along the surface, not on a flat overlay.

There are four dolls, each with its own name and its own pins. You can share yours with a link. The doll has a few things to say, but I'll let you find those yourself.

Everything lives in your browser. There is no server with data and no accounts.

**An architectural decision.** The first version had a Java backend: Spring Boot, PostgreSQL, magic-link sign-in and refresh-token rotation. It let you keep your doll across devices. But the doll had no real use for persistent user data, and the backend was most of the moving parts. So I moved the app fully client-side. The backend version is kept on a separate branch.

---

## Architecture

```mermaid
graph TD
    A[Internet] --> B["Traefik<br/>reverse proxy · TLS"]
    B -->|pin-grin.tell.guru| N["pin-grin-nginx<br/>static Vue build"]
    N --> U["Browser<br/>Vue 3 · TresJS · Pinia"]
    U --> L[("localStorage<br/>four dolls")]
    U -->|"share link: the doll rides<br/>in the URL fragment"| U2["Another browser"]

    style B fill:#7F77DD,color:#fff
    style N fill:#009639,color:#fff
    style U fill:#42b883,color:#fff
    style L fill:#555,color:#fff
    style U2 fill:#42b883,color:#fff
```

One static container behind Traefik. No `/api`, no database, nothing to back up.

---

## Tech stack

![Vue 3](https://img.shields.io/badge/Vue-3-42b883?logo=vue.js&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-TresJS-000000?logo=threedotjs&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-persisted_state-ffd859?logo=pinia&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![vue-i18n](https://img.shields.io/badge/vue--i18n-en_·_ru_·_uk-42b883)
![Vitest](https://img.shields.io/badge/Vitest-tests-6E9F18?logo=vitest&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-static-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Traefik-2496ed?logo=docker&logoColor=white)

---

## Engineering highlights

### 📍 A pin that stays where you put it

A click on the doll gives a raycast hit: a point and the face's normal, both in world space. The pins don't live in world space. They are children of the doll's group, and their position and normal are stored in the group's own coordinates. So a pin doesn't depend on where the doll stands or how it's turned.

The group is moved down from the centre of the scene. With world coordinates, every pin would sit a whole unit off its spot.

```js
function onDollClick(event) {
  const group = dollGroupRef.value
  const worldNormal = event.face.normal.clone().transformDirection(event.object.matrixWorld)
  const localPoint = group.worldToLocal(event.point.clone())
  const localNormal = worldNormal.clone().applyQuaternion(group.quaternion.clone().invert())

  emit('add-needle', {
    x: localPoint.x, y: localPoint.y, z: localPoint.z,
    normX: localNormal.x, normY: localNormal.y, normZ: localNormal.z,
  })
}
```

The pin is then turned to face along the normal with `setFromUnitVectors`.

Two honest limits of this code. `transformDirection` is right for a normal only because the model's scale is uniform (`2` on every axis). A stretched model would need the normal matrix instead. And the normal is brought into the group's space by the group's rotation alone, because the pins hang straight off that group. If the hierarchy changes, this line has to change with it.

### 🔗 Sharing without a server

There is no server to store a shared doll. So the doll travels **inside the link**.

- **It rides in the URL fragment** (`/d#v1.…`), not the path. The fragment isn't part of the HTTP request, so a normal page load never brings the doll to the server. It isn't in the nginx or Traefik logs. It isn't a secret from the page itself, though: the page's own JavaScript reads it, and so can browser extensions.
- **It's binary, not JSON.** 50 pins in JSON and base64 would make a link several kilobytes long. A fully pinned doll fits in about 750 characters. A typical one fits in about 150.

| Field | Encoding | Size |
|---|---|---|
| Design | uint8 | 1 byte |
| Name length | uint8 | 1 byte |
| Name | UTF-8 | up to 40 characters |
| Pin position x, y, z | int16 × 3 | 6 bytes |
| Pin normal x, y, z | int8 × 3 | 3 bytes |
| **Per pin** | | **9 bytes** |

```js
const POS_SCALE = 32767 / POS_RANGE   // step ≈ 0.0001, sixty times smaller than a pin's radius
const NORM_SCALE = 127                // about half a degree of tilt
```

**A shared link is untrusted input.** Anyone can hand-craft one. So the decoder checks it before anything reaches the scene:

- the version, and exactly two parts in the payload;
- that the base64 decodes, and that the buffer is long enough for the header;
- that the design index exists in the catalogue;
- that the name isn't longer than the buffer;
- that what's left is a whole number of 9-byte pins, and no more than 50 of them.

If any check fails, the whole link is refused. It's never half applied. Positions can't leave the model's range: an `int16` divided by the scale can only land inside it, and it can't be `NaN` or `Infinity`. Normals are re-normalised, because three.js assumes unit vectors and a crafted one would tilt the pin. A zero normal can't be normalised, so it gets the default "straight up" direction. The name is cut to 40 characters, by characters and not bytes, so a cut never lands in the middle of a letter.

### 🧳 Keeping the dolls people already had

The version with accounts also saved the doll in the browser's `localStorage`, as one flat object. The new version keeps four dolls, one slot per design. So on load, a migration moves the old doll into the slot of its design, before anything reaches the store. It also turns old letter ids for designs into the new number ids.

Nothing comes from the old database. The doll was already in the browser. The migration only changes its shape, so nobody loses a doll they made.

It's covered by tests, because a silent failure here would quietly throw a doll away.

### Other things worth a mention

- **Loading and recovery.** Only the chosen doll loads. After 15 seconds without the models, the preloader shows an error instead of an empty scene. Choosing the doll again is a fresh try, and anything already downloaded comes from the HTTP cache.
- **One scene for editing and viewing.** `DollScene` doesn't know about the store. It gets the doll through props and reports clicks as events. The editor and the shared-link page use the same scene, and only the editor talks to Pinia.
- **nginx serves a whitelist of file types** and refuses the rest. Fonts are local, so there are no outside origins left.
- **Tests (Vitest)** cover the store, the migration, and the share link. For the link: a full encode and decode round trip; positions and normals still within tolerance after quantisation; and every refusal in the list above. The 3D scene, the raycasting and the clipboard are checked by hand.

---

## Screenshots

| | | | |
|---|---|---|---|
| ![Doll 1](docs/doll1.jpg) | ![Doll 2](docs/doll2.jpg) | ![Doll 3](docs/doll3.jpg) | ![Doll 4](docs/doll4.jpg) |

| Pins |
|---|
| ![Needles](docs/needles.jpg) |

---

## Related

- 📌 [pin-grin.tell.guru](https://pin-grin.tell.guru): the doll
- 🔐 [Gatekeeper](https://github.com/MnimiMi/gatekeeper-showcase): the sign-in service the products shared while they had accounts
- 🔮 [tell.guru](https://github.com/MnimiMi/tellguru-showcase): the rest of the gothic family
