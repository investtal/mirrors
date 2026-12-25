# investtal/mirrors

Public mirror of pinned open-source toolchain artifacts used by Investtal CI, Bazel, and `mise`.

## Structure

- Each tool has a directory at the repository root (for example `zig/`) containing documentation and upstream `SHA256SUMS` files.
- Binary archives live as GitHub Release assets tagged `<tool>-v<version>` (for example `zig-v0.17.1`).
- Every mirrored archive must match its upstream SHA-256 digest before upload.
