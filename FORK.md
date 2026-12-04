# vite-ssg fork

This fork provides Unhead 3 SSR compatibility and static-generation fixes for
Vue applications. Its behavior and maintenance policy apply to all consumers.
Fork prereleases use the `-fork.N` suffix, starting with `28.3.0-fork.1`.

Based on upstream v29.0.0 (`b4f69384a584235c614e5e4c72bbd90abd588d12`).
Upstream v29.0.0 merged PR #470 (Unhead 3 SSR renderer) and PR #467
(return-based navigation guard), which earlier fork releases cherry-picked
from v28.3.0. The fork keeps the output, rendering, critical CSS and Vite 8
changes described below, which upstream does not include.

https://github.com/antfu-collective/vite-ssg/pull/470

Validation uses the committed lockfile and pinned pnpm 10.34.9:

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm lint
pnpm typecheck
pnpm pack
```

New prereleases use uploaded GitHub Release assets. The separate distribution
branch remains historical; existing commit pins are preserved. New consumers
should install the uploaded runtime .tgz rather than automatic source archives.
The repository must have immutable releases enabled before publication so assets
and tags cannot be replaced after publishing. Keep the MIT license and credits.

## Output safety and rendering fixes

The canonical output root is resolved once after the client build and reused
for page validation. Existing destination ancestors are still checked per page.

Page output paths are checked after the `htmlFileName` callback. Relative and
native absolute paths are accepted only when their destinations stay inside
`build.outDir`. Paths that escape the output directory, foreign-platform
absolute paths, and Windows drive-relative paths are rejected.
On Windows, colons after the path's root are rejected to block NTFS alternate
data streams, including new streams on hard-linked files. POSIX filenames may
still contain literal colons.
Build logs show the normalized destination relative to the output directory.
Names with trailing dots or spaces are rejected to avoid Windows path aliases.
Backslashes in callback results are treated as directory separators. Existing
file or directory symlinks must resolve within the output directory; internal
symlinks and a symlinked output root remain supported. Dangling symlinks and
existing hard-linked files fail the build. Keep the build workspace under
trusted ownership: this check does not protect against another process
replacing symlinks during a build.

Hard-linked output files are rejected even when all known names are inside
the output directory: the link count cannot identify the locations of other
names. This rejection reports a specific hard-link error and the link count.

Page failures reject `build()` after queued page tasks settle. They prevent the
success message, PWA regeneration, and `onFinished` callback.
If several pages fail, `build()` throws an `AggregateError` listing their
routes and retaining every page error in `errors`. A single failed page
continues to throw its original error. All queued pages still run to completion.

Root-container attributes preserve their original quoting, entities, and
boolean syntax.
Preload and stylesheet links are deduplicated by their `href` and `rel` values.
Relation matching ignores case and surrounding whitespace. URL strings remain
distinct because relative references depend on the page's effective base URL.
For stylesheets, only enabled links with no media condition or `media="all"`
suppress a generated link. Conditional or disabled stylesheets remain intact
and do not prevent the page from receiving unconditional CSS.

Run the focused regressions with:

```sh
pnpm exec vitest run test/build-safety.test.ts test/output-path.test.ts
```

Run the complete validation commands above before publishing a new distribution.

Build fixtures use `.vite-ssg-regression-*` directories under the repository so
they can resolve workspace dependencies. Tests remove them in `finally`; Git
also ignores leftovers from interrupted runs.

## Critical CSS compatibility

Since `28.3.0-fork.2`, the fork requires Beasties `^0.5.5` when critical CSS
generation is enabled. The package supports Node 22.22.2+ on the 22.x line,
24.15.0+ on the 24.x line, or Node 26+. Beasties remains an optional peer; consumers
that use it must update their own dependency alongside the fork. The supported
peer range starts at the tested 0.5.5 baseline. In particular, 0.3.5 can select another page's CSS
when pages share a processor concurrently; its keyframe handling also fails
the regression below. Intermediate lines are not advertised as supported.

The integration keeps the default class and asynchronous `process(html)` API,
including the existing font-inlining and preload options. It does not enable
the new compiler/runtime API or change CSP/preload configuration. Regressions
exercise the real SSG integration, parallel page isolation, font preloads,
keyframes referenced through custom properties, attribute entities, and asset
URLs. They assert that critical CSS is present rather than accepting a build
that silently skipped processing.

```sh
pnpm exec vitest run test/critical.test.ts
```

See the [Beasties 0.5.5 release](https://github.com/danielroe/beasties/releases/tag/v0.5.5)
and [0.5.0 migration notes](https://github.com/danielroe/beasties/releases/tag/v0.5.0).
After merging the source PR, prepare a fresh distribution with its source
commit recorded and rerun the validation above before updating consumers.

## Vite 7 and 8 compatibility

The fork selects the bundler option name from the installed Vite major version:
`build.rollupOptions` on Vite 7 and earlier, `build.rolldownOptions` on Vite 8.
Both the client input and SSR output overrides use that selection, without
translating consumers' bundler-specific settings or changing browser targets.
Consumer options continue to be merged through Vite's configuration API.

The CI compatibility matrix builds the package, checks types, builds all examples
(including PWA, Pinia, and nested routes), and runs the regression suite with
Vite 7.3.8 and 8.4.0. Regression tests inspect configuration before Vite can
normalize deprecated aliases, check custom options survive, and verify generated
HTML. These exact versions are tested baselines, not the complete peer range.
Source and runtime peers both start at Vite 7.3.1 and include Vite 8.
Earlier Vite majors are no longer advertised. The matrix does not establish
coverage for every patch or for future Vite majors.

The matrix first verifies the committed lockfile, then changes the Vite catalog
only inside each disposable CI job and resolves that target's dependency graph.
It asserts the installed version before validation. The normal CI jobs continue
to use the unchanged committed lockfile. No compatibility-specific package or
new runtime dependency is required.

## Upstream v29.0.0 merge

Since `29.0.0-fork.1`, the fork merges upstream v29.0.0. Upstream source
changes beyond PRs #470 and #467 are formatting for `@antfu/eslint-config` v10
and the cac v7 event API in the CLI; both are included. The page renderer keeps
the fork's implementation: upstream v29.0.0 still passes `build.rollupOptions`
on Vite 8, leaves page failures as unhandled queue rejections and has no output
path validation. The single-page example and test follow upstream's `lang="sv"`.
The pkg.pr.new workflow is not adopted, and the fork keeps its pinned actions.

Dependencies follow upstream's catalog, except that the fork resolves only
versions published at least 7 days earlier (`minimumReleaseAge`), with
`trustPolicy: no-downgrade` and pnpm 10.34.9 instead of pnpm 12:

- `@unhead/vue` stays at `^3.4.1`, so consumers that pin Unhead 3.4 keep a
  compatible range; upstream requires `^3.5.5`.
- `@vitejs/plugin-vue`, ESLint, Rollup and vue-router use the newest versions
  old enough for the policy.
- The PWA example keeps `vite-plugin-pwa` 1.2.0 and `workbox-build` 7.4.0.
  `workbox-build` 7.4.1, required by later plugin versions, depends on
  `@trickfilm400/rollup-plugin-off-main-thread`, published without the
  provenance of earlier versions; the trust policy rejects it. Plugin 1.2.0
  does not declare Vite 8 as a peer, so `test/asset.test.ts` checks that the
  regenerated service worker precaches the pre-rendered pages.
- Beasties stays at `^0.5.5`, the tested critical CSS baseline described above;
  upstream requires `^0.5.7`.
- `bumpp` is not added: releases use `scripts/package-release.mjs` and the
  GitHub Release procedure below instead of upstream's `release` script.

Node engines follow jsdom 31: `^22.22.2 || ^24.15.0 || >=26.0.0`, the same as
upstream. Node 20 is no longer supported, and the CI matrix tests 22.x and LTS.

## Return-based navigation guard

Since `28.3.0-fork.5`, the hydration-state guard registered by `ViteSSG` returns
instead of calling `next()`, so vue-router 5 no longer logs the deprecated
callback warning. This cherry-picks commit
`b62a20bf10f62c4bd8c425e519fa3221ea11143a` from upstream PR #467, preserving
its author. The store example is converted the same way.

https://github.com/antfu-collective/vite-ssg/pull/467

Upstream v29.0.0 merged the same change. Return-based guards are also
supported by vue-router 4, so the fork keeps its `^4.0.1 || ^5.0.0` peer range.

## GitHub Release procedure

The source version and runtime package version must match. The next version is
`29.0.0-fork.1`; previously distributed versions and SHAs are never overwritten.
The source package.json is the single source of truth for engines and peers.
The packager preserves those fields instead of substituting a second policy.
It adds no runtime dependencies.

1. Update the source version in a reviewed PR, run CI, and merge to main.
2. Run the manual Release workflow on main. It calls the complete CI workflow,
   including the real-build matrix for Vite 7.3.8 and 8.4.0. Failed checks prevent
   the packaging job from creating a release.
3. The read-only CI artifact job builds with exact Node 24.22.1 and frozen pnpm
   dependencies, then runs release:pack on a clean checkout. This Linux/GNU tar
   command uses pnpm pack as an intermediate, resolves catalogs, removes scripts
   and devDependencies, preserves executables/docs, and records sourceCommit.
   It installs that same .tgz in two temporary projects outside the workspace,
   with Vite 7.3.8 and 8.4.0, strict peers/engines and install scripts disabled.
   Each project builds two routes with rendered head metadata, serialized state,
   hydration markers and actual Beasties critical CSS. No workspace link is used.
4. The CI job uploads only the tested runtime artifact, SHA256SUMS and
   release-manifest.json. A separate publisher job downloads those exact bytes,
   verifies the transfer checksum and source/cleanliness, and creates a draft.
   Only the publisher has contents:write; it never installs dependencies, builds
   source or executes code from the package. All actions are pinned by commit.
   Inspect the draft and its uploaded files before publication.
5. Publish the draft. With repository immutability enabled, the tag and uploaded
   assets become immutable. Only then update consumers to the asset download URL,
   regenerate their lockfiles deliberately, and rerun integration checks.

The workflow has no npm publication step, no tag-push trigger and no automatic
preview publication. It refuses to reuse any existing tag or release, including a draft, and fails
closed if the remote tag lookup fails. The inherited release/bumpp command and
dependency were removed; version changes are reviewed before any tag is created.
Inspect an existing draft before retrying. The manual workflow must first
be merged to the default branch before GitHub allows dispatching it.

To build a local preview on Linux after the normal validation commands:

```sh
pnpm run release:pack
(cd release-output && sha256sum --check SHA256SUMS)
```

`pnpm pack` alone produces the source-development manifest; release:pack is the
canonical runtime packaging step. Source files, runtime dependency policy, and
package-version selection are committed together. The hosted workflow uses a
fresh checkout of its exact main commit. Packaging rejects tracked modifications
and untracked files by default. Explicit local previews can use
pnpm run release:pack --allow-dirty; their manifest carries dirty:true and
the runtime package carries sourceDirty:true. The installation smoke and
publisher reject dirty artifacts. Such previews must never be published.

The release manifest records the exact Node, zlib and pnpm versions. Normalized
archive metadata and repeated byte comparisons establish reproducibility within
the same toolchain/environment, not across arbitrary zlib or platform versions.
The immutable uploaded asset remains the authoritative downloadable artifact.
