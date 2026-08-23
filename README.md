# mercantorium-assets

Static image host for Mercantorium NFT art, served by GitHub Pages at **https://assets.mercantorium.com**.

Why this exists: the `image` field on a GalaChain token class is effectively permanent, so image URLs
must live under a domain *we* control. If the hosting ever moves, the files move and the URLs don't.

## URL scheme

```
https://assets.mercantorium.com/<project>/<file>
```

| Folder | Project | Notes |
|---|---|---|
| `bonk/` | BONK / BONKTactics | Original filenames kept verbatim — several are already referenced on-chain. |
| `mercs/` | Mercs (Mercantorium PFPs) | Character art. Charms live in `mercs/charms/`. |
| `mercs/charms/` | Mercs — Charm coupons | Burnable coupon art. |
| `moon-monkeys/` | Moon Monkeys (stage test project) | Project page banner/logo. |

### Naming (new files)

- lower-case, kebab-case, no spaces: `mercs/trader-rare.png`, `mercs/charms/fee-25.png`
- one file per Asset Type (rarity in the name), never per instance — the token class points at ONE image
- prefer PNG (alpha) or optimised GIF; keep files **≤ 2 MB** where possible (marketplace cards are ≤ 512px)
- **never rename or delete a file that is on-chain** — add a new one instead

### Rules that bit us before

- Links must be *direct, public* file URLs — a repo page, a Drive share, or a private repo all render as
  broken images for everyone except you.
- Pages serves whatever is on `main`; a push is a deploy (allow ~1 minute).

## Migrating from the old host

The previous host was `https://raw.githubusercontent.com/Jehosephat/command-center/main/assets/<file>`.
Every file there is here, one-to-one:

| Old | New |
|---|---|
| `…/assets/BONK_*.gif`, `Black Knight.gif`, `Druid.gif`, `Rogue.gif`, `Knight_Shard.gif`, `BlackKnight_Sword_the_Legendary.gif` | `https://assets.mercantorium.com/bonk/<same file>` |
| `…/assets/Mercantorium-*-Merc-PFP.png`, `Mercantorium-OG-PFP.png` | `https://assets.mercantorium.com/mercs/<same file>` |
| `…/assets/Mercantorium-*-charm.png` | `https://assets.mercantorium.com/mercs/charms/<same file>` |
| `…/assets/moon-monkeys-*.png` | `https://assets.mercantorium.com/moon-monkeys/<same file>` |

The old URLs keep working as long as the old repo stays public; re-point on-chain classes at your leisure
with Launch → Assets → *Edit image* (`UpdateTokenClass`, fee 0).

## Setup (one time)

1. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. Same page → Custom domain: `assets.mercantorium.com` (this repo's `CNAME` file matches).
3. DNS (Squarespace): `CNAME  assets → jehosephat.github.io`.
4. Once DNS resolves, tick *Enforce HTTPS*.
