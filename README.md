# porthmos-vfs

The file system layer of [Porthmos](https://github.com/Tolmon/porthmos): the virtual file system contract every protocol implements (`porthmos-vfs`) and the local file system behind it (`porthmos-lfs`). No dependency on any other Porthmos crate.

Depend on it by tag:

```toml
porthmos-vfs = { git = "https://github.com/Tolmon/porthmos-vfs", tag = "v0.1.0" }
```

To work on it together with the desktop, run `scripts/link-vfs.sh <path-to-this-checkout>` in the desktop repository.
