## Reference: which extension demonstrates what

| To see | Read |
|---|---|
| the smallest possible action, `requiresApp`, `runAppleScript` and the `automation` entitlement | `extensions/bob-translate/` |
| a view action: `<Panel>` layout, `agent.ask`, a `Form` the user edits before anything is written | `extensions/reminders/`, `extensions/apple-notes/` |
| OCR for a captured image, handed to another app | `extensions/cuecue-translate/` |
| `fetch` + `secrets`, `ctx.translate`, `ctx.sources`, `<Action.ReplaceSelection>`, a `choice` option | no extension here yet — the shapes are in `types/` |
| a hook, an action on three surfaces, a view, a panel, a `folder` option with `defaultPath`, `reads` | no extension here yet — the contracts are in the AtAt repo's `content/docs/internal/features/extension-system.md` |
| a zero-entitlement action that only computes | `extensions/format-json/` |
| localized user-visible strings | `extensions/reminders/src/text.ts` |
| a panel: list, detail, page-level action, confirmed delete | no extension here yet — see the `<Panel>` section above |
| a panel driving another app through `runAppleScript`, with the user's text passed as data and never spliced into the script | `extensions/reminders/`, `extensions/apple-notes/` |
| `reads`, `files.roots`, and parsing another app's files as data | no extension here yet — the contracts are in the AtAt repo's `content/docs/internal/features/extension-system.md` |
| smoke scenarios | `extensions/counts/smoke/`, `extensions/reminders/smoke/` |

## Reference: gotchas

- Three action surfaces exist — `selectionBar`, `clipboardHistory` and `captureQuickAccess` —
  and a view renders either as a Settings panel or in the floating window a view action opens.
  There is no surface while capturing, on the agent's answer, or on a composer pill yet.
- The identifier appears three times — directory name, `extension.json`'s `identifier`, and the
  install directory. Renaming means all three, and `pnpm validate` fails until they agree.
- `after: "paste"` degrades to a copy plus a toast when the selection snapshot has expired.
  `ctx.paste` works only inside an action, only with a live selection.
- Several extensions on one hook run in install order, and a transforming hook's output is the next
  extension's input. Return `{ action: "ignore" }` from `clipboardIngest` and the entry is dropped
  and the rest of the chain skipped.
- `ctx.clipboard.copy` is registered with the host first, so an extension's own write never
  re-triggers its own `clipboardIngest`.
- Sensitive clipboard types and secure-input selections are filtered by AtAt before any hook
  runs. An extension never sees them and needs no guard of its own.
- `capture` transforms by writing the new file to `input.outputPath` and returning
  `{ action: "replace" }`; the original is left alone otherwise.
- `ctx.ocr` accepts only a path this call was handed.
- `networkHosts` is this directory's review rule — exact hostnames, no wildcards, each one the
  code calls — and `pnpm smoke` enforces it. The app itself enforces `https` everywhere, plus
  plain `http` to `127.0.0.1` and `localhost` for a service the user runs themselves.
- `ctx.runAppleScript(source, input?)` is the Text Selection AppleScript action reached from a
  extension: with `input` the host calls the script's `on atatSelection(selectedText)` handler, so
  the same script works in both places; without it the script runs top to bottom. Source is
  capped at 64 KB, the result comes back as text, and a script that never returns cannot be
  cancelled — keep it short and let the target app do the waiting.
- `ctx.favorites.add(text)` needs no entitlement; the Favorite is attributed to AtAt, not to
  the app the text came from.
- `ctx.agent.ask` borrows the user's own configured agent — hosted or CLI, no key of the
  extension's own — carries none of the request's context items, and is limited to 10 calls a
  minute per extension. `{ skill: "name" }` makes the agent follow one of the user's installed
  skills, expanded exactly as the selection bar's skill action expands it; a skill that is not
  installed rejects by name.
- The runtime is ES2023 plus `setTimeout`, `sleep`, `URL`, `URLSearchParams`, `TextEncoder`,
  `TextDecoder`, `atob`, `btoa`, `structuredClone` and `console`. There is no `fs`, `process`,
  `require`, `XMLHttpRequest` or DOM; `tsconfig.json` sets `lib: ["ES2022"]` so the type checker
  refuses to promise otherwise.
- `pnpm validate` refuses `eval`, `new Function`, dynamic `import()` and `WebAssembly` anywhere
  in an extension's source. An extension computes over data it was given.
- Calls that need an entitlement the manifest never declared reject at call time with a message
  naming it — they do not fail at import, so a missing entitlement looks like a runtime error in
  one code path rather than a broken extension.
