---
id: "0e329777-5408-4c54-8ffb-f2e681217cc5"
title: "DSH black AMOLED theme plugin — implementation and management"
description: "Durable handoff for the @local/dsh-amoled-black-theme client plugin: identity, overrideTokens mechanism, token table, bundle files, and enable/disable/remove procedure."
status: "active"
created_at: "2027-01-02T01:33:33.800Z"
updated_at: "2027-01-02T01:33:33.800Z"
content_hash: "2ab36e68125c7409ce96537e7ba9b83d3214552407cb9071e4de3fc89635e323"
source_paths:
  - "dsh-plugin-amoled-black/package.json"
  - "dsh-plugin-amoled-black/cordis.patch.yml"
  - "dsh-plugin-amoled-black/index.js"
  - "dsh-plugin-amoled-black/client.js"
  - "dsh-plugin-amoled-black/locale/en.json"
  - "dsh-plugin-amoled-black/locale/es.json"
  - "dsh-plugin-amoled-black/icon.svg"
  - "dsh-plugin-amoled-black/docs/DETAIL.md"
  - "dsh-plugin-amoled-black/docs/preview.svg"
session_ids:
  - "mnemon-review-v1-3169d72f-5a6d-44d5-8776-3db49c8034ec"
memory_body_ids:
  []
---

# DSH black AMOLED theme plugin

## What was delivered

A DSH client plugin that overlays near-black AMOLED theme tokens on **both** the light and dark base palettes using the official `theme.overrideTokens(source, tokens)` API. Bundle installed into the web profile and applied with HMR; no restart required. Disabling the plugin drops its override layer, so reverting to the previous theme is immediate.

## Identity

- Package: `@local/dsh-amoled-black-theme` (version 1.0.0)
- Plugin id: `amoled-black-theme`
- Bundle source: `dsh-plugin-amoled-black/`
- Installed copy: `/root/.dsh/profiles/web/node_modules/@local/dsh-amoled-black-theme`
- Install result: `application: applied`, enabled, no warnings; config entry status `absent` (plugin declares no configurable fields — expected)

## Mechanism

The client half (`client.js`) calls `theme.overrideTokens(source, { "<token>": { light, dark } })` on activation, stacking one override layer per source over the active theme. Each token value must supply both `light` and `dark` modes. The presenter consumes the composed snapshot and needs no override awareness.

## Key tokens

| Token | Value |
|---|---|
| `--dsw-alias-bg-base` | `#000000` |
| `--dsw-alias-bg-layer-1` | `#000000` |
| `--dsw-alias-bg-layer-2` | `#0a0a0a` |
| `--dsw-alias-bg-overlay` | `#000000` |
| `--dsw-alias-border-l1` | `#1a1a1a` |
| `--dsw-alias-border-l2` | `#2a2a2a` |
| `--dsw-alias-label-primary` | `#ffffff` |
| `--dsw-alias-brand-primary` | `#00ff00` |

Error/success/warn/idle states use readable colors on black.

## Bundle files

- `package.json` — manifest: export `./client`, `dsh.client` (platform `web`, immediate)
- `cordis.patch.yml` — plugin row `id: amoled-black-theme`
- `index.js` — Host half (empty `apply()`; all work is client-side)
- `client.js` — Client half: injects the token override layer
- `locale/en.json`, `locale/es.json` — `meta.title`/`meta.description`/`meta.detail`
- `icon.svg` — plugin icon (AMOLED screen + green pixel)
- `docs/DETAIL.md` + `docs/preview.svg` — detail document with preview image

## Management

- Disable: `plugin_manager.set_plugin({ target: "@local/dsh-amoled-black-theme", enabled: false })`, or Plugins in the GUI.
- Remove: `remove_bundle` with the same target.
- Reactivate after edits: `set_plugin({ target: "@local/dsh-amoled-black-theme", enabled: true })` triggers HMR recomposition.

## Verification evidence

- pnpm install log: resolved 137, added 0, lockfile passes supply-chain policies; 14 peer-dependency issues reported (pre-existing, not blocking).
- Config list: entry `include:amoled-black-theme`, patchId `amoled-black-theme`, status `absent`, packageDir under profile node_modules.
- Task tree `tree-a0e51902937ac1b8` marked done (progress 1).

Source: checkpoint events 170–186 (file creation), 194 (install), 202/207 (config verification), 213 (tree done).
Related documents: none found (prior document search returned no exact match).
