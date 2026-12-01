# Release

## Build targets

- macOS: `aarch64-apple-darwin`, `x86_64-apple-darwin`
- Windows: `x86_64-pc-windows-msvc`
- Linux: `x86_64-unknown-linux-gnu`

Build the Go sidecar for each target and place it at:

```text
apps/desktop/src-tauri/binaries/relay-engine-<triple>
```

Then:

```bash
make build
```

`make build` only produces an installer for the machine it runs on.

## Publishing a release (all platforms)

`.github/workflows/release.yml` builds on GitHub-hosted runners:

| Runner | Target | Installers |
|--------|--------|-----------|
| macOS | `aarch64-apple-darwin` | `.dmg` |
| macOS | `x86_64-apple-darwin` | `.dmg` |
| Windows | `x86_64-pc-windows-msvc` | `.msi`, NSIS `-setup.exe` |
| Ubuntu 22.04 | `x86_64-unknown-linux-gnu` | `.AppImage`, `.deb`, `.rpm` |

1. Align the version in the files listed under [Versioning](#versioning).
2. Commit, then tag and push:

   ```bash
   git tag v0.1.0
   git push origin v0.1.0
   ```

3. The workflow creates a **draft** release with every installer attached.
   Review it on the Releases page and publish it.

To test the builds without creating a release, run the workflow manually
(Actions → Release → Run workflow); installers are attached to the run as
artifacts.

## Signing and notarization

Not completed for this repository state. Do not distribute installers as signed/notarized until:

1. Platform certificates are configured
2. Notarization (macOS) succeeds
3. Verification steps are recorded here with dates

## Versioning

Application version lives in:

- `apps/desktop/package.json`
- `apps/desktop/src-tauri/tauri.conf.json`
- `apps/desktop/src-tauri/Cargo.toml`
- `engine` `EngineVersion` constant

Keep them aligned for each release.

## Verification checklist

- [ ] `make test` passes
- [ ] `make test-integration` passes against disposable NATS
- [ ] Manual acceptance: connect, subscribe, publish, JetStream list
- [ ] Secrets absent from SQLite and logs
- [ ] Artifacts built for intended OS/arch
