# Next.js High-Performance Barcode Scanner

A robust, high-performance barcode scanner component for Next.js applications, built with WebAssembly (ZXing WASM) and generic WebWorker architecture.

## Features
- 🚀 **Client-side only**: No image uploads to servers.
- ⚡ **High Performance**: Uses WebAssembly for decoding (<100ms latency).
- 🧵 **Off-main-thread**: Heavy processing runs in a WebWorker.
- 📱 **Mobile Optimized**: Responsive UI, camera selection, and efficient resource usage.
- 📦 **Plug & Play**: Easy integration with Next.js.

## Getting Started

### Prerequisites
- Node.js 18+
- npm or pnpm

### Installation

1. Navigate to the app directory:
   ```bash
   cd apps/next-pos-scanner
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to stand the scanner.

## Architecture

- **`components/Scanner/Scanner.tsx`**: Main UI component handling camera stream.
- **`components/Scanner/scanner.worker.ts`**: WebWorker handling the detection/decoding logic.
- **`@sec-ant/zxing-wasm`**: WASM decoding backend.

## Roadmap
- [ ] Integration with ONNX Runtime Web for ML-based barcode region detection.
- [ ] Super-resolution for low-quality frames.

## License
MIT
