# rezad design notes

These design notes explain why rezad keeps its grandfathered fix report sorted, small and free of runtime dependencies.

Goal: grandfathered fix for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Number formatting swaps comma and period between locales, so this case is handled explicitly.
