# Restore Evidence v0.1.1

A security update. Everyone using the v0.1.0 binaries should update.

## Security

- The v0.1.0 binaries were built with Go 1.26.0, the minimum version in `go.mod`, and so without the Go 1.26 security fixes. `govulncheck` finds ten vulnerabilities in the Go standard library reachable from the tool's code (GO-2026-4602, GO-2026-4603, GO-2026-4865, GO-2026-4970, GO-2026-4980, GO-2026-4982, GO-2026-6091, GO-2026-6599, GO-2026-6600, GO-2026-6604).
- The v0.1.1 binaries are built with Go 1.27.5, the newest patch release, which fixes them. The release workflow now always builds with the newest Go patch release; `go.mod` still only sets the minimum version for `go install`.

No other changes: the commands, manifests and reports are the same as in v0.1.0.

If you install with `go install`, use the newest patch release of your Go version.
