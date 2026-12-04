# Anireil Community — Winter theme

## Current implementation

- The public site entry point is `index.html`.
- Winter presentation is controlled by the `winter-mode` body class and the early `winter-mode-preload` document class.
- The browser cache key is `anireil-winter-mode`. It prevents a theme flash but is not the source of truth.
- The backend endpoint is `GET/POST /api/site/theme`; the winter field is `winterSnowEnabled`.
- The authoritative value is stored in MongoDB System document `key: site_theme`, field `siteWinterSnowEnabled`.
- The winter theme is enabled by default for new installations and records without an explicit false value.

## Visual elements

- Animated snowfall is generated in `#snow-box` with a bounded particle count.
- The bottom-corner scene contains a CSS fir tree and two snowmen.
- Cold blue / lavender accents adapt the existing dark glass interface.
- Decorations use `pointer-events: none`, are reduced on narrow screens, and respect `prefers-reduced-motion`.

## Administration and API

- Only an authenticated site administrator can change the global theme.
- The admin control sends `{ winterSnowEnabled: boolean }` to `POST /api/site/theme`.
- Keep the frontend property and backend contract in sync when changing seasonal behavior.
- The backend still returns `autumnRainEnabled` for compatibility with older consumers. Do not remove that field without checking deployed clients.

## Deployment order

1. Deploy the Anireil-Bot API change first.
2. Publish the Anireil Community site branch afterwards.
3. Verify snowfall and decorations on desktop and mobile, and verify the administrator toggle updates the shared setting.
