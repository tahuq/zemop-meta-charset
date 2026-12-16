# zemop-meta-charset design notes

These design notes explain why zemop-meta-charset keeps its meta charset report sorted, small and free of runtime dependencies.

Goal: meta charset for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
