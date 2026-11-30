# @alexcatdad/browser-ocr

Browser-local OCR, image and PDF primitives, independent of Romanian identity-card rules and React. Version 0.1.1 is available as a local archive; it is not published on npm.

```sh
npm install /absolute/path/to/alexcatdad-browser-ocr-0.1.1.tgz
npx browser-ocr-assets --to public/reader-assets
```

```ts
import { LocalOcrReader, PSM, clearCanvas } from '@alexcatdad/browser-ocr';

const reader = new LocalOcrReader(() => {}, {
  assetBaseUrl: '/reader-assets/',
  languages: 'eng+ron',
  pageSegmentation: PSM.AUTO,
});
await reader.prepare();
try {
  const result = await reader.read(canvas);
  // Consume raw text/confidence/lines locally; do not log personal data.
} finally {
  clearCanvas(canvas);
  await reader.dispose();
}
```

Prepare before accepting document input. Asset URLs must use the application's own HTTP(S) origin. The CLI copies self-hosted engine/model/PDF resources and licenses without downloading them; re-run it after upgrading. Identical files are skipped, conflicting files require `--force`, and unrelated files are retained.

`LocalOcrReader` supports local model names, page segmentation, character whitelists, initialization parameters and recognition parameters. It retains its worker after successful reads for sequential reuse; concurrent reads reject. Canvases are borrowed, raw output belongs to the caller, and the worker may retain buffers until disposal. Clear canvases and retained output yourself; call `dispose()` or `cancel()` when done. Recognition confidence is an engine estimate, not validation.

Exports also include `LocalPdfReader`, `decodeImage`, `prepareTextCanvas`, `clearCanvas`, types and `PSM`. PDF handling requires preparation before file selection and explicit caller-selected page rendering. The caller owns returned canvases. Node imports are safe; processing needs browser canvas/worker APIs. Safari/iOS 18+ is the target; physical Safari/camera and real-photo accuracy still require acceptance testing.

The package makes no document-data network calls and does not persist input/output. Public software assets load during preparation. Host scripts, telemetry, callbacks and persistence remain the consuming application's responsibility. Cleanup is not forensic memory erasure.

Develop this repository independently with `bun install --frozen-lockfile`, `bun run test` and `bun run build`; run `bun run verify` for unit, types and packed browser-consumer verification. See [RUNBOOK.md](RUNBOOK.md) for setup, asset maintenance and distribution. `prepare` builds Git installations, so an application can pin `git+https://github.com/alexcatdad/browser-ocr.git#<full-commit-sha>`; that build runs `bun run build`, so Bun must be on `PATH` during installation.

The package is independent of React and identity-card parsing. Its license is `UNLICENSED`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the licenses of bundled components and models.
