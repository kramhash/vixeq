<img src="brand/header.png" alt="Vixeq — One pulse, Any motion" />

Vixeq is a UI-agnostic step sequencer engine for `0.0` to `1.0` control values.

It is designed to run independently from any UI framework and can be used as the timing core for browser tools, control-signal editors, automation grids, audio experiments, or visual sequencers.

## Install

```sh
npm install @vixeq/core
```

For React integration or the bundled player UI:

```sh
npm install @vixeq/core @vixeq/react
npm install @vixeq/core @vixeq/react @vixeq/player-react
```

## Usage

```ts
import { SequencerEngine, createProject, setStepValue } from "@vixeq/core";

let project = createProject({ bpm: 120, stepCount: 16, trackCount: 4 });
project = setStepValue(project, project.tracks[0].id, 0, 1);

const engine = new SequencerEngine(project);

const off = engine.on("step", (event) => {
  console.log(event.stepIndex, event.tracks);
});

await engine.play();
```

## Packages

- Use `@vixeq/core` when you need a UI-agnostic engine, project helpers, validation, presets, smoothing helpers, or timeline utilities.
- Use `@vixeq/react` when you want React hooks around the core engine without any UI.
- Use `@vixeq/player-react` when you want an editable React sequence player with bundled CSS.

## Examples

This repository includes small examples that are easier to copy than the full playground:

```sh
pnpm --filter vixeq-example-vanilla-core dev
pnpm --filter vixeq-example-react-player dev
pnpm --filter vixeq-example-arrangement-demo dev
pnpm --filter vixeq-example-cycling-workout dev
```

- `examples/vanilla-core`: framework-free usage of `@vixeq/core`.
- `examples/react-player`: controlled `SequencePlayer` usage with external transport controls.
- `examples/arrangement-demo`: multi-pattern, audio-clock-synchronized arrangement playback.
- `examples/cycling-workout`: editable interval cycling targets played as a non-musical arrangement.

The hosted playground demonstrates the full package stack: https://kramhash.github.io/vixeq/

## Made with vixeq

Seamless loops whose picture follows its own song, drawn with
[frapx](https://kramhash.github.io/frapx/). Each song is a vixeq arrangement,
and the picture reads its steps as a pure function of time, so any frame renders
the same however it is reached.

- [LIMINAL VEIN](https://youtube.com/shorts/hRQf1SeQ8hw): every kick and ring
  pulse is a step in the arrangement.
- [SPINE](https://youtube.com/shorts/TaAYNMDJ7qQ): how the layers turn in each
  bar comes from the arrangement.
- [INFOLD](https://youtube.com/shorts/D9b3fUCtsfY): a 9-bar song (calm, drop,
  break) refolds the land on each kick and tears the picture in the break.

## Documentation

Guides and the generated API reference for all three packages are published at
https://kramhash.github.io/vixeq/docs/.

Release and upgrade references:

- [Support policy](./SUPPORT.md) for Node, React, TypeScript, browser,
  package, and semver support targets.
- [Migration guide index](./docs/migrations/README.md) for breaking changes
  before 1.0 (upgrading from 0.9: `CHANGELOG.md` "1.0.0").
- [0.9 release checklist](./docs/release/0.9-release-checklist.md) for the
  release-readiness stable publish.
- [1.0 release checklist](./docs/release/1.0-release-checklist.md) for RC and
  stable release gates.

<img src="brand/player.gif" alt="Vixeq playground: dark theme, step editing, and PNG export" width="480" />

## Package Status

The packages are stable (`1.x`) and follow the semver policy in
[SUPPORT.md](./SUPPORT.md). The package surface is split by responsibility:

- `@vixeq/core`: UI-agnostic sequencer engine, immutable project helpers, validation, timeline utilities, and presets.
- `@vixeq/react`: React hooks for driving the core engine without any GUI.
- `@vixeq/player-react`: An embeddable React sequence player GUI with built-in styles, without a visualizer or audio engine.

The playground app lives in `apps/playground` and demonstrates the package stack with a visualizer, presets, JSON import/export, and local project persistence.

## Current Scope

The 1.x packages cover:

- deterministic step playback for `0.0` to `1.0` control values
- immutable project helpers and validation
- track transform helpers
- React hooks for using the engine from an app
- an embeddable React sequence player
- a tempo-mapped `TimelineEngine` for sparse cue scheduling (`useTimeline()`)
- multi-pattern arrangements with gaps, seek, looping, tempo changes, and
  section events
- opt-in reduced-motion detection for React animation (`usePrefersReducedMotion`)
- copyable examples
- a hosted playground demo

It does not include an audio engine, MIDI support, DAW-style timeline editing UI,
or URL sharing. The active support matrix and semver policy are documented in
[SUPPORT.md](./SUPPORT.md).

See [ROADMAP.md](./ROADMAP.md) for planned directions.

The core API is intentionally small:

- `SequencerEngine`
- `createProject`
- immutable project update helpers
- track transform helpers
- `validateProject`
- `normalizeProject`
- built-in presets
