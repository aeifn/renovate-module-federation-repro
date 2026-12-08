# Renovate Module Federation reproduction

Run Renovate with npm package updates enabled against this repository.

## Current behavior

Renovate proposes separate patch updates for the three Module Federation packages.

## Expected behavior

Renovate groups the patch updates from `module-federation/core` into one pull request.
