# Maintenance and release baseline

Reviewed on December 14, 2026, against `main` at `448d781`. The previous
baseline PR (#54) is merged, but the coordinated `0.2.0` release remains pending.
This maintenance pass updates the workspace toolchain, repairs React dependency
alignment, and makes packaging and scaffold checks prerequisites for publishing.

## Pull request triage

| Open PR | Commits behind / ahead of `main` | Disposition |
| --- | --- | --- |
| [#61](https://github.com/GhostScientist/nearstack/pull/61), maintenance baseline | 0 / 5 | Carry forward all five commits, including the release declaration checks and React notes autosave fix. |
| [#62](https://github.com/GhostScientist/nearstack/pull/62), GitHub Actions | 0 / 1 | All five SHA pins already match the baseline. Keep its reusable CI workflow and release gates. |
| [#55](https://github.com/GhostScientist/nearstack/pull/55), TypeScript ESLint | 0 / 1 | The baseline's 8.71.2 supersedes 8.70.0. |
| [#56](https://github.com/GhostScientist/nearstack/pull/56), Vitest | 0 / 1 | The baseline's matched Vitest and coverage provider at 5.0.5 supersede 5.0.1. |
| [#58](https://github.com/GhostScientist/nearstack/pull/58), Node 26 types | 0 / 1 | Keep Node 22 types to match the minimum runtime. |
| [#64](https://github.com/GhostScientist/nearstack/pull/64), development dependencies | 0 / 1 | The baseline already includes the proposed Prettier, React, and React types versions. Defer the remaining ESLint, WebLLM, fake-indexeddb, and Svelte bumps. |

The two Node jobs in #64 failed because React 19.3.1 was paired with React DOM
19.2.8. The baseline pins both to 19.3.1 in the lockfile and groups them in
Dependabot. The #64 manifests and lockfile overlap the baseline, so keep the
validated package versions intact. The earlier #59 and #60 have closed.

## Branch triage

| Remote branch | Commits behind / ahead of `main` | Disposition |
| --- | --- | --- |
| `claude/react-19-upgrade-Ycgkn` | 84 / 0 | React upgrade merged in #4. |
| `codex/add-sveltekit,-angular,-vue-to-cli` | 69 / 0 | CLI framework support merged in #8. |
| `fix/model-download-state-machine` | 58 / 0 | AI download recovery merged in #16. |
| `ghostscientist-narrow-dependabot-dev-group` | 36 / 0 | Dependabot grouping change merged in #30. |
| `claude/webrtc-p2p-nearstack-g2zFx` | 71 / 1 | Keep the unmerged WebRTC feature separate. |

The WebRTC commit `60ce566` adds CRDTs, signaling, peer connections, and a sync
engine in about 2,200 lines. It has no associated PR. A three-way comparison
with `main` showed conflicts in the RTC manifest, public entrypoint, and
workspace lockfile. It needs review against the current package and browser
interoperability testing. The RTC package on `main` is still a stub.

The only additional local work was `00edf5f` on
`codex/implement-nearstack-mvp-roadmap-phases` (82 commits behind and one ahead
of `main`). It excluded both `__tests__` and colocated `*.test.ts` files from
the core build. The baseline already excluded `__tests__`, so the consolidation
carries over the second pattern. Both existing linked worktrees were clean and
pointed to ancestors of `main`. Local `main` was 59 commits behind `origin/main`.

## Issue reconciliation

The open tracker contains several issues whose implementations landed in #54
or earlier. Review the remaining acceptance criteria before closing them:

| Issues        | Current evidence and remaining work                                                                                                                                                 |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| #13, #14      | AI tests cover retry after failure, deduplicating downloads of the same model, and rejecting competing downloads.                                                                   |
| #22, #23, #25 | CLI validates resolved destinations, substitutes project names literally, and catches errors at its async entrypoint. Scaffold tests cover invalid targets and cancelled overwrite. |
| #24           | Lint passes and the public generic types have been tightened.                                                                                                                       |
| #35, #38      | Core has shared notifications, ordered migrations with rollback, persistence requests, and documented quota errors. Migration and notification tests pass.                          |
| #39           | Svelte exposes async state, write failures, reactive queries, and teardown tests. Check the issue's explicit storage-read rejection scenarios before closing.                       |
| #40           | Core coverage runs in CI. Excluding `schema.test.ts` lowers branch coverage to 58.06%, below the 60% floor, and fails as intended.                                                  |
| #32           | All four generated apps build against locally packed packages. The requested deliberate API-break negative test still needs explicit evidence before closure.                       |
| #34           | Version alignment, package checks, and publishing automation exist. Actual publication, registry credential setup, and a dated released changelog entry remain outstanding.         |
| #1            | The project structure exists; the issue has no acceptance criteria. Confirm its intent before closing.                                                                              |

## Validation and recurring maintenance

Use Node 22.14 or newer and the pnpm version recorded in `package.json`.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm lint
pnpm exec prettier --check 'packages/*/src/**/*.{ts,tsx,json}'
pnpm --filter @nearstack-dev/core test:coverage
pnpm --filter @nearstack-dev/ai test:coverage
pnpm release:check
pnpm release:dry-run
pnpm test:scaffolds
pnpm audit
```

CI runs builds, tests, and coverage on Node 22 and 24; checks all four scaffold
builds; and validates packed entrypoints on Node 22. A weekly Monday run at
10:40 UTC repeats these checks and audits workspace dependencies, including when
no code changes. Dependabot checks both the workspace and the four independent
template manifests weekly.

The October maintenance audit went from 11 workspace advisories (6 high,
3 moderate, 2 low) to zero.
The targeted `tsup@8>esbuild` override supplies patched esbuild 0.28.2. Remove
it when a compatible tsup release supplies a patched version itself; tsup 9
requires a newer minimum Node version than this project currently declares.

The workspace audit does **not** cover independently installed template
dependencies. Template framework modernization remains a separate priority:
the templates still use Vite 5, Svelte 4, and Angular 18. Their build checks
establish compilation compatibility, not browser interaction, WebGPU inference,
or a clean security audit of those generated dependency trees.

Main's active rules prevent deletion and force pushes, but do not require PR
reviews or passing status checks. Configure required checks for both Node builds,
lint, and all four scaffold jobs before relying on CI as a merge gate. Repository
rules were inspected but not changed in this PR.

## Publishing the pending release

1. Merge the maintenance PR only after its CI checks pass. Review the remaining
   template and release issues before choosing a publication date.
2. Confirm all seven package versions and template ranges match the intended
   release using `pnpm release:check`. Run `pnpm release:dry-run` and
   `pnpm test:scaffolds`; these commands do not publish.
3. Confirm npm scope access and a scoped `NPM_TOKEN` repository secret. Check
   the registry for existing versions before publishing; the dry run does not
   verify account permissions or version availability.
4. Create the matching version tag on the reviewed commit, or manually dispatch
   **Release** on `main`. Tag runs must match the root version exactly; manual
   branch runs are restricted to `main`.
5. The release workflow runs the full CI workflow first, then rebuilds the same
   commit with the frozen lockfile and publishes with provenance. It does not
   promote the dry-run archives themselves.
6. Verify the registry versions and install a fresh scaffold from the published
   CLI. Only then mark `0.2.0` as released with its actual date and reconcile #34.

If publication stops partway through, inspect which versions reached npm and
which packages failed before retrying the same reviewed tag. Never overwrite or
reuse a published version for changed code. A correction to shipped code needs
a new coordinated version, matching template ranges, and a new release tag.
