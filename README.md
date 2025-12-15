# ModelRiver Demo Examples

This directory contains standalone demos that show how to use the `@modelriver/client` SDK outside of the main React dashboard app.

## JavaScript WebSocket streaming demo (`demo/js-example`)

The `js-example` folder is a minimal HTML/JS demo that uses the prebuilt `modelriver.min.js` bundle (the same code that powers the CDN build) to:

- Call your backend’s async AI endpoint (`/api/v1/ai/async`) to get `channel_id`, `ws_token`, `websocket_url`, and `websocket_channel`
- Connect to ModelRiver via WebSocket using `ModelRiver.ModelRiverClient`
- Show connection status, workflow steps, streamed AI responses, and errors
- Demonstrate page‑refresh persistence and reconnection via your backend’s `/api/v1/ai/reconnect` endpoint

### Prerequisites

- A running backend that integrates with ModelRiver and exposes:
  - `POST /api/v1/ai/async` → returns `{ channel_id, ws_token, websocket_url, websocket_channel }`
  - (Optional) `POST /api/v1/ai/reconnect` → returns a fresh `{ channel_id, ws_token, websocket_url, websocket_channel }` for an in‑flight request
- A ModelRiver API key available to the demo as `MR_API_KEY` (for local demo use only! In production, never expose your API key in frontend code—your backend should call ModelRiver and only return connection details to the browser.)

### How to run the JS demo locally

1. **Build the CDN bundle (if needed):**

   ```bash
   cd ../modelriver-client
   pnpm install
   pnpm run build:cdn
   ```

   This produces `demo/js-example/modelriver.min.js`.

2. **Start your backend** with `/api/v1/ai/async` and (optionally) `/api/v1/ai/reconnect` available, and make sure it uses your ModelRiver API key.

3. **Serve the `js-example` folder** with any static file server, for example:

   ```bash
   cd ../demo/js-example
   npx serve .
   ```

4. **Open the demo in your browser**, set the “Backend Endpoint URL” to your async endpoint (e.g. `http://localhost:4000/api/v1/ai/async`), ensure `MR_API_KEY` is defined for the page, and click **“Send AI Request”** to see streaming responses and reconnection in action.

