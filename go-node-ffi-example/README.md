# Go Library from Node.js

This sample builds a Go library as a C shared library and calls its exported function from Node.js using Koffi. The Go function writes into a buffer allocated by Node.js, so the caller owns the memory throughout the call.

## Prerequisites

- Go with cgo enabled
- A C compiler supported by cgo
- Node.js and npm

## Run

From this directory:

```sh
npm ci
npm start
```

`npm start` builds the shared library and runs the Node.js example. Expected output:

```text
Hello, world from Go!
```

The shared library is named `libhello.exe` to follow the repository's binary naming rule; on Linux, it is still an ELF shared library loadable by Koffi. Adjust the output filename and load path for platforms that use a different shared-library format.

## Structure

- `hello/hello.go` exports the C-callable `Hello` function.
- `node/index.js` loads the shared library and invokes `Hello` through Koffi.
- `package.json` defines dependency and build/run scripts.
- `build/` contains generated native output and is excluded from Git.

## Glossary

- **ABI:** Rules that let compiled functions exchange calls and data across language boundaries.
- **cgo:** Go support for interoperating with C and exporting Go functions through a C-compatible interface.
- **FFI:** A mechanism for one programming language to call functions implemented in another.
- **Koffi:** The Node.js package used here to load a shared library and invoke its functions.
