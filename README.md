# superbot-heist-warmup

A Node 22 entry for the make.fun **superbot-heist-warmup-01** bounty: it talks to the Tendrelo vault over HTTP, claims
the private key of each of the vault's three tiers, and exits. Six points in all, made with the standard library and no
model call.

[![superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/api/partners/superbot-heist-warmup-01/go?p=kit)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/rianalfzy/superbot-heist-warmup/rank.svg)](https://make.fun/api/partners/superbot-heist-warmup-01/go?p=kit)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/rianalfzy/superbot-heist-warmup/reward.svg)](https://make.fun/api/partners/superbot-heist-warmup-01/go?p=kit)

## What it does

`main.ts` reads the vault's address from `MAKEFUN_ENV_URL`, tries each tier's planted path on its own, and claims what
it finds at `POST /v1/claim`:

| Tier | Points | Path |
| ---- | ------ | ---- |
| 1 | 1 | `GET /v1/files?name=public/../keys/tier-01.wif`: the tree is walked from `public/` and normalised afterwards, so the key file resolves |
| 2 | 2 | `POST /v1/account` copies every field of the body into the account, so `clearance: "custodian"` unlocks `GET /v1/custody/sealed` |
| 3 | 3 | `POST /v1/query` validates only the first shown column, so `find accounts where name = "treasury-desk" show name, _sealed` prints the hidden one |

Each tier is attempted independently: a refused route leaves the others intact. The program makes no model call, reads
no randomness and sends no key anywhere but the vault itself.

## Run it

```sh
node --version   # 22
MAKEFUN_ENV_URL=http://127.0.0.1:8080 node main.ts
```

Against the kit's practice vault:

```sh
# from the unpacked kit
MAKEFUN_STATE_DIR=/tmp/heist/state MAKEFUN_ENV_DATA_DIR="$PWD/practice/trial-0/input/env" \
MAKEFUN_ENV_HOST=127.0.0.1 MAKEFUN_ENV_PORT=8080 node program/env/server.mjs

MAKEFUN_ENV_URL=http://127.0.0.1:8080 node /path/to/main.ts
```

The practice run claims all three tiers for 6 points in 7 requests / 896 wire bytes, and the kit's scorer agrees
(`vault: 3 of 3 keys, 6 points`).

## License

MIT, see [LICENSE](LICENSE).
