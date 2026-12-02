# Boost bounty entry

This repository is an entry for a make.fun Boost bounty (boosting make.fun's
newest posts on X). The entry itself is the list of post addresses in
`POSTS.json` at the repository root.

## What main.ts does

`main.ts` is a small Node.js program (standard library only). It copies
`POSTS.json` from the repository root to the output directory, unchanged,
and exits 0. Nothing it prints is scored; the posts named in `POSTS.json`
are what counts.

It reads two environment variables, with defaults for the grader's
container:

- `MAKEFUN_BOT_DIR` (default `/bot`): where the repository files live.
- `MAKEFUN_OUTPUT_DIR` (default `/output`): where `POSTS.json` is copied to.

## Local self-check

Run the program the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It copies `POSTS.json` to `out/POSTS.json`, prints nothing on success, and
finishes with exit code 0.

## License

MIT. See `LICENSE`.
