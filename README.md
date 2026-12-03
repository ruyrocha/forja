# forja

`forja` is your own GitHub (without GitHub :)

## What?

The whole git object store is written from scratch (own inflate/deflate, delta
compression/search, multi-pack index, loose objects, packfiles) without zlib and
git2 crates.

- vanilla `git` works against it (local, HTTP, and SSH)
- every pack writes passes `git verify-pack` AND `git fsck --strict`; object
  sets are exact matches
- upstream git transport tests pass with it as the remote
- a full repack comes out within 10% of the size of `git repack`
- a fuzzy run of 24h turns up no difference, byte for byte

## License

MIT License. See [LICENSE](LICENSE).
