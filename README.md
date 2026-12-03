# InditexTech/.github

This repository contains the Signoff Check workflow (CLA enforcement) and the organization's public profile README.

## Updating the Signoff Check validator

`.github/workflows/signoff-check.yml` checks out [InditexTech/cla-checker](https://github.com/InditexTech/cla-checker) at a pinned full commit SHA and installs its dependencies with `npm ci --ignore-scripts`. Changes to the validator only take effect after the pinned `ref` is updated here, using the SHA of a commit on the default branch of `cla-checker` that contains `package-lock.json`.
