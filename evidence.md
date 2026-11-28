Model picker verification

Source before the selected-trigger fix: f38a7d65c5b855aa3f0c953625072f715d32fb60.
Source after the selected-trigger fix: 81090ce2fdb3912b40214a14278de75dfff6b7ae.
Viewport: 1200 x 720, light theme, Chromium, captured 2026-11-28.

These captures render the real shared ModelPicker and ModelDropdown components with their existing shared styles, I18nProvider, and QueryClientProvider. Runtime discovery is replaced by a synthetic catalog. No running workspace, account, agent configuration, or inference endpoint is used.

Catalog fixtures:
- ID gpt-5.6-terra, label gpt-6.2-sol.
- ID gpt-5.6-sol, label gpt-6.2-astra.

Reproduction:
1. Render both controls with the supplied catalog and saved value gpt-5.6-terra. Before the trigger fix, both primary labels display that ID (before-selected.png).
2. Render the updated components with the same input. Both show gpt-6.2-sol; the stored ID remains gpt-5.6-terra (after-selected-sol.png).
3. Open each control and click the gpt-6.2-astra option. The controlled onChange handlers store gpt-5.6-sol and rerender both selected labels as gpt-6.2-astra (after-selected-astra.png).

The neighboring component regression tests assert the callback ID, selected title after controlled rerender, and original ID in tooltip text. The Go parser regressions separately verify the runtime catalog projection and missing-name fallback.

This is controlled component verification, not verification of an installed Multica release, live daemon discovery, or model connectivity.
