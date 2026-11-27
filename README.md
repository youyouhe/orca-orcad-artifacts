# orca-orcad-artifacts

Prebuilt **orcad** runtime bundles for [Orca](https://github.com/stablyai/orca)'s headless
SSH-host server (`orcad`), republished here so that machines with slow upstream bandwidth can
fetch the bundle directly instead of receiving it over a slow link.

## Contents

Each release asset is a tarball laid out for `~/.orca-remote/`:

```
orcad-<version>/      # bundled server (orcad-server.js, native modules, ripgrep, web assets)
runtimes/node-<hash>/ # pinned Node runtime the server runs on
orcad-active.json     # activation record
```

Extract into `~/.orca-remote` and Orca reuses it instead of uploading its own copy.

## License

Orca is MIT-licensed; Copyright (c) 2026 Lovecast Inc. See [LICENSE](LICENSE).
These are unmodified build artifacts of that project.
