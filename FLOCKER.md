# Firefox-Wasm in Flocker

This directory vendors [HeyPuter/firefox-wasm](https://github.com/HeyPuter/firefox-wasm)
at source commit `ac40f56c85060bd49dfc36ca60490f97dd270c50`. Its build pins the
Firefox fork at `2e1e835a5da5907e5ceef19aade58a7493f1e34d`.

The checked-in runtime artifacts are from upstream release `v0.0.1`:

| Artifact | SHA-256 |
| --- | --- |
| `prebuilt/gecko.js-v0.0.1/dist/gecko.wasm.zst` | `ebd6c75179152624d9644865e11792ed25cadc714d9e0985f412baf9c637a086` |
| `prebuilt/chrome-demo-v0.0.1/chrome-assets.tar.zst` | `6c8ee51808a8285e7945e25321a6c418f5397a6b7ead8417b4e1f4aad11ef3f0` |
| `prebuilt/chrome-demo-v0.0.1/chrome-assets.json` | `1160ee13b6d86520e15e2dfa336bf025cbb28c2eb012348ef7890d7b601ed6a8` |

`dist/gecko.js` is deliberately patched in place, so its checksum differs from
the release. The equivalent readable source changes are in `gecko.js/js/index.ts`.

## Rendering path

Firefox's “Skia backend” and WebRender are separate layers. In this Emscripten
port, `PresShell::RenderDocument` paints through Moz2D's Skia draw target into a
BGRA frame. Flocker uploads that frame into a `bgra8unorm` `GPUTexture` created
from the embedder's shared Dawn `GPUDevice`. Skia Graphite wraps that texture as
an `SkImage`, records the final draw into the embedder surface, and submits it on
the same Dawn device.

This is a real Graphite presentation path; it is not a claim that Mozilla's
WebRender GL/SWGL renderer has been replaced internally. The latter would be a
separate Firefox/WebRender backend project.

The Firefox front-end is loaded from the upstream `chrome-assets.tar.zst` by
`web/firefox_chrome_fs.mjs`. No host DOM canvas or browser WebGPU device is used
inside the guest.

Gecko's WasmFS socket backend reaches the network through the same-origin WISP
endpoint at `/wisp/`. `flocker_os/hosts/browser/serve-web.mjs` hosts that endpoint alongside the
COOP/COEP-enabled static files.
