# DEPRECATED — moved to hermes-identyclaw

> **This repository is deprecated and archived.**  
> All development lives in the monorepo:
> **[discernible-io/hermes-identyclaw](https://github.com/discernible-io/hermes-identyclaw)** → `packages/a2a`  
> Catalog name: **`identyclaw-a2a`**

Do **not** install from this repo for new setups. Historical SHA pins remain readable; there will be no further feature work here.

```bash
hermes plugins install identyclaw-a2a --enable
# or (dev / direct):
hermes plugins install discernible-io/hermes-identyclaw#packages/a2a --enable
```

Requires `identyclaw-auth` from the same monorepo and a healthy auth sidecar on `:9910`.
