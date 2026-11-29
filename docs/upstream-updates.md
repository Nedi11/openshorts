# Upstream updates

Source: https://github.com/mutonby/openshorts
Fork: https://github.com/Nedi11/openshorts (personal branch)

1. Start from clean personal: git fetch origin; git switch personal; git pull --ff-only.
2. git fetch upstream main; git switch -c update/upstream-YYYY-MM-DD.
3. git merge upstream/main. Resolve conflicts by preserving registered implemented behavior.
4. Read the feature register and report each implemented ID. Run python3 scripts/check-custom-features.py, upstream checks and feature behavior tests. Build all images and smoke-test clip generation and scheduling when implemented.
5. Open a PR to personal. Required checks must pass. Review clean merges for behavior regressions too.
6. After merge, update openshorts-selfhost/openshorts.ref to the exact tested fork commit; rebuild and check /health and dashboard. Keep the previous commit and Docker image IDs for rollback. Never delete data volumes during updates.

## History
- 2026-11-05: fork foundation based on upstream 894514049a3c6210a7cd65676344f44371b3717a. Scheduling intentionally deferred until Postiz is deployed and a real Reel publishes.

- Postiz scheduling: SCHED-001 through SCHED-005 implemented with mocked API tests. Preserve postiz_integration.py, PostizSchedule.jsx, its ResultCard hook, child secret filtering and tests/custom/. Run these tests on every merge. Real Postiz publishing acceptance remains pending credentials.

- Editor additions: preserve EDIT-001/002 and CAPTION-001, including CENTER routing before source subtitle trimming, queue decorators and UI, and matching native caption preset fields. Run tests/custom/ plus rerender/reframe/caption endpoint tests on updates.

- Queue reliability: preserve best-effort history persistence, history validation and pruning, same-clip revision checks, guarded UI actions, isolated browser subscribers and the polling timeout/stale-state UI. Run Python queue tests and `node --test src/lib/browserRenderQueue.test.js tests/renderQueue.test.cjs` from dashboard/ on every merge.

- RENDER-001: keep the editor hook path on the existing combined-overlay renderer and preserve the lazy hook-only recipe, caption style/word timing, layouts, audio and unique output names. Regression tests assert one encode and no separate caption reapply during hook updates.

- 2026-11-29: merged upstream main cc07e6d (178 commits: pro mode, GPU hook/caption burn, clean-twin recipes, remote workers, social platforms, multiprocess API, queue lanes). Conflicts resolved preserving every implemented ID: STYLE-001 saved caption default yields only to an explicit pipeline style (pro mode captions) and its plan_only now returns upstream's (vf, generation_id, ass) tuple; CAPTION-004..008 burn kwargs kept next to upstream's `clean` (lazy twin) flag; HOOK-001 custom position kept next to `clean`; GPU-001 VAAPI cache reset kept beside the NVENC reprobe timer; native preset kept with upstream's smaller default (S = 40); AUDIO-001 censored caption words feed upstream's SRT/VTT caption export; EDIT-002/003 queue and SCHED Postiz router kept. CI now also runs upstream's lint step: two pre-existing hook-dependency warnings fixed. Checks: 2710 backend tests pass; frontend lint, 39 node tests and build pass. tests/custom/test_shadow_position.py::test_libass_draws_a_blurred_shadow_under_crisp_text fails identically on personal outside Docker (host libass/fonts), so it is unverified here, not a merge regression. Lazy clean twins (WATERMARK) record only default filter options; self-host never watermarks.
