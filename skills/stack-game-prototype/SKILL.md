---
name: stack-game-prototype
description: Build, refine, or review playable game prototypes across engines and platforms. Use for gameplay loops, controls, physics, or learning mechanics that need a hands-on playtest. Defaults to a plain HTML page with Phaser for new 2D browser games. Requires stack-prototype for requirements and design handoff.
compatibility: Requires the stack-prototype skill and the selected engine's tools for building and running a prototype.
---

# Game Prototype

## Load the base skill

Load `stack-prototype` first from the agent's installed skills or the sibling `../stack-prototype/SKILL.md` in a repository checkout. If neither is available, ask the user to install both skills using the command in the Stack Shifter Skills README before proceeding.

Use `stack-prototype` for requirements discovery, portable HTML flows, the shared design system, and companion product specs. Read existing flow specs, HTML prototypes, and design-system records relevant to the game. For a gameplay-only request, use the base skill's requirements and handoff conventions and scaffold only the playable sandbox. When the user also requests surrounding screens such as activity selection or parent views, use the base skill's HTML workflow for those screens.

If `stack-spec-workflow` is active, follow the approved delivery phase and record the gameplay artifacts and validation there.

## Define the experiment

1. Identify one question the player can answer by playing, the intended audience and devices, and an observable success criterion. For example, can a preschooler drive over a ramp and restart without help?
2. Describe one short loop from start through player action, feedback, and replay. Specify the starting state, the success or failure condition, and how to reset. For open play, define a repeatable milestone instead of adding a win screen.
3. For a learning game, establish the basic mechanic first. When the experiment calls for learning, add a single objective through the same action. For example, collect three tires by driving over them, show the count as each is collected, and let the player retry. Observe control comprehension and learning comprehension independently. Use short prompts, forgiving retries, and visual feedback that works with the sound off.

## Choose the engine and target

- Follow the requested engine and platform. Otherwise, reuse the project's engine, sandbox, and versions where they support the target devices and input methods.
- For a new 2D browser game with no engine specified or established, default to Phaser in a plain `index.html` with embedded CSS and browser JavaScript. Load Phaser as a browser script and run the page without a build step. Use TypeScript or Vite when requested or when the existing project uses that setup. For other new games, choose the simplest toolchain that supports the target and the mechanic being tested. Record the choice and any platform assumptions that affect the playtest.
- Read the relevant sections of [Phaser and iPad Safari](references/phaser-ipad-safari.md) when using Phaser or targeting Safari on iPadOS.

## Build a playable slice

- Follow the requested or established sandbox location, defaulting to `game-prototype/` at the project root. Start with one runnable experiment and the simplest setup that lets a reviewer launch it. Reuse that sandbox for later experiments when it fits the project.
- Use original or licensed assets, simple visuals, and local fixtures where they support the experiment. Keep state in memory unless persistence is part of the experiment. Make essential actions usable with the target input and make feedback understandable on the target display.
- Wire the entire loop, including play, feedback, and restart from a known state. Reset transient state and release resources on exit. Handle interruptions that matter on the target platform, such as losing focus or disconnecting a controller, so input does not get stuck and the player can return to play.

## Validate and hand off

1. Launch the HTML page in a browser, using a plain static server when needed for assets. For other setups, follow the selected engine's workflow and build or export it when part of the deliverable. Exercise the complete loop and check the success criterion, runtime errors, missing assets, and repeated restarts and exits.
2. Playtest with the intended input and target device or platform. Check control responsiveness, feedback, recovery after interruptions, and performance over multiple rounds. Record the device, platform version, input method, and scenarios tested. Mark checks that require unavailable hardware as unverified.
3. Provide the entry point, launch instructions, build commands if applicable, controls, experiment goal, observed results, and open gameplay questions. Link the playable sandbox and its run instructions from the relevant flow spec when one exists. Record product behavior there using the base skill's conventions. Keep runnable instructions and playtest findings with the sandbox or the active delivery plan.
