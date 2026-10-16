> _Generated from the [thetowersdk repository](https://github.com/TmRxJD/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Getting a Save File


`playerInfo.dat` is The Tower's save file.

- **Android** — `Android/data/com.TechTreeGames.TheTower/files/playerInfo.dat`
- **Android emulator** (BlueStacks, LDPlayer, WSA…) — the same path inside the emulated device
- **macOS** — the native App Store build stores it in its app container under
  `~/Library/Containers/<bundle-id>/Data/Library/Application Support/…`, with non-sandboxed installs
  under `~/Library/Application Support/…`
- **iOS** — inside an encrypted device backup; not practical to read directly

On Windows the save always comes from an emulator. On a Mac the native build is right there on disk.

Copying that file by hand is the tedious part of building anything save-driven, so
[**adb-bridge**](https://github.com/TmRxJD/adb-bridge) removes the step. It talks to a connected
phone or a running emulator over ADB, or reads the macOS container directly, and hands the bytes
straight to whatever needs them:

```bash
npx adb-bridge
```

- Installs Google's official platform-tools for you if `adb` isn't already on the machine (Android
  only — the macOS path needs no tooling).
- Serves the save to a local page over a WebSocket bound to `127.0.0.1`, so a browser app can read a
  real account with no upload step and no file picker.
- Can watch the save and re-send it whenever the game writes, which keeps a view live while you
  play instead of forcing a manual re-import.
- Pulls only. It never modifies anything on the device, needs no root, and touches only the games you
  enable.
- One install covers multiple games — adding another registers it with the bridge you already have.

Feed the bytes it gives you to `decodePlayerInfoSaveBytes` and everything above applies unchanged.

> Save files are personal data. If your tool uploads them anywhere, tell your users plainly.

### Decoding In a Browser

Use the browser-safe entry point. It handles container detection, authentication, decryption,
the byte mask, gzip decompression and NRBF parsing locally:

```ts
import { decodeSaveFile } from 'thetowersdk/save-decoder'

async function decodeInBrowser (file: File): Promise<Record<string, unknown>> {
  return decodeSaveFile(await file.arrayBuffer())
}
```

Everything in `thetowersdk/save` and `thetowersdk/data` then works on the result unchanged.

Encrypted saves require Web Crypto (`crypto.subtle`) in a secure context, such as HTTPS or
localhost. Compressed saves use `DecompressionStream`. In Node 20 or later, use the synchronous
`decodePlayerInfoSaveBytes` entry point instead. For large files, call `decodeSaveFile` inside a
Web Worker so NRBF parsing runs off the main thread.

### Game 29.1.0 Save Compatibility

The new file starts with `TDS1`, followed by version byte `1`, a 16-byte IV, a 32-byte HMAC tag,
and AES-256-CBC ciphertext. The decoder verifies HMAC-SHA-256 before decrypting, reverses the
payload's byte mask, then reads the existing gzip/NRBF stream. Two supplied 29.1.0 saves have
been verified through both the browser and Node entry points. Legacy gzip and raw NRBF input
remain supported.

The WASM `save.decode` operation still accepts already-inflated NRBF bytes only. It has no
Web Crypto or gzip runtime; unwrap encrypted files with the Node/browser decoder before
passing their NRBF payload to WASM.

Tools that previously checked only for gzip magic (`1f 8b`) and sent all other input straight to
`NRBFReader` must switch to `decodeSaveFile` or `decodePlayerInfoSaveBytes`. Pass the original
file bytes to those functions; do not remove the header or decompress the encrypted container.
The extractors that consume the decoded root need no format-specific changes.

For integrations that already separate decompression from parsing, `gunzipBytes` now accepts
the original encrypted file and returns inflated NRBF bytes. `decodeInflatedSave` and
`NRBFReader` still take already-inflated NRBF only. `isGzipped` tests gzip magic at the current
byte offset; use `isEncryptedSave` with a `Uint8Array` when you need to identify a `TDS1` container.
Node's `wasGzip` describes the decoded payload, so it is `true` for these encrypted gzip saves.

Truncated containers, unsupported versions and failed integrity checks throw explanatory errors.
An integrity failure means the container could not be authenticated; it does not prove that the
save's gameplay values are valid or that the game server would accept them. This package reads
saves and does not write modified saves.

To prepare a tool against the source revision before its next npm release:

```bash
git clone https://github.com/TmRxJD/TheTowerSDK.git
cd TheTowerSDK
npm install
npm run build
npm pack
```

Install the generated tarball in your tool with `npm install /path/to/thetowersdk-0.11.0.tgz`,
then use the public entry points above. Record the Git commit you built and pin the package
version when an npm release containing this support becomes available.

---
