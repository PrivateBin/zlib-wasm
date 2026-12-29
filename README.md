# zlib-wasm

Compress and decompress byte arrays with zlib compiled to WebAssembly by
Emscripten. The format is **raw DEFLATE**, without a zlib or gzip wrapper.

## Build from source

Use Node.js 22, npm and a POSIX shell with Podman or Docker available. The
build script runs the compiler in a container. Clone with the zlib submodule
so the C sources match the revision used by this project.

```sh
git clone --recurse-submodules https://github.com/PrivateBin/zlib-wasm.git
cd zlib-wasm
npm ci
npm run build
npm test
```

For an existing checkout, run `git submodule update --init` before building.
The build produces `build/zlib.mjs` and `build/zlib.wasm`. Keep both files
together and preserve their location relative to `src/index.js`.

## Example

Save this as `example.mjs` in the project root and run `node example.mjs`.

```js
import initialize from "./src/index.js";

const zlib = await initialize();
const input = new TextEncoder().encode("Hello, WebAssembly!");
const compressed = zlib.deflate(input);
const restored = zlib.inflate(compressed);

console.log(new TextDecoder().decode(restored)); // Hello, WebAssembly!
```

In a browser, put the same code in a `<script type="module">` on a page
in the project root. Serve the files over HTTP with `application/wasm` for
the WebAssembly file and a JavaScript MIME type for the modules.

## API

- `initialize()` is the default export and is also available as a named
  export. Await it once and reuse the returned object for multiple calls.
- `deflate(bytes)` compresses a `Uint8Array` at level 6 and returns a new
  `Uint8Array`. Node.js can decode the result with `inflateRawSync`.
- `inflate(bytes)` takes a raw DEFLATE stream as a `Uint8Array` and returns
  the decompressed bytes as a new `Uint8Array`. In Node.js, use
  `deflateRawSync` to create compatible input.

Both methods run synchronously and accept Node.js `Buffer` instances as
input. To compare the result with a Buffer, use `Buffer.from(restored).equals(input)`.
For text, encode and decode explicitly as in the example.

## Benchmark

* NodeJS: v22.23.4
* OS: Ubuntu 24.04.5 LTS
* CPU: AMD Ryzen 5 3400G
* Memory: 32GB

```
$ npm run bench

> zlib-wasm@1.4 bench
> node benchmark/bench-1mbtxt.js

## lorem_1mb.txt size: 1000205
wasm x 17.71 ops/sec ±0.61% (48 runs sampled)
pako x 14.63 ops/sec ±2.68% (40 runs sampled)
native x 35.20 ops/sec ±0.59% (61 runs sampled)
Deflate: Fastest is native
## deflated lorem_1mb.txt size: 256560
wasm x 254 ops/sec ±3.26% (73 runs sampled)
pako x 202 ops/sec ±0.77% (85 runs sampled)
native x 634 ops/sec ±2.05% (88 runs sampled)
Inflate: Fastest is native
```
