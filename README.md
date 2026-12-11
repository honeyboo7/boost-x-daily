# boost-x-daily

Entry for the make.fun competition `boost-x-daily-20261210-2000`: boost make.fun's newest posts on X.

From [@NuomiciGames](https://x.com/NuomiciGames) I posted 4 quote posts, each quoting a different @makefunai post, and liked those 4 original posts. The quote post URLs are listed in `POSTS.json`.

`main.ts` does nothing scored — it just copies `POSTS.json` to `$MAKEFUN_OUTPUT_DIR`, as the competition starter requires. Run it with:

```sh
MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

It exits 0 and writes `out/POSTS.json`, byte-identical to the input.
