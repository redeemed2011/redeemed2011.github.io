---
published: false
---

# Portfolio editing guide

Read the [portfolio conventions](README.md#conventions) before editing. They govern the page order, project claims, images, privacy, review and publication. Use this file for the visual language and interactions. When a shared design skill or an older copy disagrees, follow this repository. Update these instructions with any approved change to the rules.

## Scope and sources

- Keep [the home page](index.html) and [the approach article](approach/index.html) plain HTML with inline CSS and small scripts. No build step or new dependency. Check both copies when changing a shared style or interaction.
- Preserve the public URLs and existing navigation. Leave unlinked previews unlinked and keep their indexing restrictions. A draft is a separate design decision.
- Follow the [card order and copy rules](README.md#card-structure). Keep approved wording unless asked to edit it. Lead with a concrete outcome. Use one idea per sentence, avoid repetition, hype and em dashes, and verify every number. Use short sections and lists instead of tables, including in reviews.

## Visual language

Check the final cascade under `html.site` and `.pg`. The earlier base styles alone give a different design.

- Keep the dark background `#14100d` and panel `#1a1410`. Use `#f4ede6` for primary text, `#c4b5a7` for secondary text and `#9a8a7b` for quieter details. Orange `#f97316` marks highlights and results, amber `#fbbf24` identifies links and focus, and peach `#fdba74` supports labels. Reuse the two border colors `#30251d` and `#46352a`. Check contrast on the actual surface.
- Body text uses Inter at 16px with 1.62 line height. Use the existing `--hf` (Space Grotesk) for the main heading and hero, `--display` (Bricolage Grotesque with Inter fallback) for result leads, and `--mono` (JetBrains Mono with system fallbacks) for metadata, numbers, buttons, chips and section labels. Keep bold display type tightly spaced.
- Preserve the bracketed mono heading and trailing rule, the dim orange `>` before metadata, the orange left rule on a result and three to seven rounded stack chips per project. Project articles are flat, separated by a thin rule with 44px spacing on either side. The final article drops the divider. Hero tiles use their own 12px corners and 12px by 14px padding.
- Start at 390px. Cap the main column at 1140px. Use 16px side padding, then 32px from 720px. Keep the existing 720, 860 and 1024px layout transitions. Switch navigation at 1024px. Leave the sticky header's 72px scroll clearance. Aim for 62 to 68 characters per line and retain the current 72px section rhythm. Use shrinkable grid tracks and wrap long headings and words.
- For illustrations use the same palette and type roles with local fallbacks. Follow the [image and privacy rules](README.md#image-rules). Set image dimensions, provide alt text and a caption, and lazy-load below the fold. Keep review captures out of the site.

## Interaction and review

1. Keep reading, links and the phone menu usable without JavaScript. Test keyboard navigation, active links, anchors and every instance of an animation. Respect reduced motion. Preserve the 2px amber focus outline with 3px offset and 44px control targets. Inline prose links are separate. The current navigation omits a skip link. Revisit that decision explicitly before changing it.
2. For page changes, check before and after the edit. When the shared `web-design` toolkit is available, set `PORTFOLIO` to this checkout’s absolute path. Run `node web-kit/webcheck.mjs --site portfolio --dir "$PORTFOLIO" --pages ,approach/` from the toolkit root. Include any changed preview explicitly. Review Chromium, Firefox and WebKit at 390×844 and 1280×800, check for sideways scrolling, and inspect the changed regions. Use the [local review procedure](README.md#preview-locally) too.
3. Check all review images for private data. Resolve hard failures or get explicit acceptance of each remaining issue before sharing a preview. Include the check summary, phone before/after crops and any wording changes. For SVG changes include the reviewed motion preview and contact sheet when applicable.
4. Follow the [publisher rule](README.md#publishing). After approved publication, verify that the live pages match the reviewed revision. Refresh external visual baselines only for an approved, published design and report the update.
