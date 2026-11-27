# CodeLens interface motion guide

Use motion to make the interface easier to read and operate. The visual language stays quiet: short control feedback, clear page entrances, and restrained ambient movement. The shared values and keyframes live at the end of `src/App.css`.

## Principles in this interface

- **Squash and stretch:** A small press response on primary and shortcut buttons makes activation feel direct without distorting labels.
- **Anticipation:** The Analyze action uses one short windup on hover to signal the next action. Do not delay the actual response to a click.
- **Staging and focus:** The editor receives a subtle focus-within frame; the active analysis tab has a clear indicator.
- **Pose to pose:** Page and panel entrances move from a defined start state to a stable end state, with small stagger offsets to guide attention.
- **Follow through:** Hover feedback settles with a soft overshoot curve instead of stopping abruptly.
- **Slow in, slow out:** Shared easing gives transitions a calm start and finish; keep routine control responses snappy.
- **Moving in arcs:** The decorative CodeLens mark follows a small elliptical path. Keep functional controls and reading content on stable paths.
- **Secondary action:** Small icon movement supports the primary hover state without competing with the label or action.
- **Snappy timing:** Use the shared short, settle, and entrance durations. Avoid long waits on buttons, navigation, and task feedback.

## Implementation rules

1. Reuse `--motion-snap`, `--motion-settle`, `--motion-enter`, `--ease-settle`, and `--ease-follow` for new UI motion.
2. Keep continuous loops decorative, subtle, and few. Never animate code or long-form text while a user is reading it.
3. Do not use motion as the only indication of selection, success, error, or loading; pair it with visible text, color, or structure.
4. Respect `prefers-reduced-motion`. Add new effects inside the existing reduced-motion strategy.
5. Check focus-visible, hover, active, disabled, and mobile states when changing an animated control.
