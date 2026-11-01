# Agent notes

This repository contains small patches for the Clean Your TV Android TV
launcher, including a weather line supplied by Home Assistant.

- Keep patches minimal and tied to the upstream app version they target.
- Apply and build the patched app against the matching upstream source before
  changing patch behavior. There is no repository test suite.
- Keep private Home Assistant URLs, credentials, and entity identifiers out
  of patches and documentation.
- Before adding or changing workflows, check for reusable workflows or actions
  in [ci-workflows](https://github.com/pschmitt/ci-workflows) and preserve
  existing caller behavior and check coverage.
