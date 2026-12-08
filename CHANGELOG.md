# Changelog

## 1.1.0 - 2026-12-08

Additive: time-based evaluation for shaders and offline rendering, output-latency
compensation on the audio transports, and duration getters on the Engines. No
1.0 API is removed or renamed.

### Published

- Published `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` at
  `1.1.0` under the `latest` dist-tag, with npm provenance attestations.
  - [`@vixeq/core@1.1.0`](https://www.npmjs.com/package/@vixeq/core/v/1.1.0)
  - [`@vixeq/react@1.1.0`](https://www.npmjs.com/package/@vixeq/react/v/1.1.0)
  - [`@vixeq/player-react@1.1.0`](https://www.npmjs.com/package/@vixeq/player-react/v/1.1.0)
- Verified release gates before publish: typecheck, build, unit tests, API
  checks, behavior matrix, packed-package smoke (every official example built
  against the packed tarballs), CI on the version-bump PR (Node 22/24/26, E2E,
  docs), and the Publish workflow's dry run and gates.
- Validated the packed packages in a real consumer before publish, a site of
  music-synced shader loops built on frapx. Its song uniforms moved from
  hand-written step lookups to `lastStepAt`, `hold`, and `sampleProject` with
  its offline renders unchanged byte for byte, and a new piece drives its
  motion with `envelopeAt` (`leadMs`) and `lastStepAt`. It type-checks,
  builds, runs in a browser, and renders the same frames from the registry
  packages.
- Verified the provenance attestation: `dist.attestations` is present on all
  three packages, and `npm audit signatures` in a clean consumer reports
  verified registry signatures and attestations.
- Verified against clean consumers installing from the npm registry (not
  local tarballs), on React 19 with TypeScript 6.0, React 18, TypeScript 5.5,
  and TypeScript 7.0: ESM/CJS imports, Timeline/Arrangement migration APIs,
  public types, React SSR, and Vite builds all pass, and on React 19 every
  official example builds against them. `publint` and Are The Types Wrong
  (`node16`) pass on the registry packages.

### Added

- `@vixeq/core`: `latencyCompensation` on `createAudioBufferTransport` and
  `createMediaElementTransport` reports the position the listener hears
  instead of the one the audio clock has scheduled
  ([#6](https://github.com/kramhash/vixeq/issues/6)). It takes `"output"`
  (the `AudioContext`'s `baseLatency + outputLatency`, read on every query;
  the media-element transport needs its `audioContext` option for it), a
  fixed number of ms, or a function returning ms on every query. While
  playing, the position holds at its start for the latency after `play` and
  `seek`, `loop` and `ended` fire when the heard position reaches the
  boundary, and the position never moves backward when the latency grows.
  Paused, stopped, and ended positions are not shifted. Off by default; the
  new `LatencyCompensation` type is exported.

- `@vixeq/core`: time-based evaluation for shaders and offline rendering,
  as pure functions of the position
  ([#5](https://github.com/kramhash/vixeq/issues/5)):
  - `sampleProject(project, positionMs, easing?)` samples a
    `SequenceProject` without an engine. Any finite position wraps around the
    pattern, negative positions included. For non-negative positions it
    equals `SequencerEngine#sampleChannelsAt`, which now uses it.
  - `lastStepAt` / `nextStepAt` return the last step at or before, or the
    first step after, a position whose value is greater than 0, on a track
    named by id, in a `SequenceProject` or an `ArrangementProject` (across
    sections, gaps, and with `loop` the loop point).
  - `envelopeAt` is a trigger envelope evaluated from the position alone. It
    rises over `leadMs` before each step, peaks on the step, and falls over
    `decayMs`.
  - `hold`, an easing that keeps each step's own value for the whole step.
  - `sampleArrangement` takes `{ loop: true }` as a fifth argument to wrap
    beats into the local loop.
- `@vixeq/core`: `sampleProject` also samples an `ArrangementProject` at a
  transport position in ms, with `{ loop }` as a fourth argument. It wraps
  and snaps step starts like `ArrangementEngine`, which avoids converting
  with `msToBeat` (which clamps negative positions and can land an ulp before
  a step start at odd tempos). `ArrangementEngine#sampleChannelsAt` now uses
  it, so a transport that reports a non-finite position (outside the
  `PlaybackTransport` contract) makes `ArrangementEngine` sampling throw a
  `RangeError` instead of returning zeros
  ([#47](https://github.com/kramhash/vixeq/issues/47)).
- `@vixeq/core`: `getDurationMs()` and `getDurationBeats()` on
  `SequencerEngine`, `ArrangementEngine`, and `TimelineEngine` report where the
  project ends: for Arrangement and Timeline, local end (`durationBeats`, and
  its transport position in ms, which includes `startPositionMs`); for the
  Sequencer, one pass of the pattern, which keeps looping past it. They follow
  `setProject` and throw `TRANSPORT_DISPOSED` after `dispose()`, like the other
  Engine methods. This is the project's end, not the media length that
  `transport.getDurationMs()` reports
  ([#45](https://github.com/kramhash/vixeq/issues/45)).

### Changed

- Playground (not published): the visualizer runs on `@frapx/fx-canvas` and
  `@frapx/glsl-noise`, which replace the deprecated `@frapx/shader` and
  `@frapx/shader-noise`. Apart from dimming while not playing, its uniforms
  are a pure function of the engine's position, bound with `bindUniforms` and
  built on `envelopeAt` / `lastStepAt`, instead of envelopes excited by step
  events and decayed in its own animation loop. The picture now stops with
  playback and follows seeks; while not playing, selecting a step previews the
  frame at that step's start
  ([#7](https://github.com/kramhash/vixeq/issues/7)).

### Fixed

- `@vixeq/core`: at some tempos, `SequencerEngine` resolved a position
  exactly on a step's start (`k * stepMs`) as the previous step, because
  `positionMs / stepMs` rounded just below `k`. `sampleChannelsAt` sampled the
  previous step there, and `seekStep(k)` reported step `k - 1` as the current
  step and in its step event. Step boundaries are now decided in ms, as
  `lastStepAt` does, so only positions within an ulp of a step start change
  ([#53](https://github.com/kramhash/vixeq/issues/53)).

## 1.0.0 - 2026-10-30

First stable release. The API is the same as `1.0.0-rc.2`, and from here
`@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` follow the semver
policy in [`SUPPORT.md`](./SUPPORT.md): breaking changes only in a major
release, deprecations kept for at least two minor releases.

`1.0.0-rc.2` was validated in a real consumer before promotion: the frapx
integration lab was upgraded from 0.9.0 using only the migration notes, then
type-checked, built, and exercised in a browser (sequence playback and
editing, audio-synced Arrangement playback, and shader output).

### Published

- Published `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` at
  `1.0.0` under the `latest` dist-tag, with npm provenance attestations.
  - [`@vixeq/core@1.0.0`](https://www.npmjs.com/package/@vixeq/core/v/1.0.0)
  - [`@vixeq/react@1.0.0`](https://www.npmjs.com/package/@vixeq/react/v/1.0.0)
  - [`@vixeq/player-react@1.0.0`](https://www.npmjs.com/package/@vixeq/player-react/v/1.0.0)
- Verified release gates before publish: typecheck, build, unit tests,
  coverage thresholds, API checks (no change from `1.0.0-rc.2`), behavior
  matrix, packed-package smoke (including the `^1.0.0` peer ranges and every
  official example built against the packed tarballs), React 18 and
  TypeScript 5.5 / 7.0 smoke fixtures, browser E2E, and the Publish
  workflow's dry run and gates (Node 22/24/26, E2E, docs).
- Verified the provenance attestation: `dist.attestations` is present on all
  three packages.
- Verified against clean consumers installing from the npm registry (not
  local tarballs), on React 19 with TypeScript 6.0, React 18, TypeScript 5.5,
  and TypeScript 7.0: ESM/CJS imports, Timeline/Arrangement migration APIs,
  public types, React SSR, and `@vixeq/player-react/styles.css` Vite
  resolution all pass; `publint` and Are The Types Wrong (`node16`) pass on
  the registry packages.

### Upgrading from 0.9.0

`0.9.0` is the previous stable release. The changes since then are listed
under `1.0.0-rc.1` and `1.0.0-rc.2` below; in short:

1. Use Node.js 22 or later and TypeScript 5.5 or later.
2. Install the three packages side by side
   (`npm install @vixeq/core @vixeq/react @vixeq/player-react`): `@vixeq/react`
   and `@vixeq/player-react` now take `@vixeq/core` (and `@vixeq/react`) as
   peer dependencies.
3. Apply the renames in the
   [naming guide](./docs/migrations/1.0-rc2-naming.md). Its "rc.1" names are
   also the 0.9 names: `useSequencerEngine` → `useSequencer`, transport
   `seekMs` → `seekPositionMs`, Arrangement `getArrangement` /
   `setArrangement` / `arrangement` → `getProject` / `setProject` /
   `project`, and `MutableRefObject` → `ReadonlyRef`. TypeScript reports each
   call site.
4. Replace the removed exports listed under `1.0.0-rc.2` → Breaking (for
   example `clamp01`, `normalizeTempos`).
5. Generated track ids are now project-local (`track-1`, `track-2`, ...), so
   two projects built with the same options share ids. If several patterns in
   one Arrangement must stay separate channels, pass explicit ids
   (`createProject({ tracks: [{ id: "intro-lead" }] })`). Code that looks
   tracks up by name is unaffected.
6. A negative `TimingMap.startPositionMs` is no longer clamped to 0. Drop it
   to keep the old timing.
7. Pass every required field to `addTimelineEvent` / `addTimelineTrack`, and
   change a union event's `type` and `data` together in
   `updateTimelineEvent`.
8. Check saved Sequence projects with `validateProject`: one without
   `stepsPerBeat` is now rejected; repair it with `normalizeProject`.

The Engines also changed behavior in edge cases (listener re-entrancy,
delayed ticks across loop wraps, `pause` at local end, seeking past local
end); see Changed and Fixed under both RCs.

### Known caveats

- Browser support follows the locked Playwright browser set recorded in
  [`SUPPORT.md`](./SUPPORT.md).
- WebKit and CI Firefox browser E2E do not assert real WebAudio playback
  start/progression when Linux headless Playwright cannot start or advance
  `AudioContext.currentTime`.
- Node.js 20 is not supported for the 1.0 line.

## 1.0.0-rc.2 - 2026-10-26

Second release candidate for `1.0.0`, with the fixes from the pre-1.0 API
audit
([`docs/reviews/rc2-api-audit-claude.md`](docs/reviews/rc2-api-audit-claude.md)).
They change the public API, so the 14-day observation period restarts from
this release; `1.0.0` follows it unless a blocker needs another RC. The
renames are collected in the
[rc.1 → rc.2 naming guide](./docs/migrations/1.0-rc2-naming.md).

### Published

- Published `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` at
  `1.0.0-rc.2` under the `next` dist-tag, with npm provenance attestations.
  `latest` stays on `0.9.0`; install the RC with `@next` or the exact
  version.
  - [`@vixeq/core@1.0.0-rc.2`](https://www.npmjs.com/package/@vixeq/core/v/1.0.0-rc.2)
  - [`@vixeq/react@1.0.0-rc.2`](https://www.npmjs.com/package/@vixeq/react/v/1.0.0-rc.2)
  - [`@vixeq/player-react@1.0.0-rc.2`](https://www.npmjs.com/package/@vixeq/player-react/v/1.0.0-rc.2)
- Verified release gates before publish: typecheck, build, unit tests,
  coverage thresholds, API checks (with `ae-undocumented` as an error),
  behavior matrix, packed-package smoke (including the `^1.0.0-rc.2` peer
  ranges and every official example built against the packed tarballs),
  React 18 and TypeScript 5.5 / 7.0 smoke fixtures, browser E2E, and the
  Publish workflow's dry run and gates (Node 22/24/26, E2E, docs).
- Verified the provenance attestation: `dist.attestations` is present on all
  three packages, and the Publish workflow's new attestation check passed.
- Verified against clean consumers installing from the npm registry (not
  local tarballs), on React 19 with TypeScript 6.0, React 18, TypeScript 5.5,
  and TypeScript 7.0: ESM/CJS imports, Timeline/Arrangement migration APIs,
  public types, React SSR, and `@vixeq/player-react/styles.css` Vite
  resolution all pass; `publint` and Are The Types Wrong (`node16`) pass on
  the registry packages.

### Known caveats

- Browser support follows the locked Playwright browser set recorded in
  [`SUPPORT.md`](./SUPPORT.md).
- WebKit and CI Firefox browser E2E do not assert real WebAudio playback
  start/progression when Linux headless Playwright cannot start or advance
  `AudioContext.currentTime`.
- Node.js 20 is not supported for the 1.0 line.

### Upgrading from 1.0.0-rc.1

1. Install `@vixeq/core` next to `@vixeq/react`, and `@vixeq/core` and
   `@vixeq/react` next to `@vixeq/player-react`: they are now peer
   dependencies.
2. Apply the renames in the
   [naming guide](./docs/migrations/1.0-rc2-naming.md): transport
   `seekPositionMs`, Arrangement `getProject` / `setProject` / `project`,
   `useSequencer`, and `ReadonlyRef`. TypeScript reports each call site.
3. Replace removed exports (listed under Breaking) with the alternatives
   given there.
4. Pass every required field to `addTimelineEvent` / `addTimelineTrack`, and
   change a union event's `type` and `data` together in
   `updateTimelineEvent`. Calls that now fail to compile already threw at
   runtime, except a `type`-only or `data`-only patch on a union event.
5. Check saved Sequence projects with `validateProject`: one without
   `stepsPerBeat` is now rejected; repair it with `normalizeProject`.

### Breaking

- Removed exports that the 1.0 contract does not promise
  ([#17](https://github.com/kramhash/vixeq/issues/17)):
  - `@vixeq/core`: `SequencerTransport` and `TransportEvent` (pre-0.7 types,
    replaced by `PlaybackTransport` and `EnginePlaybackEvent`), the
    never-assigned `StepEvent.timestamp` and `ProjectEvent.timestamp`,
    `PlaybackOperation` (referenced by no signature), `clamp` and `clamp01`
    (generic arithmetic; `clamp01` also mapped `NaN` to 0, so inline
    `Math.min(1, Math.max(0, Number.isFinite(value) ? value : 0))`), and
    `normalizeTempoEvent` / `normalizeTempos` (use `normalizeTimingMap`).
  - `@vixeq/player-react`: `SequencePlayerTransportState` (an unused mirror of
    the hook state; use the `@vixeq/react` hook types) and
    `SequencePlayerBaseProps` (identical to `SequencePlayerProps`).
- `PlaybackTransport.seekMs` is renamed to `seekPositionMs`, the name every
  Engine, hook, and player ref already uses. Custom transports rename the
  method, and code that seeks a transport directly renames the call
  ([#21](https://github.com/kramhash/vixeq/issues/21)).
- Arrangement uses the same "project" vocabulary as Sequencer and Timeline
  ([#22](https://github.com/kramhash/vixeq/issues/22)):
  - `ArrangementEngine.getArrangement()` / `setArrangement()` are now
    `getProject()` / `setProject()`.
  - The `"project"` event (`ArrangementProjectEvent`) carries `project` /
    `previousProject` instead of `arrangement` / `previousArrangement`.
  - `useArrangement` takes `project` instead of `arrangement`.

  The pure functions (`createArrangement`, `normalizeArrangement`,
  `validateArrangement`, ...) keep their names.
- `@vixeq/react` takes `@vixeq/core` as a peer dependency, and
  `@vixeq/player-react` takes both `@vixeq/core` and `@vixeq/react`, each at
  `^1.0.0-rc.2`. They used to be exact-pinned dependencies, so a core of a
  different version in the app installed a second copy: the hooks' engine
  types no longer matched the app's, and `useAnimatedChannels` rethrew
  disposal errors. Install the packages side by side
  (`npm install @vixeq/core @vixeq/react @vixeq/player-react`)
  ([#20](https://github.com/kramhash/vixeq/issues/20)).
- Timeline update helper inputs are narrower (TypeScript only;
  [#18](https://github.com/kramhash/vixeq/issues/18)):
  - `addTimelineEvent` and `addTimelineTrack` take every required field
    except `id` (`TimelineEventInput`). Calls that omitted one compiled but
    always threw a `TypeError`; they now fail to compile.
  - `updateTimelineEvent` takes a `TimelineEventPatch`, which excludes `id`
    (it was ignored). When the event type is a union, `type` and `data`
    change only together, as a pair from one member, so a patch can no
    longer give a `"flash"` event `"fade"` data.
- `@vixeq/react` hook names follow one pattern
  ([#23](https://github.com/kramhash/vixeq/issues/23)):
  - `useSequencerEngine` is now `useSequencer`, with `UseSequencerOptions`,
    `UseSequencerState`, `SequencerPendingOperation`, and
    `SequencerLatestEvent`. The aliases `useSequencePlayer` and
    `SequencePlayerHookState` are removed.
  - `positionRef`, `latestEventRef`, and the `useAnimatedChannels` result are
    typed `ReadonlyRef<T>` (`{ readonly current: T }`, newly exported)
    instead of the deprecated `MutableRefObject<T>`. Reading is unchanged;
    assigning to `current` no longer compiles.

### Added

- `@vixeq/core` exports `MigrationIssue`, the element type of
  `MigrationResult` warnings and errors
  ([#17](https://github.com/kramhash/vixeq/issues/17)).
- All three packages export `./package.json`, declare `engines.node`
  (`>=22`), and declare `sideEffects` (`false`, except
  `@vixeq/player-react/styles.css`)
  ([#20](https://github.com/kramhash/vixeq/issues/20)).
- `@vixeq/core` exports `TimelineEventInput` and `TimelineEventPatch`, the
  argument types of `addTimelineEvent` and `updateTimelineEvent`
  ([#18](https://github.com/kramhash/vixeq/issues/18)).

### Changed

- Naming aligned with the contract, without changing assignability
  ([#21](https://github.com/kramhash/vixeq/issues/21)):
  `PlaybackTransport.subscribe` returns `Unsubscribe`; `sampleChannelsAt` and
  `Envelope.trigger`/`sample` name their argument `positionMs` (the
  `RangeError` message says `positionMs`); `TimelineEngine.getPosition()`
  returns `ChannelPosition`.
- `presets` is deeply frozen. Mutating it used to change the output of
  engines built from it, including values outside 0–1
  ([#25](https://github.com/kramhash/vixeq/issues/25)).
- `SUPPORT.md` states the semver policy for 1.x: values added to emitted
  unions and fields added to emitted payloads are minor changes, consumer
  implemented contracts (`PlaybackTransport`, `PlaybackClock`,
  `ChannelSource`, `Envelope`, `TimelineEventValidator`) gain only optional
  members, every export is public, and projects are treated as immutable
  ([#25](https://github.com/kramhash/vixeq/issues/25)).
- The playback contract lists `"loop"` in `StepEventCause` and no longer
  promises an `iteration` field on Arrangement and Timeline snapshots, which
  was never implemented. `useTimeline` documents that a new
  `eventValidator` reference recreates the engine, and the hooks document
  that their `setLoop` is queued behind earlier commands
  ([#25](https://github.com/kramhash/vixeq/issues/25)).
- Arrangement and Timeline `seekPositionMs` accept a position past the local
  end and behave as a direct transport seek there (without local loop, they
  move to `ended`) instead of throwing `RangeError`. Negative and non-finite
  positions still throw
  ([#24](https://github.com/kramhash/vixeq/issues/24)).
- The Timeline update helpers (`addTimelineEvent`, `updateTimelineEvent`,
  `removeTimelineEvent`, `addTimelineTrack`, `removeTimelineTrack`,
  `setTimelineTrackEnabled`) and `sortTimelineEvents` are generic over the
  event type. A `TimelineProject<MyEvent>` keeps its type through them, so
  it fits `TimelineEngine<MyEvent>` and `useTimeline<MyEvent>` without a
  cast, and the event validator receives `MyEvent`
  ([#18](https://github.com/kramhash/vixeq/issues/18)).
- Every public export has TSDoc, and API Extractor's `ae-undocumented` is an
  error, so a new undocumented export fails `api:check`. The core README and
  guide have a Timeline section, and the code examples in the READMEs and
  guides were checked against the rc.2 API (RC5).

### Fixed

- The Publish workflow attaches npm provenance attestations, which no
  release had so far (`1.0.0-rc.1` and `0.9.0` included). The filtered
  `pnpm publish` dropped the `--provenance` flag before calling npm, so the
  workflow now sets `NPM_CONFIG_PROVENANCE=true`, and fails the run when a
  published version has no attestation
  ([#14](https://github.com/kramhash/vixeq/issues/14)).
- `validateProject` requires `stepsPerBeat`. A project without it used to pass
  validation, and `SequencerEngine` then reported `NaN` for the step index and
  every channel (an Arrangement pattern silently sampled 0). Engine
  constructors, `validateArrangement`, and `migrateArrangementProject` now
  reject such a project or pattern; run data saved before 0.3 (when
  `stepsPerBeat` was added) through `normalizeProject`, which fills in 4
  ([#16](https://github.com/kramhash/vixeq/issues/16)).
- `migrateTimelineProject` accepts a call without options, and
  `TimelineMigrationOptions.durationBeats` is optional, as in
  `migrateArrangementProject`. A missing `durationBeats` returns `ok: false`
  with `TIMELINE_DURATION_BEATS_REQUIRED` instead of throwing a `TypeError`
  ([#19](https://github.com/kramhash/vixeq/issues/19)).
- `useAnimatedChannels` recognizes a disposal error by its name and code
  instead of `instanceof`, so an error from another copy of `@vixeq/core`
  no longer escapes the animation frame loop
  ([#20](https://github.com/kramhash/vixeq/issues/20)).

## 1.0.0-rc.1 - 2026-10-21

First release candidate for `1.0.0`. The public API is frozen for the 14-day
observation period; a blocker or critical fix ships as a new RC and restarts
the period.

### Published

- Published `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` at
  `1.0.0-rc.1` under the `next` dist-tag. `latest` stays on `0.9.0`; install
  the RC with `@next` or the exact version.
  - [`@vixeq/core@1.0.0-rc.1`](https://www.npmjs.com/package/@vixeq/core/v/1.0.0-rc.1)
  - [`@vixeq/react@1.0.0-rc.1`](https://www.npmjs.com/package/@vixeq/react/v/1.0.0-rc.1)
  - [`@vixeq/player-react@1.0.0-rc.1`](https://www.npmjs.com/package/@vixeq/player-react/v/1.0.0-rc.1)
- Verified release gates before publish: typecheck, build, unit tests,
  coverage thresholds, API checks, behavior matrix, packed-package smoke
  (including every official example built against the packed RC tarballs),
  React 18 and TypeScript 5.5 / 7.0 smoke fixtures, browser E2E, and the
  Publish workflow's dry run and gates (Node 22/24/26, E2E, docs).
- Verified against clean consumers installing from the npm registry (not
  local tarballs), on React 19 with TypeScript 6.0, React 18, TypeScript 5.5,
  and TypeScript 7.0: ESM/CJS imports, Timeline/Arrangement migration APIs,
  public types, React SSR, and `@vixeq/player-react/styles.css` Vite
  resolution all pass; `publint` and Are The Types Wrong (`node16`) pass on
  the registry packages.

### Known caveats

- Browser support follows the locked Playwright browser set recorded in
  [`SUPPORT.md`](./SUPPORT.md).
- WebKit and CI Firefox browser E2E do not assert real WebAudio playback
  start/progression when Linux headless Playwright cannot start or advance
  `AudioContext.currentTime`.
- Node.js 20 is not supported for the 1.0 line.
- The packages carry no npm provenance attestation (nor did `0.9.0`),
  although the Publish workflow passes `--provenance`.

### Added

- `@vixeq/core`: callers can supply track ids. `createTrack({ id })` and the
  new `createProject({ tracks: [{ id?, name?, steps?, enabled? }] })` set the
  id (trimmed), and `tracks` also takes each track's initial steps, normalized
  like `createTrack` (one call instead of a `setStepValue()` per step). The
  options type is exported as `CreateTrackOptions`. `createProject()` throws a
  `TypeError` when `tracks` is combined with `trackCount` / `trackNames`, has
  fewer or more entries than `SEQUENCER_LIMITS` allows, or repeats an id.

### Changed

- `@vixeq/core`: generated track ids are Project-local and deterministic
  instead of coming from a module-global counter. `createProject()` yields
  `track-1`…`track-N` on every call, a definition in `tracks` without an id
  gets the first `track-N` no other track in the project uses, `addTrack()`
  takes the first unused `track-N` in its project (reusing a number freed by
  `removeTrack()`), and `createTrack()` without an id returns `track-1`.

  Migration: generated ids no longer continue across projects. Two projects
  created with the same options now share ids, so `unionTrackIds()` and
  `sampleArrangement()` merge their tracks into one channel per id — which is
  what lets a channel mapping work across patterns. Code that relied on ids
  being unique across projects (for example, several patterns in one
  Arrangement that must stay separate channels) should pass explicit ids:

  ```ts
  // Before: track-1 and track-2, depending on call order.
  // After: both are track-1.
  const intro = createProject({ trackCount: 1 });
  const chorus = createProject({ trackCount: 1 });
  ```

  To keep them apart, name them:

  ```ts
  const intro = createProject({ tracks: [{ id: "intro-lead" }] });
  const chorus = createProject({ tracks: [{ id: "chorus-lead" }] });
  ```

  Several `createTrack()` results without ids now collide on `track-1`; give
  each one an id, or build the project with `createProject({ tracks })`.

- The 1.0 support target now covers Node.js 22, 24, and 26 and TypeScript
  `>=5.5` (verified on 5.5, 6.0, and 7.0 consumers); the previous upper bound
  of TypeScript `<6` is removed. The repository builds with TypeScript 6.0.
- Browser E2E now runs on `@playwright/test@1.64.0` (Chromium 156, Firefox
  157, WebKit 27.2).
- Releases are published only by the tag-triggered Publish workflow, after
  every CI gate passes. Prereleases (starting with `1.0.0-rc.1`) use the
  `next` dist-tag instead of `beta`, and each release gets a GitHub Release
  whose notes are its CHANGELOG section.
- `@vixeq/core`: `TimingMap.startPositionMs` may be negative. It puts beat 0
  before transport position 0, for an audio file whose head was clipped or a
  song that starts with a pickup, and `TimelineEngine` / `ArrangementEngine`
  then start mid-beat at transport position 0.
  Previously `createTimingMap()` and `normalizeTimingMap()` silently clamped a
  negative value to 0 and `validateTimingMap()` rejected it.
  - `beatToMs()` returns a negative position for a beat before transport
    position 0, and `msToBeat(timing, 0)` returns the beat at transport
    position 0. Cues, steps, and section boundaries before transport position
    0 are never dispatched; `seekBeat()` to such a beat seeks to transport
    position 0, and each Arrangement loop iteration starts there with the
    section and the step already under way.
  - A Timeline or Arrangement Project whose local end
    (`beatToMs(timing, durationBeats)`) is at or before transport position 0
    is invalid (path `timing.startPositionMs`); `normalizeTimelineProject()`,
    `createTimelineProject()`, `normalizeArrangement()`, and
    `createArrangement()` reset its `startPositionMs` to 0.
  - `migrateTimelineProject()` maps a negative v1 `offsetMs` unchanged instead
    of failing with `TIMELINE_INVALID_OFFSET_MS` (v1 applied it unclamped). It
    still fails for a missing or non-finite `offsetMs`, and now also for one
    that puts local end at or before transport position 0.

  Migration: code that passed a negative `startPositionMs` and relied on the
  clamp gets a different timing now. Pass `0` (or omit it) to keep the old
  result:

  ```ts
  // Before: silently became startPositionMs: 0
  createTimingMap({ bpm: 128, startPositionMs: -29.3 });
  // After: beat 0 is 29.3 ms before transport position 0.
  // To keep the old timing, drop the negative value:
  createTimingMap({ bpm: 128 });
  ```

  A workaround that added the lead to the transport position outside vixeq
  (`transport.getPositionMs() + 29.3`) can move into the `TimingMap` instead.

### Fixed

- `@vixeq/core`: `ArrangementEngine` no longer throws from its scheduling
  timer when a `"step"` listener calls `setArrangement()` while missed steps
  are being replayed and the new arrangement lacks a pattern the remaining
  steps referenced. Catch-up replay now stops once the arrangement is
  replaced.
- `@vixeq/core`: `ArrangementEngine.setArrangement()` / `setLoop()` and
  `TimelineEngine.setProject()` / `setLoop()` after the shared transport was
  disposed now keep the hot-swapped position instead of offsetting it by the
  pre-swap position.
- `@vixeq/core`: Engine dispatch stops as soon as a listener re-entrantly
  seeks, stops, hot-swaps, toggles local loop, or disposes the Engine or its
  transport. A listener that pauses does not cut the batch short: the steps
  or cues already due at that tick are still dispatched, once.
  - `SequencerEngine`, `ArrangementEngine`, and `TimelineEngine` no longer
    dispatch the rest of a missed-step/missed-cue catch-up after a listener
    seeks (including a third-party `PlaybackTransport` that emits `seek`
    synchronously), so an explicit seek dispatches no passed steps or cues.
  - `TimelineEngine` no longer dispatches cues of a replaced project,
    including the remaining same-beat cues at `play()`, and newly loaded
    events are not emitted retroactively.
  - `TimelineEngine` keeps playing when a `"cue"` listener in the local-end
    tick loads a longer project or enables loop, instead of forcing `ended`
    and jumping to the new project's end.
  - `ArrangementEngine` no longer emits a step after `ended` when a `"step"`
    listener disables loop during catch-up, no longer emits a stale `"tick"`
    step after a `"section"` listener seeks, and no longer emits a
    `"playback"` `ended` event after a `"section"` listener at local end loads
    a longer arrangement.
- `@vixeq/core`: `TimelineEngine` no longer drops cues passed between the last
  tick and a `pause()`. Before local end they are dispatched on the first tick
  after resume; when the pause lands at or past local end they are dispatched
  right after `pause`, before `ended`, each once, including when a `"cue"`
  listener pauses and a third-party `PlaybackTransport` reports a pause
  position past local end.
- `@vixeq/core`: `TimelineEngine` and `ArrangementEngine` now emit a
  `"playback"` `ended` event (cause `local-end`) after `pause` when a pause
  lands at or past local end, instead of entering `ended` silently. In
  `TimelineEngine`, a listener that takes over during that pause (seeks,
  replays, stops, enables loop, hot-swaps to a longer project, or disposes)
  suppresses it; if a later command returns the Engine to `ended`, only that
  command's own event is emitted (for example, a longer then shorter hot-swap
  emits one `ended`, and enabling then disabling loop emits none).
- `@vixeq/core`: `TimelineEngine` with `missedCuePolicy: "skip"` now
  dispatches a single cue when a delayed tick crosses local loop wraps (the
  last one due across every crossed iteration), as documented, instead of one
  cue per crossed iteration.
- `@vixeq/core`: `ArrangementEngine` no longer drops steps when a delayed tick
  (for example, a background tab throttling timers) crosses a local loop wrap,
  a section gap, or local end, under `missedStepPolicy: "emit"`:
  - a wrap that lands on the last emitted step emitted nothing (also under
    `"skip"`), and a wrap that lands elsewhere emitted only the landing step;
  - the remaining steps of a section were lost when the tick landed in a gap,
    a trailing gap, or past local end, including when a `pause()` lands past
    local end;
  - section and step events are now emitted in timeline order (the remaining
    steps of a section before the next `"section"` event), and section events
    crossed by a delayed tick carry the boundary's `positionMs` / `beat` and
    a non-zero `lateByMs`.
  - a tick landing exactly on a step's start could skip that step at some
    tempos (a millisecond-to-beat rounding error).
- `@vixeq/core`: `ArrangementEngine` steps of an earlier loop iteration
  dispatched by a delayed tick have a **negative** `scheduledPositionMs`,
  measured from the start of the iteration the tick landed in (and section
  events a negative `positionMs`), so `lateByMs` and Envelopes triggered at
  `scheduledPositionMs` see the real lateness.
- `@vixeq/core`: `ArrangementEngine` now emits the terminal `"section"`
  (`null`) before `ended` when a pause lands at or past local end, and handles
  a listener that takes over during that pause like `TimelineEngine` (a pause
  listener that seeks and then loads a shorter arrangement no longer emits
  `ended` twice). A pause listener that enables loop there no longer drops
  the remaining steps: the Engine stays `ended` and still finishes local end.

## 0.9.0 - 2026-07-13

Release-readiness stable line for the pre-1.0 API freeze. This release adds
the API, package, compatibility, browser, Pages, support-policy, and migration
documentation gates needed before `1.0.0-rc.1`.

### Published

- Promoted `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` to
  `0.9.0` under the `latest` dist-tag.
  - [`@vixeq/core@0.9.0`](https://www.npmjs.com/package/@vixeq/core/v/0.9.0)
  - [`@vixeq/react@0.9.0`](https://www.npmjs.com/package/@vixeq/react/v/0.9.0)
  - [`@vixeq/player-react@0.9.0`](https://www.npmjs.com/package/@vixeq/player-react/v/0.9.0)
- Keeps the `beta` dist-tag on `0.8.0-beta.1`.
- Verified release gates before publish: typecheck, build, unit tests,
  API checks, behavior matrix, packed-package smoke, React 18 and
  TypeScript 5.5 smoke fixtures, Pages artifact test, browser E2E, and green
  CI/Pages workflows on `main`.
- Verified against a clean consumer installing directly from the npm registry
  (not local tarballs): ESM/CJS imports, Timeline/Arrangement migration APIs,
  public types, React SSR, package exports, and
  `@vixeq/player-react/styles.css` Vite resolution all pass.

### Added

- `@vixeq/core`: `default` preset added to `presets`.
- API Extractor reports and API-difference checks for all public packages.
- Behavior-matrix checking, packed-package smoke coverage, React 18 and
  TypeScript 5.5 compatibility fixtures, and Chromium/Firefox/WebKit browser
  E2E coverage.
- Multi-example Pages artifact and deploy workflow for the official examples
  and docs index.
- Final pre-1.0 release-readiness docs:
  [`SUPPORT.md`](./SUPPORT.md),
  [`docs/migrations/README.md`](./docs/migrations/README.md),
  [`docs/release/0.9-release-checklist.md`](./docs/release/0.9-release-checklist.md), and
  [`docs/release/1.0-release-checklist.md`](./docs/release/1.0-release-checklist.md).

### Breaking

- `@vixeq/react`: `useSequencerEngine`/`useSequencePlayer`, `useArrangement`,
  and `useTimeline` replace the `useState`-backed `latestEvent` field with
  `latestEventRef` (a `MutableRefObject`), so components that don't read it no
  longer re-render on every step/cue. `@vixeq/player-react`'s
  `SequencePlayerTransportState` mirrors the same rename.
  `SequencePlayer`'s own playhead highlight behavior is unaffected — it
  resets its internal step-highlight state on `stop()` to match. See the
  [render-frugal migration guide](./docs/migrations/0.9-react-render-frugal.md).

### Notes

- New brand assets (`brand/header.png` README hero banner, `brand/player.gif`
  demo capture) and a redrawn `brand/vixeq-logo.svg` (rounded-corner grid
  cells instead of plain rects).
- `pnpm test:coverage` is configured and runnable, but Core branch coverage is
  still below the configured R1 thresholds. This is a documented non-blocking
  gap for `0.9.0` and must be resolved or explicitly re-decided before
  `1.0.0-rc.1`.

## 0.8.0 - 2026-07-11

Stable release of Timing/Timeline/Arrangement v2, promoting the 0.8 beta
line.

### Published

- Promoted `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` to
  `0.8.0` under the `latest` dist-tag.
  - [`@vixeq/core@0.8.0`](https://www.npmjs.com/package/@vixeq/core/v/0.8.0)
  - [`@vixeq/react@0.8.0`](https://www.npmjs.com/package/@vixeq/react/v/0.8.0)
  - [`@vixeq/player-react@0.8.0`](https://www.npmjs.com/package/@vixeq/player-react/v/0.8.0)
- Keeps the `beta` dist-tag on `0.8.0-beta.1`.
- Verified against a clean consumer installing directly from the npm
  registry (not local tarballs): ESM/CJS imports, the v1-to-v2 migration
  API (`migrateTimelineProject()`/`migrateArrangementProject()`), public
  types, React SSR, and `@vixeq/player-react/styles.css` resolution all
  pass.

### Added

- `TimingMap`, `TimelineProject` v2, indexed `TimelineEngine`, `useTimeline()`,
  `ArrangementProject` v2 with tempo-map playback, and explicit
  `migrateTimelineProject()` / `migrateArrangementProject()` APIs.
- `website-pulse` Timeline integration and reusable migration fixtures.

### Breaking

- Same breaking changes as `0.8.0-beta.1`: no deprecated aliases are provided.
  See the [0.8 migration guide](./docs/migrations/0.8-timeline-arrangement-v2.md)
  before upgrading.

## 0.8.0-beta.1 - 2026-07-10

Timing/Timeline/Arrangement v2: a shared, tempo-mapped `TimingMap` for
Timeline and Arrangement, an indexed `TimelineEngine` with cue scheduling,
`ArrangementProject` v2 playback against a tempo map, and `useTimeline()`.
There are no deprecated aliases in 0.8 — see the
[migration guide](./docs/migrations/0.8-timeline-arrangement-v2.md) before
upgrading.

### Published

- Published to npm under the `beta` dist-tag; the `latest` tag is untouched
  (still `0.5.0`). Install explicitly with `@beta`, e.g.
  `npm install @vixeq/core@beta`.
  - [`@vixeq/core@0.8.0-beta.1`](https://www.npmjs.com/package/@vixeq/core/v/0.8.0-beta.1)
  - [`@vixeq/react@0.8.0-beta.1`](https://www.npmjs.com/package/@vixeq/react/v/0.8.0-beta.1)
  - [`@vixeq/player-react@0.8.0-beta.1`](https://www.npmjs.com/package/@vixeq/player-react/v/0.8.0-beta.1)
- Verified against the packed tarballs (`pnpm smoke:pack`), including the
  v1-to-v2 migration fixture
  ([`fixtures/migration/v1-to-v2.json`](./fixtures/migration/v1-to-v2.json)),
  and against a clean consumer installing directly from the npm registry:
  ESM/CJS imports, public types, React SSR, and
  `@vixeq/player-react/styles.css` resolution all pass.
- Known caveat: this is a prerelease with no deprecated aliases for the 0.7
  API — see the migration guide above before adopting the beta.

### Added

- `TimingMap`, shared by Timeline and Arrangement: a tempo-map (`tempos`) plus
  `startPositionMs` pre-roll, with `createTimingMap()`, `normalizeTimingMap()`,
  `validateTimingMap()`, and pure `beatToMs()`/`msToBeat()` conversions.
- `TimelineProject` v2: explicit, required `durationBeats`; sparse point
  events addressed by an indexed `TimelineEngine` (`eventIndex`) for O(log n)
  range queries via `getEventsAtBeat()`/`getEventsInBeatRange()`/
  `getNextEvents()`. `TimelineEngine` schedules and emits due cues against a
  `PlaybackTransport`, with a configurable `missedCuePolicy` (`"emit"` |
  `"skip"`) for catch-up behavior after a delayed callback.
- `ArrangementProject` v2: `bpm` is replaced by a `timing: TimingMap`, and
  `durationBeats` is now an explicit required field instead of being implicit.
  `ArrangementEngine` plays sections against the tempo map, so variable-tempo
  arrangements (tempo changes mid-arrangement) are supported end-to-end.
- `migrateTimelineProject()` and `migrateArrangementProject()` in
  `@vixeq/core`, converting v1 project data to the v2 schema. Both follow a
  strict "reject invalid, don't repair" policy: they return `{ ok: false,
  errors }` for malformed v1 input rather than silently clamping or
  normalizing it. `migrateArrangementProject()` requires an explicit
  `durationBeats` option (there is no v1 source for it) and rejects an
  invalid v1 `bpm`.
- `useTimeline()` in `@vixeq/react`: mirrors the `useArrangement()`/
  `useSequencerEngine()` contract (`playbackState`, `pendingOperation`/
  `isBusy`, `positionRef`/`onPosition`, `projectError`/`transportError`,
  `play`/`pause`/`stop`/`toggle`/`seekPositionMs`/`seekBeat`/
  `setPlaybackRate`/`setLoop`) around `TimelineEngine`, with atomic
  project hot-swap and a serialized command queue.
- `website-pulse` example now demonstrates `TimelineEngine`-driven caption/
  marker cues alongside the existing Sequencer-driven pulse effects, as a
  full-show loop.
- Reusable beta migration fixture
  ([`fixtures/migration/v1-to-v2.json`](./fixtures/migration/v1-to-v2.json))
  covering Timeline and Arrangement migration success, warnings, and failure
  cases; used by both the Core unit tests and `pnpm smoke:pack`.

### Changed

- `TimelineTrack.data`/`TimelineEvent.data` narrows from
  `Record<string, unknown>` to a JSON-compatible `JsonObject` (finite numeric
  leaves only).
- `TimelineQueryOptions` gains `includeGlobalEvents` (default `true`),
  decoupled from `trackIds` filtering. An invalid beat range now throws
  `RangeError` instead of being silently reordered.

### Breaking

- `TimingMap.offsetMs` is renamed `TimingMap.startPositionMs` (pure rename,
  same pre-roll semantics).
- `TimelineEvent.durationBeats` and `TimelineEvent.value` are removed;
  Timeline supports point events only. Fold any previously-meaningful value
  into `TimelineEvent.data`.
- `TimelineTrack.type` is removed with no replacement field; use
  `TimelineEvent.type` (now required) or a `data` key instead.
- `TimelineEvent.trackId: "global"` is renamed `TimelineEvent.trackId: null`.
- `sequenceProjectToTimeline()` is removed with no direct replacement;
  construct a `TimelineProject` explicitly (see the migration guide).
- `TimelineProject.version` and `ArrangementProject.version` are bumped to
  `2`; `TimelineProjectV1`/`ArrangementProjectV1` are the v1 shapes accepted
  by the migration functions.

### Fixed

- `SequencerEngine` no longer permanently stops emitting `"step"` events (and
  therefore stops triggering envelope-driven channel animation, e.g.
  `useAnimatedChannels`) after the first time a transport it is attached to
  loops. Discovered via `website-pulse`'s full-show loop feature (0.8/T6):
  any Sequencer + looping-transport combination previously froze after one
  loop wrap, because the step-emission monotonicity guard was never
  re-anchored on the transport's `"loop"` event.
- `StepEventCause` gains a `"loop"` member (`"play" | "tick" | "seek" |
  "project-change" | "loop"`), emitted by `SequencerEngine` for the
  re-anchoring step described above. `ArrangementEngine` shares the same
  `StepEventCause` type but does not produce `"loop"`: its step re-emission
  guard compares section+step identity rather than an ever-increasing
  absolute counter, so a loop-caused position wrap naturally re-fires
  without needing an explicit `"loop"` branch.

### Migration Notes

- Full before/after examples for every change above are in the
  [0.8 migration guide](./docs/migrations/0.8-timeline-arrangement-v2.md),
  including the
  [Timing/Timeline/Arrangement v2 contract](./docs/behavior/timeline-arrangement-v2.md).
- `normalize*()` functions (`normalizeTimingMap()`,
  `normalizeTimelineProject()`, `normalizeArrangement()`) repair data within
  one schema version and never change `version`; they are not a substitute
  for `migrateTimelineProject()`/`migrateArrangementProject()` across
  versions.

## 0.7.0-beta.1 - 2026-07-09

Playback v2: transport-owned sampling and standardized play/pause/stop/seek
semantics across Core, React, and Player React. There are no deprecated
aliases in 0.7 — see the
[migration guide](./docs/migrations/0.7-playback-v2.md) before upgrading.

### Published

- Published to npm under the `beta` dist-tag; the `latest` tag is untouched
  (still `0.5.0`). Install explicitly with `@beta`, e.g.
  `npm install @vixeq/core@beta`.
  - [`@vixeq/core@0.7.0-beta.1`](https://www.npmjs.com/package/@vixeq/core/v/0.7.0-beta.1)
  - [`@vixeq/react@0.7.0-beta.1`](https://www.npmjs.com/package/@vixeq/react/v/0.7.0-beta.1)
  - [`@vixeq/player-react@0.7.0-beta.1`](https://www.npmjs.com/package/@vixeq/player-react/v/0.7.0-beta.1)
- Verified against the packed tarballs (`pnpm smoke:pack`) and against a
  clean consumer installing directly from the npm registry: ESM/CJS imports,
  public types, React SSR, and `@vixeq/player-react/styles.css` resolution
  all pass.
- Known caveat: this is a prerelease with no deprecated aliases for the 0.6
  API — see the migration guide above before adopting the beta.

### Added

- Shared `PlaybackTransport` contract in `@vixeq/core`, with `PlaybackClock`,
  `PlaybackSnapshot`, and `PlaybackError` types. `SequencerEngine` and
  `ArrangementEngine` both consume a `PlaybackTransport` via the `transport`
  option.
- `SequencerPlaybackEvent` (`EnginePlaybackEvent` with a
  `SequencerPlaybackSnapshot`), the Sequencer-specific event type for
  `SequencerEventMap["playback"]`. `EnginePlaybackEvent.snapshot` stays the
  generic `EnginePlaybackSnapshot` so other Engines (Arrangement) define their
  own concrete playback event type under the shared name.
- `Envelope.reset()` on the `Envelope` interface, for consistent re-triggering
  across transport seeks and Project changes.
- `motionPreference` option (`"system" | "reduce" | "no-preference"`) on
  `useAnimatedChannels`, replacing the boolean `reducedMotion` flag. In
  reduced mode, ordinary step ticks are ignored but explicit seek/stop/Project
  changes still produce one fresh static sample.
- Packed-tarball beta smoke harness (`pnpm smoke:pack`) verifying ESM/CJS
  imports, public types, React SSR, and `styles.css` resolution from the
  packed `@vixeq/core`, `@vixeq/react`, and `@vixeq/player-react` tarballs
  across all examples.

### Changed

- `SequencerEngine` and `ArrangementEngine` controls are now asynchronous:
  `play()`, `pause()`, `stop()`, `seekStep()`, and `seekPositionMs()` replace
  `start()`, `reset()`, `setBpm()`, and the raw `clock`/`timeDriven`/`originMs`
  options. `stop()` always returns to position 0; use unit seek to pause in
  place.
- `sampleChannels()` reads the Engine's current transport position directly
  (no `performance.now()` argument); `sampleChannelsAt(elapsedMs, easing)`
  samples a Project-relative offset instead.
- Step and Arrangement section events carry `scheduledPositionMs`,
  `transportPositionMs`, `lateByMs`, and `cause` instead of a raw clock
  `timestamp`, removing consumer-maintained timestamp interpolation.
- `@vixeq/react` hooks (`useSequencerEngine`, `useSequencePlayer`,
  `useArrangement`) expose `playbackState`, `pendingOperation`/`isBusy`,
  `positionRef`/`onPosition`, and separate `projectError`/`transportError`
  state, replacing `isPlaying`, `isStarting`, and the single `error` field.
- `SequencePlayerRef` (`@vixeq/player-react`) replaces `reset()` with `play()`,
  `pause()`, `stop()`, `toggle()`, `seekStep()`, `seekPositionMs()`,
  `setPlaybackRate()`, and `setTransportLoop()`. Built-in controls render a
  Play/Pause toggle plus a separate Stop action.
- `SequencerEngine`, `ArrangementEngine`, and Project update methods validate
  and throw `TypeError` on malformed typed input instead of normalizing it;
  normalize untrusted JSON explicitly with `normalizeProject()` before
  construction. Seek and rate inputs are no longer clamped or
  modulo-normalized.

### Breaking

- `AudioClock`/`AudioContextClock`, `createAudioClock()`, and
  `createAudioContextClock()` are removed; use `createMediaElementTransport()`
  or `createAudioBufferTransport()`. `SequencerTransport` is renamed
  `PlaybackTransport`; `SequencerClock` is renamed `PlaybackClock`.
- `TransportEvent` and `ArrangementTransportEvent` are unified into
  `EnginePlaybackEvent`; the Engine `"transport"` event and
  `onTransportChange` callbacks are renamed `"playback"` /
  `onPlaybackChange`.
- `timeDriven` and `originMs` Engine options are removed (playback is always
  time-driven; the Engine owns logical anchoring). The transport
  `stopAtMs` option is removed.
- `useAnimatedChannels({ reducedMotion })` is removed; pass
  `motionPreference: "reduce"` instead. Envelope mode requires a
  `ChannelSource` and no longer accepts `latestEvent` without an Engine.

### Migration Notes

- Full before/after examples for every change above are in the
  [0.7 migration guide](./docs/migrations/0.7-playback-v2.md), including the
  [Playback v2 contract](./docs/behavior/playback-v2.md) and
  [behavior matrix](./docs/behavior/playback-v2-matrix.md).
- An Engine borrows its transport: `engine.dispose()` does not dispose a
  caller-supplied transport. Dispose the transport separately.

## 0.6.0 - 2026-07-05

### Added

- Arrangement projects, pure resolution helpers, and `ArrangementEngine` for multi-pattern playback with gaps, section events, seek, optional looping, deterministic ending, and atomic hot-swap.
- `useArrangement()` with recoverable error state and live arrangement updates.
- `usePrefersReducedMotion()`, an opt-in helper for wiring the OS reduced-motion preference into `useAnimatedChannels({ reducedMotion })`.
- Lifecycle, StrictMode, hot-swap, pointer editing, imperative ref, and validation tests across Core, React, and Player React.
- Non-musical `examples/cycling-workout` demonstration and package API references under `docs/api`.

### Changed

- `useAnimatedChannels()` accepts the shared `ChannelSource` contract and therefore supports both sequencer engines.
- Arrangement loop behavior is an engine option rather than project data, keeping playback policy separate from arrangement content.

### Breaking

- `validateProject` now enforces bpm/stepCount/stepsPerBeat ranges, `steps.length === stepCount`, step values within 0-1, and non-empty/unique track ids. Projects that previously validated may now be rejected — run them through `normalizeProject` to repair.

### Migration Notes

- Use `ArrangementEngineOptions.loop` or `useArrangement({ loop: true })` instead of storing `loop` on `ArrangementProject`.
- `ArrangementEngine.reset()` is now parameterless and always returns to beat 0. Use `seek(beat)` to move to an arbitrary position.

## 0.5.0 - 2026-06-30

### Added

- **Envelope primitives** in `@vixeq/core`:
  - `createEnvelope(options)` — time-based attack/decay envelope with configurable curve (`attack?`, `decay?`, `curve?`, `peak?`).
  - `createDecayEnvelope(config)` — impulse-and-exponential-decay envelope backed by the existing `smoothing.ts` helpers (`exciteSmoothedValue` / `decaySmoothedValue`). Matches the beat-driven "punch-and-drop" pattern used in visual choreography.
  - Both implement the `Envelope` interface (`trigger(timeMs, value?)` / `sample(timeMs)`).
- **`@vixeq/core/dom` subpath** — DOM utility, tree-shakable and separately importable:
  - `bindChannelsToElement(element, values, mapping, options?)` — writes a `Record<string, number>` of channel values as CSS custom properties on an `HTMLElement`. Replaces hand-rolled `element.style.setProperty` loops.
- **`useAnimatedChannels` hook** in `@vixeq/react`:
  - Runs a `requestAnimationFrame` loop and samples channel values every frame.
  - **Envelope mode**: pass `envelopes` (a map of `trackId → Envelope`); the hook subscribes to step events and calls `envelope.trigger()` / `envelope.sample()` each frame.
  - **Interpolation mode** (default, no envelopes): calls `engine.sampleChannels(now, easing)` each frame for smooth lerp-based animation.
  - Accepts `latestEvent` in options as an alternative envelope trigger source when the engine is not directly accessible (e.g. when using `SequencePlayer`'s `onStep` callback).
  - `reducedMotion` option pauses the rAF loop. SSR-safe (no `window.matchMedia` access).
  - Values are stored in a mutable ref and pushed via `onFrame` callback — no React re-renders per frame.
- **`engine` field** on `useSequencerEngine` / `useSequencePlayer` return value — exposes the underlying `SequencerEngine | null` for consumers who need direct engine access (e.g. for `useAnimatedChannels`).
- **`onEngineChange` prop** on `SequencePlayer` (`@vixeq/player-react`) — callback called with the `SequencerEngine` when it becomes available and with `null` when disposed. Allows consumers of `SequencePlayer` to pass the engine to `useAnimatedChannels` for zero-re-render animation.

### Changed

- `examples/website-pulse` refactored to use the new public API: `useSmoothedChannels.ts` (hand-rolled rAF + CSS variable writes) replaced by `useAnimatedChannels` + `bindChannelsToElement`. Visual output is identical.

### Notes

- `@vixeq/core/dom` introduces the first `HTMLElement` usage in the core package. `@vixeq/core` itself remains DOM-free; the DOM utilities are behind the `./dom` subpath and are never imported by the main entry point.
- Envelope mode and interpolation mode produce different animation curves. Use `createDecayEnvelope` for percussion-style "impulse and decay"; use `sampleChannels`-based interpolation for smooth continuous morphing between step values.

## 0.4.0 - 2026-06-22

### Added

- Added the public `SequencerTransport` type for clock-backed playback sources.
- Added browser audio transport helpers in `@vixeq/core`:
  - `createMediaElementTransport()` for `HTMLMediaElement` playback.
  - `createAudioBufferTransport()` for Web Audio `AudioBuffer` playback and seamless loops.
- Added transport-aware controls to `@vixeq/react`:
  - `useSequencerEngine({ transport })`.
  - `isStarting` and `transportError` state.
  - async `play()`, `stop()`, `toggle()`, and `reset()` controls.
- Added `transport` and `showTransportControls` props to `SequencePlayer`.
- Added audio clock and time-driven sequencer coverage, including AudioContext and transport tests.

### Changed

- `SequencePlayerRef` control methods now return `Promise<void>`.
- `useSequencerEngine()` and `useSequencePlayer()` control methods now return `Promise<void>`.
- `examples/website-pulse` now uses an audio-buffer transport for loop-synced choreography and supports loading a custom audio file.

### Migration Notes

- React event handlers can ignore the returned promise with `void player.toggle()` or await it when handling transport failures.
- Cleanup callbacks should not return these promises directly:
  ```ts
  return () => {
    void player.stop();
  };
  ```

## 0.3.0 - 2026-06-20

### Changed

- **Breaking**: Package names renamed from `@viseq/*` to `@vixeq/*`. Update all imports:
  - `@viseq/core` → `@vixeq/core`
  - `@viseq/react` → `@vixeq/react`
  - `@viseq/player-react` → `@vixeq/player-react`
- CSS class prefix renamed: `.viseq-player__*` → `.vixeq-player__*`.

### Added

- `stepsPerBeat` field on `SequenceProject` (default `4`). Enables arbitrary step rates — eighth notes, 32nd notes, triplets, etc. Existing projects without this field normalize to `4` and behave identically.
- `StepEvent.durationMs`: step length in milliseconds, derived from `60000 / bpm / stepsPerBeat`. Callers no longer need to compute this manually.
- `StepEventTrack.nextValue`: the value at the next step index (wrapping). Together with `durationMs` and `event.timestamp`, this enables deliberate `value → nextValue` interpolation within a step.
- New `easing` module exported from `@vixeq/core`: `linear`, `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `lerp`. All functions clamp `t` to `[0, 1]`.
- `examples/website-svg`: SVG brandmark driven by a sequencer. Demonstrates continuous interpolation (`value → nextValue` + easing) on the arm channel alongside impulse-decay envelopes on the rings.
- `examples/website-pulse`: live-event landing page where CSS properties are driven by a single `SequenceProject` editable in real time.
- Brand assets in `brand/`: primary logo SVG, light-mode variant, standalone grid mark, and favicon.

### Notes

- `examples/website-svg` and `examples/website-pulse` are not yet hosted on GitHub Pages. The playground remains the only hosted example.

## 0.2.0 - 2026-06-19

### Added

- Added core track transform helpers: `clearTrack`, `rotateTrackSteps`, and `randomizeTrack`.
- Added `examples/vanilla-core` for framework-free `@vixeq/core` usage.
- Added `examples/react-player` for controlled `SequencePlayer` usage with external controls.
- Expanded package README usage guidance for adoption-focused examples.

## 0.1.0 - 2026-06-19

Initial release.

### Added

- `@vixeq/core` with the UI-agnostic sequencer engine, immutable project helpers, validation, presets, smoothing helpers, and timeline utilities.
- `@vixeq/react` with React hooks for driving the core engine from React apps.
- `@vixeq/player-react` with an embeddable editable sequence player and bundled styles.
- Playground app with visualizer, presets, JSON import/export, and local project persistence.

### Notes

- Vixeq is in early development.
- This release does not include an audio engine, MIDI support, DAW-style timeline editing UI, URL sharing, or production stability guarantees.
