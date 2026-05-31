# Offline QR Transfer

中文 | [English](README.en.md)

Offline QR Transfer is a pure static web application for transferring files between devices via QR codes—with zero network dependency. Designed for air-gapped environments, your data never touches the internet.

## Features

- **Zero Network Dependency** — Pure optical transmission, data never passes through any network
- **Zero Installation** — Open HTML files directly in browser, ready to use
- **Data Integrity** — CRC32 chunk validation + file hash verification
- **Fault-Tolerant Transfer** — Cyclic transmission, auto-recovery for missed scans
- **Efficient Encoding** — 500-byte chunks, no UTF-8 bloat

## Usage

### Sender
1. Open `generator.html`
2. Select a file
3. Click "Start Transfer"
4. QR codes display cyclically until manually stopped

### Receiver
1. Open `scanner.html`
2. Click "Start Receiver"
3. Point camera at sender's screen
4. Chunk grid shows real-time progress
5. Auto-download when complete

## Quick Start

```bash
git clone https://github.com/yhawaii/offline_qr_transfer.git
cd offline_qr_transfer

# Open HTML files directly
open generator.html  # Sender
open scanner.html    # Receiver

# Or use a local server
npx serve .
```

## Technical Principle

```
Sender                              Receiver
─────────────────────────────────────────────
File → gzip compress → chunk       Camera → scan QR → decode
    → CRC32 checksum → Base64          → collect chunks → validate
    → cyclic QR display                → decompress → download
```

## Test Transfer

1. Open `scanner.html` on one device/browser, click "Start Receiver"
2. Open `generator.html` on another device/browser, select file, click "Start Transfer"
3. Point receiver's camera at sender's QR codes
4. Receiver shows chunk grid progress; missed chunks auto-recover in next cycle
5. File hash verified on completion, auto-download

## File Size Support

QR code version 40 with error correction level M supports ~2953 bytes binary data. 500-byte chunks encoded to ~670 chars Base64, well within safe range. With gzip compression and cyclic transmission, supports multi-MB file transfers (takes longer).

## Use Cases

- Config file transfer for isolated servers, air-gapped environments
- Temporary file transfer for on-site demos, client visits
- Privacy-sensitive file transfer (no cloud involvement)
- Emergency backup during network outage

## Tech Stack

- **Vue 3** — UI framework (Composition API)
- **QRCode.js** — QR code generation
- **zbar-wasm** — QR code scanning (WebAssembly)
- **pako** — gzip compression/decompression
- **Tailwind CSS** — Styling

## License

MIT License — See [LICENSE](LICENSE)

## Acknowledgments

- [Vue.js](https://vuejs.org/)
- [pako](https://github.com/nodeca/pako)
- [qrcode.js](https://github.com/davidshimjs/qrcodejs)
- [zbar-wasm](https://github.com/undecaf/zbar-wasm)