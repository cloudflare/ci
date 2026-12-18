# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Changed

- Depend on `@cloudflare/sandbox@^0.12.14` instead of the exact `0.12.1` pin.
  This picks up the RPC startup fix from cloudflare/sandbox-sdk#928, where a
  container start could race teardown and leave an instance that never reaches
  `onStart`, and lets consumers take later 0.12 patch releases without npm
  overrides. Keep the Sandbox container image on the same version as the
  installed SDK, for example `docker.io/cloudflare/sandbox:0.12.14`.

## 0.2.0 - 2026-09-14

### Changed

- Sandbox runners now use RPC transport and automatically select the local R2
  backup path when `/dev/fuse` is unavailable, allowing backups and restores to
  work under `wrangler dev` without additional environment configuration.
