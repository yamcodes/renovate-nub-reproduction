# Renovate nub manager reproduction

## Current behavior

Renovate updates `package.json` in a repository that uses `nub.lock`, and leaves `nub.lock` unchanged.
A frozen `nub install` then fails because the lockfile no longer matches the manifest.

## Expected behavior

With the `nub` manager, Renovate updates `lodash` in `package.json` and regenerates `nub.lock` in the same commit.

## Links

- Replacement pull request: https://github.com/renovatebot/renovate/pull/49202
- Original pull request: https://github.com/renovatebot/renovate/pull/44422
