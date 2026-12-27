# Sumaq Yachay edition selector

The standalone selector is [public/index.html](public/index.html). It uses no
dependencies or runtime network resources.

The Free choice uses the copied Drive branding asset
[public/icons/logo_drive_2026.png](public/icons/logo_drive_2026.png).

Returning visitors are redirected to their saved edition after five seconds.
Clicking anywhere stops the countdown; selecting an edition navigates immediately.
Change `REDIRECT_DELAY_SECONDS` in the selector to adjust the delay.

## Deployment

Deploy this directory's contents at the selector origin's root. The Free link
uses `https://leon84ych.github.io/sumaq-yachay/`.

Premium is configured at the separate URL `https://app.sumyac.com`.
This is a cross-origin destination, not a path under the selector origin.
Replace `const PREMIUM_URL='https://app.sumyac.com';` if the deployed Premium
host changes.

The Free app is not modified. Free users can revisit the selector by its root
URL or by the deployment host's selector link. The Premium app may return to
the selector root link only if it is modified separately.
