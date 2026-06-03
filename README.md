# freedom — binary releases

Prebuilt binaries for **freedom**, a developer tool for editing HTML and CSS at the
source-text level, with peer code and visual renderers over file-canonical bytes,
backed by Git.

This repository is the **public distribution channel** for the engine. The source
lives in a separate private repository; only compiled, versioned binaries are
published here so consumers (e.g. the Enterprise Websites local-agent) can download
the engine without any authentication.

## Download

Each release ships per-platform tarballs plus a `.sha256` checksum and a
`latest.json` manifest. Grab the latest:

```sh
# pick your target
#   aarch64-apple-darwin        macOS (Apple silicon)
#   x86_64-apple-darwin         macOS (Intel)
#   x86_64-unknown-linux-gnu    Linux (x86_64)
#   aarch64-unknown-linux-gnu   Linux (ARM64)

TARGET=aarch64-apple-darwin
curl -fsSL -o freedom.tar.gz \
  "https://github.com/fellanH/freedom-dist/releases/latest/download/freedom-${TARGET}.tar.gz"
tar -xzf freedom.tar.gz   # -> ./freedom
./freedom whoami
```

> **macOS note:** binaries are unsigned. If Gatekeeper blocks the first run, clear
> the quarantine attribute: `xattr -d com.apple.quarantine ./freedom`.

## Manifest

`latest.json` (published alongside the tarballs) is the canonical machine-readable
record of the newest release — name, version, tag, `contract_version`, and per-target
tarball URLs + sha256:

```sh
curl -fsSL "https://github.com/fellanH/freedom-dist/releases/latest/download/latest.json"
```

Pinned installs use the exact-version URL form, which is stable forever:
`https://github.com/fellanH/freedom-dist/releases/download/vX.Y.Z/freedom-<target>.tar.gz`

## Verify

```sh
curl -fsSL -o freedom.tar.gz.sha256 \
  "https://github.com/fellanH/freedom-dist/releases/latest/download/freedom-${TARGET}.tar.gz.sha256"
shasum -a 256 -c freedom-${TARGET}.tar.gz.sha256
```

## Versioning

Releases are tagged `vMAJOR.MINOR.PATCH` and built from the private source repo's
matching tag. The CLI's stable contract is reported by `freedom whoami`
(`contract_version` also rides in `latest.json`, so consumers can assert
compatibility before adopting a new binary).

## License

Binaries are distributed under the [MIT License](LICENSE).
