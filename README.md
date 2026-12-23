# opentunnel-native-libs

GitHub Actions build recipes that produce the **arm64-v8a** native libraries for
**VPN Client Pro+ / OpenTunnel** (`com.opentunnel.app`).

| Workflow | Artifact | What it builds |
|---|---|---|
| `.github/workflows/build-amneziawg.yml` | `amneziawg-tunnel-arm64` | AmneziaWG `amneziawg-android` `:tunnel` release AAR with the native libs renamed to `libawg-go.so` / `libawg.so` / `libawg-quick.so` (no collision with WireGuard's `libwg-go.so`), `ANDROID_PACKAGE_NAME=com.opentunnel.app`, arm64-v8a only. |
| `.github/workflows/build-obfs4proxy.yml` | `obfs4proxy-arm64` | `obfs4proxy` cross-compiled with Go (`GOOS=android GOARCH=arm64 CGO_ENABLED=0`) and packaged as `libobfs4proxy.so` (PIE, bionic interpreter `/system/bin/linker64`). |
| `.github/workflows/build-openvpn-xor.yml` | `openvpn-xor-arm64` | OpenVPN 2 (`schwabe/ics-openvpn`'s OpenVPN 2.8 Android fork) + Tunnelblick XOR scramble patch + OpenSSL/lzo/lz4, built as a single executable `libopenvpn-xor.so` with the Android management/TUN extensions. |
| `.github/workflows/build-openconnect.yml` | `openconnect-arm64` | OpenConnect + GnuTLS/nettle/gmp/libxml2/lz4/stoken static deps + `curl-bin`, built for arm64-v8a with NDK r27c, producing `libopenconnect.so`, `libstoken.so`, `curl-bin` (and `openconnect-wrapper.jar` when available). |

All workflows are `workflow_dispatch` and also run on push when their own workflow (or patch) file changes.
No credentials or secrets are used; everything builds from public sources pinned to specific commits/tags.
