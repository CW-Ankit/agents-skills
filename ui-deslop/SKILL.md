---
name: ui-deslop
description: Review, critique, and fix AI-generated-looking UI. Use when building a new screen, cleaning up an existing interface, or checking whether a design looks like generic AI output, applying the unslop rules collected from @gkurttech's video series.
---

# UI Deslop

## Review a UI

- Inspect the real screen first through screenshots, a running build, or the component code, and judge what is actually rendered rather than what the code intends.
- Check every rule below against the screen and list each violation with the element that breaks it, ordered by how much it hurts clarity or use.
- Separate decoration from information before recommending a removal, and keep anything that carries real meaning, status, or brand identity.
- Prefer deleting and simplifying over adding new styling, components, or copy.
- Verify the fixed screen at a narrow mobile width as well as desktop, since click targets, wrapping copy, and layout shift show up first on small screens.
- Screenshot the same screen before and after a cleanup pass and compare them side by side, which exposes leftover decoration the code view hides.

## Rules from part 1

Source: @gkurttech, "How to unslop your UI" part 1 (see `references/sources.md`).

- Remove colored left borders from cards and list rows when the color is decoration. Keep color only where it encodes a consistent meaning the user can learn.
- Delete helper text that restates its label or control. Keep guidance only where the choice is unfamiliar, risky, or hard to reverse.
- Never open a modal from inside another modal. Replace stacked dialogs with one flow, inline editing, a drawer, or a full page, and keep destructive confirmations inside that single surface.
- Write plain copy that names the thing and the outcome. Cut flowery, grandiose, or marketing-flavored microcopy from product screens.
- Critique the screen, fix what the critique finds, then delete more. Treat welcome banners, vanity stat cards, and filler sections above the real content as the first candidates.
- Reserve badges and status pills for exceptional states that need attention. Leave normal rows unbadged so the exception is the thing the eye finds.
- Prevent layout shift by reserving space for images and async content with fixed aspect ratios or sized containers, so buttons and text never jump while loading.
- Make the full row clickable when a row leads somewhere. Do not leave a small text link as the only target at the end of a row.
- Study real shipped apps in the same category before inventing a pattern, and copy their restraint. Treat generic AI-generated conventions as a warning sign, not a reference.
- Use one consistent skeleton loading state that matches the layout it replaces. Avoid blank screens, spinners, and mismatched placeholders for the same content.

## Additional rules

Distilled in our own words from [gwevans/skills deslop-ui](https://github.com/gwevans/skills/blob/main/skills/deslop-ui/SKILL.md) (see `references/sources.md`); where it repeats a part-1 rule, the part-1 wording above stands.

- One term per concept on every surface, in words customers understand; keep codebase jargon out of the UI unless the jargon is the product. Show each fact once per page, and put secondary explanation in a tooltip rather than a sublabel.
- Buttons name the exact action, not a generic verb. Skip eyebrow labels, zero-padded numbering, all-caps labels, and joining words with separator characters.
- Use the fewest borders possible and never nest them. Build hierarchy with type size and weight before color, and drop glows, gradients, pulsing dots, decorative icons, and sparkle icons.
- Hide a section that does not apply. An empty state says what the user will get, with a call to action only when they can add the missing data; upsell and locked-feature UI is the exception and stays visible.
- Group by proximity: related items close, larger gaps between groups, each control next to the thing it changes, one alignment per section, padding on the parent rather than each child.
- Keep the main content above the fold on a 14-inch laptop, give each view one dominant element, and use the project's shared page container and available width before wrapping or truncating.
- One filled primary button per view. Show a summary first and cap long lists behind "Show more". Keep tabs and filters in the URL so views are shareable and survive a refresh.
- Reuse the existing component and apply each change to all sibling pages. Use monospace only for literal machine text, logos instead of words for brands where possible, and straight lines with square marks in charts, always showing isolated points.
- For a large redesign, draw about three structurally different options in a design tool if one is available and wait for a choice before coding. When removing UI, clean up the obsolete plumbing and zombie code behind it.

## Apply the fixes

- Change the smallest set of elements that resolves each violation, and keep the app's existing design system, tokens, and components.
- When a fix removes information, say what was removed and where the user can still find it.
- Recheck loading, empty, and error states after editing, since skeleton, badge, and layout shift problems hide there.
- Report the result as the rules that were broken, what changed for each one, and anything left unfixed with the reason.

## Keep the rules current

- Read `references/sources.md` before checking for new material, and treat its seen list as the record of parts already captured.
- When a new part of the series appears, extract each new rule in your own words with the example that demonstrates it, add it under a new part heading above, and record the post in `references/sources.md`.
- Merge a new rule into an existing one instead of duplicating it when both say the same thing, and note the newer part as an additional source.

## Related tools

These overlap with this skill, so pick one per project rather than stacking them:

- [impeccable.style](https://impeccable.style/) — a broader design skill for coding agents including Codex CLI and Google Antigravity, installed per project with `npx impeccable install`, then `$impeccable init` on Codex. It keeps `PRODUCT.md`/`DESIGN.md` context, offers critique/audit/polish commands, and includes a 63-rule detector that can run in CI. Best for ongoing UI work inside a repo.
- [heydamir/unslop](https://github.com/heydamir/unslop) — a single-flow skill for Claude Code, Codex, and Google Antigravity (CC BY 4.0, credit Damir Sokolovsky). It audits a screen, proposes a direction taken from the product, then fixes it in nine passes: spacing, color, icons, copy, type, layout, details, visuals, motion. Best for a one-screen makeover; it asks before editing.

- [gwevans/skills deslop-ui](https://github.com/gwevans/skills/blob/main/skills/deslop-ui/SKILL.md) — a broader rule set across text, layout, behavior, consistency, and process. Its non-overlapping rules are distilled under "Additional rules" above, with credit; the repo carries no license file, so do not copy its text verbatim.

This skill stays as the lightweight @gkurttech checklist on top of either.
