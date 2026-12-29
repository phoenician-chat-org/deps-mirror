# Phoenician Dependencies Mirror
This repo contains release files for each of the upstream dependencies used to build Phoenician.

### What dependencies are pinned here?
Each release holds the files, a `SHA256SUMS` and a `VERIFIED.txt` that records where each file came from and how it was checked.

Built into the app:
- [Tor](https://www.torproject.org/) 16.0.4: the Tor Expert Bundle for Android (arm64) and Linux (x86_64), with the Tor Project's signatures (`tor-16.0.4`)
- [Node.js](https://nodejs.org/) 24.22.3: source archive (`node-24.22.3`)
- libnode: Node.js built as a library for Android, arm64 and x86_64 (`libnode-92f64ced93369253`, `libnode-494653d80054f95e`). libnode is built by us from the Node.js source and has no upstream.
- [libsodium](https://libsodium.org/) 1.0.20 (`libsodium-1.0.20`)
- [OpenSSL](https://www.openssl.org/) 3.5.10 (`openssl-3.5.10`)
- [SimpleX Chat](https://github.com/simplex-chat/simplex-chat) v7.1.10: the libsimplex library from upstream's Linux `.deb` (x86_64) and Android APK (arm64) (`simplex-chat-v7.1.10`)

Source code, each a `git archive` of one upstream commit:
- Tor and the libraries in its bundle: [tor](https://gitlab.torproject.org/tpo/core/tor), [tor-browser-build](https://gitlab.torproject.org/tpo/applications/tor-browser-build), [libevent](https://github.com/libevent/libevent), [zlib](https://github.com/madler/zlib), [zstd](https://github.com/facebook/zstd)
- [SimpleX Chat](https://github.com/simplex-chat/simplex-chat) and its pinned git dependencies: [simplexmq](https://github.com/simplex-chat/simplexmq), [aeson](https://github.com/simplex-chat/aeson), [android-support](https://github.com/simplex-chat/android-support), [direct-sqlcipher](https://github.com/simplex-chat/direct-sqlcipher), [haskell-terminal](https://github.com/simplex-chat/haskell-terminal), [hs-jpeg-turbo](https://github.com/simplex-chat/hs-jpeg-turbo), [hs-socks](https://github.com/simplex-chat/hs-socks), [JuicyPixels-stbir](https://github.com/simplex-chat/JuicyPixels-stbir), [sqlcipher-simple](https://github.com/simplex-chat/sqlcipher-simple), [wai](https://github.com/simplex-chat/wai), [zip](https://github.com/simplex-chat/zip), and [yesodweb/wai](https://github.com/yesodweb/wai)

### Why does this mirror exist?
Some upstream sources, such as the Tor Project, archive their old versions when they're updated. Keeping the inputs available alongside the source allows our code to be validated with byte-identical builds.
