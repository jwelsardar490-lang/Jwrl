# RA RGB — Quotex bookmark bot package

## Package contents

- `ra-rgb.js` — self-contained injected bot script. The supplied Devil emblem is embedded as Base64, so the floating bot does not depend on the separate image asset at runtime.
- `assets/ra-rgb-logo.jpg` — the same cropped supplied emblem, included as a standalone asset.
- `bookmarklet-template.txt` — short bookmarklet loader.
- `README.md` — deployment and setup instructions.

## Deploy to GitHub + Render Static Site

1. Extract this ZIP and upload the contents of the `ra_rgb_package` folder to the root of a GitHub repository.
2. In Render, create a **Static Site** connected to that repository.
3. Leave the build command empty and set the publish directory to `.` (repository root).
4. After deployment, verify that `https://YOUR-SITE.onrender.com/ra-rgb.js` loads.
5. Replace `YOUR-SITE.onrender.com` in `bookmarklet-template.txt` with your Render hostname.
6. Copy the complete one-line bookmarklet from that file into a new Chrome bookmark's URL field. Open Quotex and tap the bookmark to inject RA RGB.

Keep the JavaScript file at the repository root. The logo is embedded in `ra-rgb.js`; the `assets` copy is provided as a separate project asset as requested.

## Preserved configuration

- Bot name: `RA RGB`
- Client-side access key: `RA@@10478YAHKTRNOQX`
- API endpoint: `https://api.quantexbot.pro/v1/status`
- Dark glass / neon visual theme and access gateway are retained.

**Security note:** the access key is present in client-side JavaScript. Anyone who can load or inspect that script can discover it. This is a client-side access gate only, not secure server-side authentication.

## Updated behavior

- RGB lighting is clipped to a narrow 5px perimeter border. The center is transparent and the overlay does not paint over the chart.
- The supplied Devil emblem is embedded directly in the JavaScript and also included in `assets/`.
- The Devil logo is displayed in a circular button. The RA RGB label sits inside the circle, and the five timeframe buttons appear in one horizontal row immediately beneath it. The circle and timeframe row are children of one floating parent; dragging the circle moves the entire parent, and the parent is clamped to the visible viewport.
- Timeframe choices (`5s`, `10s`, `15s`, `30s`, `1m`) are independently selectable and visually highlight the active choice.
- Clicking the logo after unlocking starts a six-second visual analysis with six green top-to-bottom scan lines, six blue bottom-to-top scan lines, a right-to-left scan, a green laser, and a visible countdown.
- The API request runs asynchronously. A CALL or PUT is shown only when the API JSON contains an unambiguous direction in a recognized signal/direction/action/prediction/side/trend field. A status-only response, missing direction, or conflicting directions produces `NO CLEAR SIGNAL · API DATA`; a network/CORS/HTTP failure produces `API UNAVAILABLE`. The configured `/v1/status` endpoint is preserved, but its name alone does not establish that it supplies trading signals. If its actual response contains no directional signal data, a real CALL/PUT cannot be produced without the provider’s documented signal endpoint/schema. The bot never fabricates a direction.
- The selected timeframe is currently a visual/UI selection only. The original API endpoint and request configuration do not document a timeframe parameter, so this update does not invent or append one.
- The script does not automatically click Quotex BUY/SELL controls or execute trades.

## Compatibility and limitations

- The interface uses pointer events and touch-action controls for Android Chrome. The logo is circular, and the timeframe selector is directly below it in a single horizontal row within the same draggable parent. Analysis lines, countdown, and result are clipped inside the circular logo only; they do not cover the trading chart.
- The script does not change the Quotex chart, page theme, account, or actual market timeframe.
- The six-second duration is enforced by a monotonic elapsed-time check; browser scheduling can still introduce a few milliseconds of display/rendering variance.
- The API may reject browser requests due to CORS, authentication, rate limits, or endpoint changes. In that case the bot displays `API UNAVAILABLE`.
- This is a visual analysis interface, not a guarantee of signal accuracy or trading performance.

## Validation

The updated JavaScript was checked with Node.js syntax validation (`node --check`). Browser-side behavior still depends on the target Quotex page, Android Chrome version, and API availability; test it on a demo account before relying on it.
