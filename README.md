# swift-repl

Launch a Swift REPL with modules from a local Swift package available for import -- without modifying the package.

Swift's built-in REPL doesn't support importing modules from local packages. `swift-repl` bridges this gap by creating a temporary dynamic library wrapper, building it against your package, and launching the REPL with the right flags.

## Installation

### Homebrew

```bash
brew tap mickeyl/formulae
brew install swift-repl
```

### Manual

```bash
curl -o /usr/local/bin/swift-repl https://raw.githubusercontent.com/mickeyl/swift-repl/master/swift-repl
chmod +x /usr/local/bin/swift-repl
```

## Usage

```bash
cd /path/to/your/swift-package

# Auto-detect and import all library products
swift-repl

# Import specific modules
swift-repl VIN
swift-repl Foo Bar
```

Then in the REPL:

```swift
import VIN
let v: VIN = "WVWZZZ3CZWE123456"
print(v.validity) // valid
```

## How It Works

1. Reads your `Package.swift` to discover the package name, library products, platform requirements, and tools version
2. Creates a temporary Swift package in `/tmp` with a dynamic library target that depends on your local package via `path:`
3. Uses `@_exported import` to re-export all requested modules
4. Builds the temporary package (which also builds your package as a dependency)
5. Launches `swift repl` with `-I` (module search path), `-L` (library search path), and `-l` (link) flags pointing at the build artifacts
6. Cleans up the temporary directory on exit

The original package is never modified.

## Requirements

- Swift 5.4+
- Python 3 (ships with macOS; used for parsing `Package.swift` metadata)
- bash

## Options

```
--help, -h       Show help message
--version        Show version number
```

## Platform Support

- macOS (primary)
- Linux (build directory detection handles both `*-apple-*` and `*-unknown-linux-*` triples)

## License

[MIT](LICENSE)
