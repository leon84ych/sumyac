# Sumaq Yachay edition selector

The standalone selector is [public/index.html](public/index.html). It uses no
dependencies or runtime network resources.

The Free choice uses the copied Drive branding asset
[public/icons/logo_drive_2026.png](public/icons/logo_drive_2026.png).

## Deployment

Deploy this directory's contents at the selector origin's root. The Free link
uses `https://leon84ych.github.io/sumaq-yachay/`.

Premium is configured at the current-origin path `/premium/`. That path is a
clear configurable assumption because neither the local branches nor this
repository identifies a separate deployed Premium URL. Replace
`const PREMIUM_PATH='/premium/';` with the actual Premium entry path and serve
the Premium app there. Do not point it at the selector root.

The Free app is not modified. Free users can revisit the selector by its root
URL or by the deployment host's selector link. The Premium app may return to
the selector root link only if it is modified separately.
