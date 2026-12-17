# Phaser and iPad Safari

Use the Phaser section for Phaser experiments and the Safari section for iPad browser targets, regardless of engine.

## Phaser sandbox

- For a new sandbox, start with `game-prototype/index.html`, one runnable scene, and embedded CSS and browser JavaScript. Load a pinned Phaser browser build with a `<script>` tag before the game script. Open the page directly or serve it from a plain static server if it loads separate assets. Reuse the project's Phaser version and toolchain when working in an existing sandbox. [Phaser installation guide](https://www.phaser.io/oss/docs/phaser/getting-started/installation)
- Use a local Phaser script for offline play. A CDN is suitable when the project allows it and the playtest has internet access. When the deliverable must be one self-contained HTML file, embed the Phaser browser build with its license notice and keep assets inline or generated in code.
- Start with simple shapes or sprites and the lightest physics that supports the mechanic. Keep any separate assets local when offline play is required. Verify offline play with internet access disconnected and the local server still reachable if the prototype uses one. Add a launcher when there are multiple experiments to select.
- Fit the canvas to its container and verify that pointer coordinates stay aligned after resizing. Use the Phaser Scale Manager and keep essential controls within the usable viewport. [Phaser Scale Manager](https://docs.phaser.io/phaser/concepts/scale-manager)
- Reset timers, held input, scores, and active objects on restart. Release listeners and timers on scene exit, and destroy the Phaser instance when unmounting its host. Exercise repeated restarts and exits to catch duplicate input, lingering audio, and pending timers.

## iPad Safari

- Confirm the supported iPadOS version and iPad model when they affect a decision. Check target browser support before relying on version-sensitive APIs. Treat speech recognition, haptics, fullscreen, and orientation locking as optional enhancements only when verified.
- Make every essential action available through touch. Use large, spaced controls and engine pointer input, such as Phaser pointer input, or DOM Pointer Events. Test simultaneous touches if the mechanic uses them. Clear held input on release outside the control, pointer cancellation, and loss of focus. Restrict gesture suppression to the gameplay surface or controls that need it. [MDN touch-action](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/touch-action)
- Start or unlock audio from a deliberate action such as Play. Provide mute and keep instructions and feedback usable with sound off. Pause gameplay and audio on backgrounding, clear held input, and let the player resume predictably. [MDN autoplay guide](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Autoplay)
- On a physical iPad in Safari, check portrait and landscape fit, pointer alignment after rotation, first-tap audio and mute, app switching and resume, and responsiveness over several rounds. If play needs one orientation, pause and show an accessible rotate prompt in the other. Record the device, iPadOS version, and checked scenarios. Mark physical-device checks unverified if only desktop or emulated checks were possible.
- If Home Screen installation or away-from-server play is in scope, test those modes explicitly. For service-worker caching on a LAN, use HTTPS trusted by the iPad. Test cached gameplay after disconnecting from the server and document what to expect when the required assets have never been cached. [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
