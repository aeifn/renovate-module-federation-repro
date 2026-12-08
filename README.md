# Module Federation grouping reproduction

This repository reproduces the npm update grouping change in [Renovate PR #48733](https://github.com/renovatebot/renovate/pull/48733). Its package manifest pins three packages from [module-federation/core](https://github.com/module-federation/core) below 2.9.7. The Renovate config enables the built-in `group:monorepos` preset and caps updates at 2.9.7 so later releases do not affect the comparison.

## Compare the base and PR

Use a local checkout of `renovatebot/renovate` with the Node and pnpm versions specified by that checkout. Set `RENOVATE_TOKEN` in your environment to a GitHub token that can read this repository.

Run the following from the Renovate checkout. The first run uses the PR's base commit. The second uses the PR head that adds the Module Federation mapping.

```sh
git fetch https://github.com/renovatebot/renovate.git main pull/48733/head
git switch --detach 98f0856ec262ce8e53607425d5cc799b50922324
pnpm install --frozen-lockfile
LOG_LEVEL=debug pnpm start --dry-run=full aeifn/renovate-module-federation-repro

git switch --detach 29844cc803062846f3df716681a1292efd794c4f
pnpm install --frozen-lockfile
LOG_LEVEL=debug pnpm start --dry-run=full aeifn/renovate-module-federation-repro
```

## Expected results

- **Base commit:** Renovate proposes separate updates to 2.9.7 for `@module-federation/cli`, `@module-federation/runtime-core`, and `@module-federation/sdk`.
- **PR head:** Renovate proposes one update branch and pull request containing all three upgrades to 2.9.7.

Compare the planned branches in the debug output. Both runs use dry-run mode.
