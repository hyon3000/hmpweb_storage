# HMP Web Storage

This repository is the separate large-asset origin for [HMP Web](https://hyon3000.github.io/hmpweb/).

## Migration policy

- Large models, WebAssembly binaries, and other assets may be hosted here to keep `hyon3000/hmpweb` focused on application code.
- HMP Web must be updated to reference the canonical raw/Pages URL only after the asset URL has been verified with an HTTP request and a browser CORS request.
- Until that verification succeeds, the original files in `hyon3000/hmpweb` must remain in place. No source or asset deletion is authorized by this repository.
- The web application must retain a local/offline fallback and must not require a network download for files already present beside a local checkout.

## Publishing requirements

Before moving any asset:

1. Enable GitHub Pages for the `main` branch (root) or publish this repository through an equivalent static origin.
2. Confirm the repository URL and every asset URL return HTTP 200, the expected `Content-Type`, and `Access-Control-Allow-Origin` for `https://hyon3000.github.io`.
3. Verify a browser `fetch()` and the application’s actual loader, including range requests where used.
4. Keep the original HMP Web copy until both the hosted and local paths pass the application test.
5. Only then update `index_dev2.html`; `index.html` is the release entry point and must be changed only by an explicit release step.

## License

The repository documentation and migration metadata are covered by the repository `LICENSE`.
Large binary assets retain their own upstream licenses and notices. They are not relicensed by this repository. See each asset’s accompanying notice before redistribution.

## Current asset groups

The initial migration contains the Chiaki voicebank parts, HT-Demucs pieces,
audio-to-MIDI ONNX models, FFmpeg/ONNX Runtime WASM binaries, and the office
and HWP rendering WASM binaries. Relative paths intentionally match the HMP
source tree so the application can switch origins without changing manifests.

