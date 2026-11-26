# 099 — macOS 15 Support: Action Log

## Timeline

| Date | Change | Ref |
| --- | --- | --- |
| 2026-10-19 | Deployment target to 15.0, SDK-gated Liquid Glass helpers, weak-linked Foundation Models | `382c51c` |
| 2026-10-19 | Swift 6.1 build support: exact package pins, vendored GlyphonKit, explicit isolation, macOS 15 portability fixes, test adjustments | `a4a1d2c` + the follow-up commit below |
| 2026-10-19 | Toolchain moved to Xcode 26.3 / macOS 26.2 SDK (Swift 6.2.4); macOS 26 branches now compile, weak link and macOS 15 runtime verified, app tests green | this commit |
| 2026-10-19 | Review round: `make format-changed` actually formats every changed file, the macOS 15 drag-end fallback runs on a runtime availability check, one Sparkle updater per process, path-derived ids canonicalized through `PathPolicy` | this commit |
| 2026-10-20 | Crash fix: every isolated deinit replaced with a non-isolated one, so teardown never runs through the back-deployed `swift_task_deinitOnExecutor` on macOS 15 | this commit |
| 2026-10-21 | Path-key sweep: `PathPolicy.identifier(for:)` now derives every repository, worktree and open-path key. Twelve call sites still compared a bare `standardizedFileURL.path(…)`, which carries a trailing slash on macOS 15 but not on macOS 26, so the same directory produced two different ids | this commit |
| 2026-10-21 | Crash fix, the sweep's blind spot: a generic class has a *synthesized* isolated deinit, which no `deinit` grep can see. `KeyedDebouncer` gets an explicit `nonisolated deinit {}` — without it Swift 6.2.4's `EarlyPerfInliner` segfaults on `-O` (swiftlang/swift#88173), so no Release build was possible | this commit |
| 2026-11-06 | Runtime defect: the tab bar's horizontal `ScrollView` under the transparent titlebar keeps its clip view full-bleed and pads the scroll content down by the top safe-area inset while sizing the document view to the content's height, so every tab renders outside its hit-testable bounds and clicks, hover, and middle-click never reach it. The strip is hosted in its own `NSHostingView` now | this commit |

## Outcome & current state (as of 2026-10-19)

`App/Project.swift` and the three app xcconfigs now describe one configuration that builds
with Swift 6.1 and keeps the macOS 26 features:

- **SDK gate.** `App/Config/App.xcconfig` defines `PROWL_LIQUID_GLASS` for
  `sdk=macosx2*`, so `App/Sources/Support/LiquidGlassSupport.swift` compiles the Liquid Glass
  branches only when the selected SDK has those symbols. On the macOS 15.5 SDK
  `xcodebuild -showBuildSettings` reports `SWIFT_ACTIVE_COMPILATION_CONDITIONS = DEBUG` and no
  `-weak_framework FoundationModels`; on the macOS 26.2 SDK it reports the condition and the
  weak framework, and the built app carries `LC_LOAD_WEAK_DYLIB` for FoundationModels.
- **Dependency pins.** `App/Project.swift` pins the exact versions listed in
  `000-plan.md`; `.package.resolved` and `CLI/Package.resolved` were regenerated from them.
  `Shared`, `CLI`, and `Mirror/Relay` declare `swift-tools-version: 6.1`.
- **Vendored GlyphonKit.** `ThirdParty/GlyphonKit` (see `PATCHES.md`) replaces the upstream
  package reference; the model pipeline is behind `canImport` + `@available` and the module
  no longer autolinks FoundationModels strongly.
- **Explicit isolation.** `MainActor.assumeIsolated` around main-actor clients in reducers
  (safe because TCA's `Send` is `@MainActor`, so every action reaches the reducer on the main
  actor), `@MainActor` on `CommandHandler` and the async `WorkflowRunsFeature.perform`,
  `@preconcurrency` conformances for the AppKit/UserNotifications protocols whose requirements
  are nonisolated in the macOS 15 SDK, `nonisolated(unsafe)` for `Animatable` data and the
  deinit-only handles, and `#if compiler(>=6.2)` fallbacks for `isolated deinit`.
- **Portability fixes.** `GitClient.canonicalWorktreePath` and the `ProjectWorkspace` member
  paths drop the trailing slash macOS 15 appends to existing directories (this also makes
  worktree IDs clean, so `prowl focus /tmp/repo` resolves), `RemoteCommandRunner` uses
  `posix_spawn_file_actions_addchdir_np`, and `ConcentricRectangle`,
  `onDragSessionUpdated`, `Button(LocalizedStringResource)`, and `Observations` have
  fallbacks.
- **Test-side adaptations.** Suites that call main-actor statics are `@MainActor`; path and
  URL comparisons tolerate the trailing-slash difference; `ObservationsCompat` polls in the
  mirror tests; `CLIInstallClient` finds the bundled CLI through `Bundle.bundleURL` because
  `Bundle.resourceURL` is relative in the Swift Testing host.

## Verification performed

- App build: `xcodebuild build` with both Xcode 16.4 / macOS 15.5 SDK and Xcode 26.3 /
  macOS 26.2 SDK, target macOS 15.0 — `BUILD SUCCEEDED` in both, with the macOS 26 branches
  compiled in the latter and `PROWL_LIQUID_GLASS` defined.
- Building against the macOS 26 SDK needed six fixes that do not exist on the 15.5 SDK:
  `@available(macOS 26.0, iOS 26.0, *)` on GlyphonKit's `@Generable`/`@Guide` pipeline and its
  model functions, explicit `return` in `AIAvailability.current`, `nonisolated` on
  `BundledCLILocator.url` under default MainActor isolation, inlined cleanup in the
  `isolated deinit` branches, and runtime `#available` guards around `ConcentricRectangle` and
  `onDragSessionUpdated` (they are 26-only at runtime too, not just at compile time).
- App run (macOS 15.7.2, Debug build from the macOS 26.2 SDK): `otool -l` shows
  FoundationModels as `LC_LOAD_WEAK_DYLIB`, and the app launches, opens `/tmp/prowl-e2e`, and its
  `prowl` CLI round-trips — `list`, `open`, `focus`, `create tab`, `canvas show/hide`,
  `agents`, `profiles list`, and `send --capture` (a shell printed `15.7.2`). No crash
  reports after the dependency-resolution fix.
- Tests, main partition in a copy of the checkout outside `~/Documents` (the app test host
  cannot read repository fixtures from `~/Documents` without a TCC grant), Xcode 26.3,
  parallel: **4106 passed, 0 failed of 4112**. The six mirror/event-monitor/shell-cancellation
  tests that the Makefile runs separately also pass on Xcode 26.3, so the whole app suite is
  green.
- `ShelfSpineMotionTests` was the last failure: on macOS 15 SwiftUI animates the spine's layer
  geometry without moving the hosted NSView's frame each frame, so sampling the frame saw only
  the endpoints. The test now samples the animated width value and keeps the final-frame and
  instant-chrome assertions.
- Parallel app tests work again on Xcode 26 (`swift-testing`'s "Test already started"
  assertion was a 6.1-era bug), so `APP_TEST_PARALLEL_ARGS` is empty by default again and only
  kept as a diagnostic switch.
- `make format-changed` was silently a no-op on macOS's bash 3.2 (`mapfile`); it now builds
  the file list with `printf`/`xargs -0`.
- `make check` passes end to end (format-changed, format-lint, swiftlint, script tests,
  workflow/legacy naming, string-catalog check) once the machine has Python 3.13 and
  swift-format 604 from Homebrew; the Makefile's `format-changed` no longer needs bash 4's
  `mapfile`, which macOS's `/bin/bash` lacks.

## Deviations from plan

- The plan listed "Xcode 16.4 / Swift 6.1" as a non-goal. The machine started on Xcode 16.4,
  so the implementation also supports Swift 6.1 (pins, tools versions, explicit isolation).
  Xcode 26.3 was installed later and now builds the macOS 26 branches; the 6.1 fallbacks stay
  for machines that still use an older Xcode.
- The plan's SDK gate was `#if compiler(>=6.2)`; it is `#if PROWL_LIQUID_GLASS` because a
  Swift 6.2 compiler also builds against the macOS 15 SDK.
- The plan did not anticipate the Foundation trailing-slash difference, the `_np` spawn
  symbol, the `UpdaterClient` dependency being resolved off the main actor, or the deinit
  access rules. All are recorded above.

## Review corrections (2026-10-19)

A read-through of the branch before publishing found six defects; all are fixed here.

- `make format-changed` piped the newline-joined file list into `printf '%s\0'` as one argument,
  so with two or more changed files `xargs -0` handed `swift-format` a single nonexistent path and
  the target silently formatted nothing — the failure it was written to fix, in a new shape. It now
  converts the list to NUL separators with `tr` and reports the file count.
- `SidebarDragEndMonitor` was armed under `#if !PROWL_LIQUID_GLASS`, which is an SDK check, while
  the macOS 26 path uses a runtime `#available`. On an SDK-26 build running on macOS 15 neither
  path ran, so the drag state it exists to clear was never cleared. It now returns early when
  `onDragSessionUpdated` exists at runtime, and a deferred mouse-up handler from an earlier drag can
  no longer clear a later drag's state (generation guard).
- `UpdaterClient.liveValue` became a computed `static var` that starts an `SPUUpdater` on every
  resolution; only swift-dependencies' per-lineage cache kept a second updater from being created
  with a second (event-less) user driver. The updater is now built once, on main.
- Repository ids, workspace-child ids, and snapshot-restored ids still used raw
  `path(percentEncoded:)`, so on macOS 15 they carried the trailing slash Foundation appends while
  worktree ids did not — and the ids are persisted keys. Everything path-derived now goes through
  `PathPolicy.trimmingTrailingSlash`, which `PathPolicy.normalizePath` also applies.
- `MainActor.assumeIsolated` was wrapped around plain `@Sendable` client closures
  (`CLIInstallClient.installationStatus`/`isUsable`), where it only adds a trap; those calls are
  direct again. The remaining uses all reach genuinely main-actor-bound clients.
- `App.xcconfig` claimed `sdk=macosx2*` covers "every 20-and-later SDK"; it covers macOS 20–29.
  Recorded, together with the `Project.swift` and command-palette comments that described the
  toolchain and the type-checker workaround inaccurately.

## The isolated-deinit crash (2026-10-20)

The Canvas viewport animator aborted the app 35 minutes into a run (`EXC_CRASH`, `SIGABRT`,
`___BUG_IN_CLIENT_OF_LIBMALLOC_POINTER_BEING_FREED_WAS_NOT_ALLOCATED`). The stack is a Shelf
action (`Store.send(.repositories(.worktreeCreation(...)))`) mutating
`pendingTerminalFocusWorktreeIDs`; SwiftUI invalidates the leaving Canvas subgraph from the
observation callback and destroys `CanvasViewportAnimator` while the reducer's
`withDependencies` task-locals are still active. Its `isolated deinit` hops through the
back-deployed `swift_task_deinitOnExecutorMainActorBackDeploy`, whose task-local bookkeeping frees
a record it did not allocate (swiftlang/swift#85204, #88036).

The first fix covered the three Canvas owners. The same shape existed in every other
main-actor class whose deinit runs during normal use, so all of them now take the non-isolated
route: `nonisolated deinit` under Swift 6.2 and `deinit` under 6.1, with the cleanup either
inline over `nonisolated(unsafe)` state or wrapped in `MainActor.assumeIsolated` for objects
AppKit releases on the main thread. `SecureInput` keeps its isolated deinit: it is a `static let`
singleton that only deallocates at process exit, where no task-local is active.

`PersistentPopover`'s coordinator was restored to upstream: the branch had dropped its
`nonisolated` deinit hop and added a `@preconcurrency` conformance, which the Swift 6.2 toolchain
reports as having no effect, and neither was needed to build against the macOS 15 SDK.

## Tab-bar hit testing on macOS 15 (2026-11-06)

On macOS 15.7.2 a project with two or more tabs showed the bar but no tab responded to the mouse:
left-click did not select, hover never revealed the close button, and middle-click did not close.
Selection through the keyboard and through `prowl` still worked, so the tab manager and the
terminal content were fine — the mouse events never reached the tab views.

`recursiveDescription` of the strip's AppKit tree showed the mismatch. The strip's
`PlatformContainer` was `f=(0,-52,2223.5,83)` and its `NSClipView` was full-bleed `(0,0,·,83)`,
while the `DocumentView` was only `(0,0,·,31)` tall and the tab children sat at `y=52.5` inside
it. The 52 is the window's top safe-area inset: SwiftUI padded the scroll content down by it but
sized the document view to the content's declared height only, so the rendered tabs lay outside
the document view's bounds. `NSView.hitTest` walks the AppKit tree (the SwiftUI tab content is
real `_NSInheritedView`s there), so AppKit resolved every click in the bar to the clip view. The
sidebar above uses the same pattern but its clip view *is* inset by the safe area, which is why
only the tab strip broke.

`TerminalTabsView` now hosts its `ScrollView` in an `NSHostingView` (`TabStripScrollHost`),
which starts a plain AppKit container with a zero safe area; the clip view, document view and
tabs then all report `(0,0,·,31)` and hit testing works. A hosting view does not inherit the
surrounding SwiftUI environment, so the strip forwards `CommandKeyObserver`,
`GhosttyShortcutManager`, and `\.resolvedKeybindings` explicitly — without the last one the
Command-key shortcut hints would fall back to the default keybindings. The hosted content keeps
its own `@State` (drag reorder, measured tab frames, edit state) across `rootView` updates.

Verified on macOS 15.7.2 with a Debug build: left-click selects and re-selects across two tabs,
hover shows the close button, middle-click closes, double-click starts an inline rename, and an
eight-tab overflow strip still scrolls to the selected tab. `make check` passes; the app suite
ran 4412 passed / 0 failed. The mirror suite's
`remoteShellCreationInDormantWorktreePreservesHostSelection` still fails for the trailing-slash
id documented above (the test builds its id from `standardizedFileURL.path(…)`), independent of
this change.

## Open questions

- The macOS 26 branches compile and link, but only the macOS 15 *runtime* was exercised here
  (that is what this machine runs). The Liquid Glass rendering itself and the on-device
  branch-name model still need a macOS 26 machine to look at.
- `make test-all`'s iOS and Android mirror suites and the zig-built GhosttyKit path were not
  run in this environment.

## Upstream sync: 731 commits through 73d7f300 (2026-11-26)

The fork merged `onevcat/Prowl` `main` into `master` (731 commits, 23 conflicted files,
1008 files changed). The merge keeps upstream's new repository architecture and moves the
macOS 15 fixes into the places that survive it.

### Architecture choices

- Upstream replaced the URL-based repository roots with `RepositoryLocation` and
  `Repository.terminalWorktree`. The fork keeps that model. Every path-derived ID and
  displayed path is still canonical: `RepositoryLocation.id`, `.path` and `.displayPath`
  now run the URL through `PathPolicy`, so macOS 15's trailing slash cannot split a key.
  Upstream's `RepositoryLocationTests` fixtures that spell a directory ID with a slash and
  the tests that derive IDs from `standardizedFileURL.path(…)` use the canonical form.
  `terminalWorktree` already wraps the same `capabilities` check the fork used, so the
  capability semantics are unchanged.
- The fork's non-isolated deinits survive (`GhosttyRuntime`, `CanvasSupportViews`, and the
  rest), including the compiler-gated `nonisolated deinit` for Swift 6.1 toolchains. Upstream
  added a live-pointer registry to `GhosttyRuntime`; its two sets are now
  `nonisolated(unsafe)` behind an `NSLock`, because a non-isolated deinit must unregister
  them and the runtime can be released off the main actor.
- The sidebar keeps upstream's group/drag-context rewrite. The fork's macOS 15 drag-end
  monitor arms from the new `SidebarLayoutDragContext` in `draggableSidebarItem`, and
  `sidebarDragSessionEnded` still gates `onDragSessionUpdated`.
- Liquid Glass stays behind `prowlGlass`; upstream's newer accessibility container
  (`accessibilityElement(children: .contain)`) is kept alongside it.
- The fork's Makefile `install-release-local` and README fork section are kept. Upstream's
  `ensure-ghostty` dependency and `PROWL_CI_BUILD_SETTINGS` are merged into the local test
  target next to `APP_TEST_PARALLEL_ARGS`.

### New macOS 15 portability findings

- **`Bundle.resourceURL` can be relative.** In the ghostty CLI entry, `appBundle(executableURL:)`
  creates a `Bundle(url:)` whose `resourceURL` is `Contents/Resources` relative to the bundle
  URL on macOS 15 (upstream's macOS 26 CI does not see this). `GhosttyBundledResources.export`
  passed `path(percentEncoded: false)` straight to `GHOSTTY_RESOURCES_DIR`, so libghostty
  resolved it against the caller's working directory: `ghostty +list-themes` found no bundled
  themes unless the shell was inside the app bundle. Resolve with `absoluteURL` before
  exporting. `CLIInstallClient` already worked around the same Foundation behavior by
  building from `bundleURL`.
- **Swift 6.2-only `Observations`.** Upstream's mirror disconnect tests wait on
  `Observations({ host.isOnline(…) })`, which is macOS 26-only. They now use the suite's
  `waitUntil` helper.
- **Mise pins zig 0.17.0, which the public mirrors do not serve yet.** The fork builds with
  the prebuilt GhosttyKit artifact for the merged pin (9811138) and runs make targets with
  `MISE_DISABLE_TOOLS=zig` when zig is not needed; the local zig build path is untested here.
- **docs-ai numbering.** The fork-only entry moved from `083-macos-15-support` to
  `099-macos-15-support` because upstream now owns 083 (`trae-cli-support`) through 098.

### Verification

`make build-app` succeeds against the 9811138 GhosttyKit artifact and Xcode 26.3. `make check`
passes. `make test` passes after adapting the fixtures above; the only failures were
load-dependent flakes that pass when rerun alone (`MirrorHostConversationTests`,
`RemoteShellCommandTests`, `RemoteAgentDetectionTests`). The mirror suite's
`remoteShellCreationInDormantWorktreePreservesHostSelection` now passes: its dormant-folder id
is canonical, so the earlier trailing-slash note above no longer applies.
