---
name: apple-design
description: Use when designing or reviewing web interfaces with direct manipulation, gestures, spring motion, interruptible transitions, responsive feedback, materials, typography or Apple-inspired interaction design.
license: MIT (see NOTICE.md and licenses/apple-design-MIT.txt for required upstream notices)
---

# Apple-inspired web interface design

Independent third-party guidance adapted from Emil Kowalski's Apple Design skill; not affiliated with or endorsed by Apple. Apply these methods to the actual design goal, platform and accessibility requirements. Prefer the project's native facilities and approved animation stack; no library installation is implied.

## Interaction and motion

- Respond promptly to input with visible, continuous feedback. For buttons, show pressed state on pointer-down, commit on the normal activation event and support cancellation; preserve keyboard and assistive-technology activation. Avoid unnecessary delays without defeating intentional debouncing or gesture disambiguation.
- Direct manipulation: track the pointer and preserve the original grab offset. Where appropriate use Pointer Events and pointer capture; handle cancellation and lost capture. Distinguish taps, drags and scrolling with suitable movement thresholds and direction recognition. Where gestures compete, recognize plausible candidates in parallel and cancel the alternatives once intent is clear; reserve double-tap detection for interactions that justify delaying single-tap recognition. Keep tracking responsive rather than relying solely on end-of-gesture events.
- Interruptibility: let users redirect an interaction without waiting for a transition to finish. Retarget from the current displayed state, not the previous destination; preserve velocity continuity when meaningful. Avoid locking out input unless required for correctness or safety. Choose an animation approach that can satisfy these properties; CSS transitions are not categorically forbidden.
- Springs suit momentum-driven interaction. Distinguish dimensionless damping ratio (1 = critical damping) from physical damping coefficients; lower ratios may overshoot. Response time is not necessarily total duration. Start with little or no overshoot; introduce bounce deliberately when momentum warrants it. When axes have independent motion, preserve their respective velocities rather than reducing motion to one scalar distance.
- If the project already uses Motion, its duration/bounce configuration and physical mass/stiffness/damping configuration have different semantics. A zero-bounce duration-based spring is a useful starting point, not an exact mapping to Apple's damping ratio. For velocity-aware handoff, check the installed API: physics-based springs and, in supported versions, `visualDuration` with `bounce` can incorporate existing velocity; springs configured with `duration` and `bounce` do not. Use consistent velocity units. Only normalize velocity by remaining displacement if the API requires it and the displacement is nonzero.
- For a fling, project the resting point from the current position and release velocity, then select an allowed snap point; do not decide solely from velocity sign or release position. For a discrete exponential decay model with velocity v in units/second and per-millisecond retention d (0 < d < 1), a projection approximation is (v / 1000) * d / (1 - d). Choose and validate parameters against actual interaction behavior. For elastic boundaries, compress overshoot progressively (for example signed x * L * c / (L + c * abs(x)), with positive dimension L and coefficient c), then settle within valid bounds. Provide non-drag alternatives.
- Illustrative starting points from the upstream design guidance, not verified universal Apple defaults: damping ratio 1 (about 0.8 for momentum), response 0.3–0.4 s, exponential retention d=0.998 (0.99 for faster decay), rubber-band c=0.55 and a movement threshold of about 10 CSS px. Tune to the input device, interaction and existing validated behavior; do not override platform conventions or tested settings mechanically.
- Preserve spatial continuity: connect transitions to their source, mirror reversible navigation paths where appropriate, and use intermediate states to communicate the likely destination. Preserve focus and functional state during reversals.
- Measure responsiveness and frame pacing on representative devices. Use the existing animation mechanism, often transform/opacity or display-synchronized updates, when appropriate. Measure before adding will-change, compositor layers or expensive blur effects. Do not sacrifice interaction correctness for a target frame rate.

## Visual hierarchy and feedback

Use materials, depth, typography and spacing to communicate structure, not to imitate a style mechanically. Translucent surfaces can separate floating controls from content when they improve comprehension; opaque surfaces are often simpler. Check contrast across changing backgrounds, light/dark themes and supported browsers. Provide a theme-aware opaque fallback before optional backdrop-filter effects. Use scrims and focus management for modal tasks; preserve interaction with underlying content for nonmodal surfaces. Avoid unnecessarily stacked glass layers. Choose borders, shadows, scroll-edge masks and motion according to the actual hierarchy and cost.

Use the system or existing approved type system first. Match tracking and line spacing to optical size, script, font and reading context; support optical sizing when available. As a starting point, tighten tracking and relative line spacing for large display text and allow slightly looser spacing for small reading text, while preserving legibility and user spacing overrides. Combine weight, size, spacing and alignment to communicate hierarchy. Avoid hard-coded typography values that break text resizing or localization.

Provide meaningful status, success, warning and error feedback. Align optional sound/haptic feedback with the event it represents; reserve it for useful moments, respect user preferences and platform limits, and provide non-audio/non-haptic alternatives. Validate inputs at a useful time, not indiscriminately on every keystroke. Avoid repeatedly announcing premature errors.

## Accessibility and preferences

- Honor reduced motion in both CSS and JS-driven animation, including changes to the preference. Read the platform preference (for example matchMedia or the approved library's reduced-motion API) in the actual animation path. Replace nonessential travel, parallax and overshoot with an instant state change or a brief, non-disorienting transition. Retain the positioning transforms, state and hit targets needed for the interface to work; never globally override transform to none. Avoid nonessential full-viewport or background motion, slow repetitive oscillation and abrupt brightness or theme jumps. Any opacity-based alternative must preserve legibility and function; fading a moving object is not by itself a reduced-motion solution.
- Respect reduced transparency and increased contrast where supported. Use an opaque theme-aware surface with sufficient contrast when transparency is reduced or unavailable. Do not assume a white background works in dark mode.
- Preserve keyboard navigation, focus, accessible labels, cancellation and alternatives to pointer gestures. Avoid intrusive motion, flashes and unnecessary repeated animations. Verify contrast and text scaling. Consult accessibility if available; the accessibility outcomes still apply without it.

## Design judgment and verification

Prioritize purpose, user agency, responsibility, familiarity, flexibility, simplicity, craft and useful delight. Keep the common workflow clear, use consistent spatial grouping and direct labels, provide undo or appropriate confirmation for consequential actions, and minimize personal data. Avoid decorative complexity without a demonstrated benefit.

Prototype and test representative interactions when needed. Check interrupted/reversed motion, rapid repeated input, pointer cancellation, boundary behavior, keyboard operation, themes, text enlargement and reduced-motion behavior. Compare actual usability and performance against the intended outcome. Report untested behavior rather than claiming the implementation follows a particular platform's exact motion or typography values.

## References

- [Designing Fluid Interfaces (WWDC 2018)](https://developer.apple.com/videos/play/wwdc2018/803/)
- [The Details of UI Typography (WWDC 2020)](https://developer.apple.com/videos/play/wwdc2020/10175/)
- [Motion transition options](https://motion.dev/docs/react-transitions) and [reduced motion](https://motion.dev/docs/react-use-reduced-motion) (only when already using Motion)
- [Reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) and [reduced transparency](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-transparency)
