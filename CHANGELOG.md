# Changelog

## 0.1.0-alpha.4

- Load generation settings and the current page ID in the Divi Visual Builder.
- Preserve responsive field values when applying generated desktop text.
- Preserve backslashes in prompts, field content, and generated text.
- Prevent duplicate processing of generation jobs.
- Poll generation status on sites using plain permalinks.
- Remove pending generation events during deactivation and uninstall.
- Require Codex to confirm the restricted permission profile before generation.

This is a staging alpha. Live account generation, Divi Undo and Save, and
target-host compatibility still require testing.

## 0.1.0-alpha.3

- Add Terms of Use and Privacy Policy pages and require administrator acceptance.
- Keep policy acceptance separate from optional service access.

## 0.1.0-alpha.2

- Add owner-bound text-generation jobs and a private Codex App Server client.
- Add a Divi Text module action with a separate preview and guarded Apply.
- Require editor and page access, consent, a nonce, and baseline matching.

## 0.1.0-alpha.1

- Add activation, owner capability, diagnostics, consent, and clean uninstall.
- Add bounded Codex version and model-catalog diagnostics.
- Support the Dark Mode for WP Dashboard palette.
- Add GitHub Release discovery through WordPress's native Update URI hook.
