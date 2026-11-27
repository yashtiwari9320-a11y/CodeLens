# CodeLens UI guidance

For future frontend or website UI changes in this repository, follow `UI_MOTION_GUIDE.md` and keep the existing graphite, white, and signal-red visual system coherent.

- Use motion to clarify state, focus, and cause-and-effect. Apply the classic animation principles where they fit; do not force every principle onto every control.
- Prefer the shared motion tokens and keyframes in `src/App.css` before adding one-off animation rules.
- Keep action feedback quick, page and panel entrances brief, and ambient movement slow and limited to decorative elements.
- Preserve keyboard focus visibility and support `prefers-reduced-motion` for every new animation or transition.
- Keep content readable during entrances and never make essential information depend on animation.
