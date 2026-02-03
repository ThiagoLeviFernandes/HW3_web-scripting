# HW3 — Design Token Palette

## LLM Transcript Snippet

**Prompt**
> Propose a small, neutral design token set (CSS variables) for a portfolio homepage. Ensure WCAG AA contrast.

**Model Output (excerpt)**
- Dark navy background
- Light text
- Blue accent
- System font stacks

**My Review & Revisions**
- Renamed colors to semantic tokens (`--bg`, `--surface`, `--text`)
- Increased contrast between `--text` and `--bg`
- Added spacing and radius tokens for consistency
- Simplified font scale to reduce cognitive load

## Design Notes
- `--bg`: page background
- `--surface`: cards and sections
- `--text`: primary text color
- `--muted`: secondary text
- `--accent`: links and focus outlines
- Typography tokens control hierarchy and consistency

## Accessibility Notes
- Text contrast checked with WebAIM Contrast Checker
- `--text` on `--bg`: ~12.6:1
- Focus outlines preserved
- Meaningful link text used
- `lang="en"` and descriptive `<title>` included

## Timebox
~2.5 hours

## Repo
