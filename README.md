# happy-bird-android

Android builds of **Happy Bird** with auto-rotating portrait/landscape support
and an adaptive logical canvas.

## Downloads

| Version | APK | Notes |
|---|---|---|
| 2.9.0 | [HappyBird-landscape-2.9.0-debug.apk](HappyBird-landscape-2.9.0-debug.apk) | Latest — Showtime |
| 2.8.2 | [HappyBird-landscape-2.8.2-debug.apk](HappyBird-landscape-2.8.2-debug.apk) | Storefront |
| 2.8.1 | [HappyBird-landscape-2.8.1-debug.apk](HappyBird-landscape-2.8.1-debug.apk) | Interface Refinement |
| 2.8.0 | [HappyBird-landscape-2.8.0-debug.apk](HappyBird-landscape-2.8.0-debug.apk) | Premium Interface |
| 2.7.0 | [HappyBird-landscape-2.7.0-debug.apk](HappyBird-landscape-2.7.0-debug.apk) | Performance & Smoothness |
| 2.6.0 | [HappyBird-landscape-2.6.0-debug.apk](HappyBird-landscape-2.6.0-debug.apk) | Audio Settings & Gameplay Loadout |
| 2.5.0 | [HappyBird-landscape-2.5.0-debug.apk](HappyBird-landscape-2.5.0-debug.apk) | Online Content & Dynamic Cosmetics |
| 2.4.1 | [HappyBird-landscape-2.4.1-debug.apk](HappyBird-landscape-2.4.1-debug.apk) | Shop & Inventory Audio update |
| 2.4.0 | [HappyBird-landscape-2.4.0-debug.apk](HappyBird-landscape-2.4.0-debug.apk) | Shop & Inventory update |

## Build details

- Package: `org.happybird.happybird`
- Architectures: `arm64-v8a`, `x86_64`
- Minimum Android API: 24 (Android 7.0)
- Target SDK: 36
- Screen orientation: `fullUser` (auto-rotate portrait/landscape)
- Freeform/resizable activity enabled
- Debug-signed (APK Signature Scheme v2)
- Versions:
- 2.9.0: `versionName 2.9.0`, `versionCode 102420900`
- 2.8.2: `versionName 2.8.2`, `versionCode 102420802`
- 2.8.1: `versionName 2.8.1`, `versionCode 102420801`
- 2.8.0: `versionName 2.8.0`, `versionCode 102420800`
- 2.7.0: `versionName 2.7.0`, `versionCode 102420700`
- 2.6.0: `versionName 2.6.0`, `versionCode 102420600`
- 2.5.0: `versionName 2.5.0`, `versionCode 102420500`
- 2.4.1: `versionName 2.4.1`, `versionCode 102420401`
- 2.4.0: `versionName 2.4.0`, `versionCode 102420400`

### What's new in 2.9.0 (latest)

Showtime: Game Over RUN STATS card replacing the small table with a full
results card (hero Points slot, Combo / Perfect / Passes tiles and Bonus /
Mult chips with count-up), redesigned Magnet visuals (beaded reach ring,
inward waves, horseshoe badge and field lines to pulled pickups) and a
start-screen weather row clear of the Profile button. Includes the v2.8.2
Storefront, v2.8.1 interface refinement, v2.8.0 premium interface, v2.7.0
performance systems, v2.6.0 audio settings / Gameplay Loadout and v2.5.0
online-content code. Gameplay, prices, balance, saves and online signature
checking are unchanged.

Online content is enabled on Android. From v2.6.0 onward the shipped config
points at the real content server and requires Ed25519 signatures; the
`cryptography` package is not bundled in the APK (it needs a Rust
cross-compile toolchain), so remote signed updates are refused safely and the
game remains fully playable offline. The v2.5.0 config uses the placeholder
endpoint, so no network requests happen there.

## Install

Enable installation from unknown sources on your Android device, then open
the APK or run:

```bash
adb install HappyBird-landscape-2.9.0-debug.apk
```

## Checksums

```bash
sha256sum -c SHA256SUMS
```

- `HappyBird-landscape-2.9.0-debug.apk`: `07972e2b8fc69d67640facca8c1bf7d2d16d8b3e9b02085d7ed3099756c47379`
- `HappyBird-landscape-2.8.2-debug.apk`: `5b04166bcce3941def88f21fe572df3fe57b772b6bf8a797a7ac2268773682a0`
- `HappyBird-landscape-2.8.1-debug.apk`: `400454d173b8e867b05ab44c6273e27f19b9f5d264a0bab80b251d0f55b17b80`
- `HappyBird-landscape-2.8.0-debug.apk`: `3d567d3db2731f4d03c85f610a6dd9889fa8091a49655b03efa05c29e009406a`
- `HappyBird-landscape-2.7.0-debug.apk`: `10883e9b039cebfa83e6efdcbf9527571a90029924ad9d6d5037b2a2e34bdc85`
- `HappyBird-landscape-2.6.0-debug.apk`: `668cf7e84a746fd46ac555ada309640a6a14fa4590ab4eead51579c9b68b38ee`
- `HappyBird-landscape-2.5.0-debug.apk`: `f9258fd65cb023a0fc08a2bd9626bc34d93d40148b8bafc3b8a14b31a05c1e53`
- `HappyBird-landscape-2.4.1-debug.apk`: `16df90231d8859f9bd8ab989a3d5dc4652c5d4233719b8053584646f4c5df440`
- `HappyBird-landscape-2.4.0-debug.apk`: `807d467693f381cfcf8b0f29c4407faf32b913ad9bb8dbb7ea7e4cbbf3b48124`
