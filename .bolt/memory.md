# Project memory

## Product intent & audience

- App built with Vite + React (JSX, Tailwind CSS, React hooks, lucide-react icons; stock imagery via Unsplash links). Specific product purpose not yet established in this conversation.

## Brand personality & voice

- No project-specific voice or personality signals yet beyond general preference for polished, production-quality design.

## Visual design & UX direction

- Styling pipeline uses Tailwind CSS v4 (via `@tailwindcss/postcss` PostCSS plugin) — not the legacy v3 setup.
- Pre-existing design classes and layout were intentionally left untouched during the build fix; treat current design tokens/classes as authoritative going forward.

## Decisions, constraints & rationale

- Tailwind v4 mismatch fixed: packages were missing/partially installed and config targeted v3; resolved by installing Tailwind with the v4 PostCSS plugin and updating PostCSS config.
- An unrelated npm dependency conflict required installing with the standard peer-deps workaround flag; this may recur on future installs.
- A Tailwind config file edit was attempted, deemed unnecessary, and reverted — the legacy config file is kept as-is.
- Production build verified passing after fixes.

## Open questions & assumptions

- Assumed the Tailwind v4 upgrade path (plugin-based PostCSS) is acceptable long-term rather than downgrading to v3.
- Whether any v4 breaking changes (e.g., theme config differences) could affect future styling work is unverified.