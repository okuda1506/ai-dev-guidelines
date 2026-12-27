# Material Design 3 UI Design Guidelines

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) · [Repository](../../README.md)

## Design direction

Use Google's Material Design 3 (M3) as the design language when implementing UI. Go beyond cards and rounded corners: **deliver the clear information hierarchy, coordinated tonal surfaces, adaptive layouts, and responsive interactions characteristic of Google's apps.**

- Preserve the brand, purpose, and business requirements of the product while standardizing color roles, typography, shapes, and interaction states.
- When M3 is the chosen direction, do not mix it with Apple-style Liquid Glass. Establish hierarchy through surface colors and shapes rather than glass effects or large shadows.
- Prioritize legibility and information density in management tools, and breathing room and emphasis in consumer-facing interfaces. Reserve strongly expressive shapes and motion for appropriate key moments.
- Reuse the project's design system and components. No particular UI library is required.

## 1. Layout and adaptive design

Structure pages around an app bar for context and actions, navigation for primary destinations, and panes for content. Choose layouts based on the available window width and height, not device names.

### Canonical layouts

Choose the pattern that best fits the relationship between content and actions.

| Layout | Suitable use | Narrow window | Wide window |
| --- | --- | --- | --- |
| Feed | Browse and compare products, articles, or work | One column or a manageable grid | Add columns as content allows |
| List-detail | Select and inspect emails, orders, or tasks | Show list and detail separately | Place list and selected detail side by side |
| Supporting pane | Editing, maps, or analysis with contextual tools | Collapse supplementary content into a sheet or toggle | Give the main area most of the space and place the supporting area alongside it |

- Detail content can stand on its own; supporting content helps with the main work. Let this distinction guide the choice.
- Do not squeeze a two-column desktop view onto a narrow screen or create gratuitous divisions on a wide screen.
- Preserve selection, scroll position, and unfinished input as far as possible. Returning from a detail view should restore the list state.
- Sheets and dialogs can support temporary tasks; avoid stacking multiple modals.

### Breakpoints and navigation

The following web starting points are inspired by M3 window size classes. CSS pixels are not physically equivalent to Android dp.

| Width | Default layout |
| --- | --- |
| Compact: below 600px | One pane. Bottom navigation bar for a few top-level destinations; otherwise a menu |
| Medium: 600–839px | Consider a navigation rail; maintain readable widths and add panes only where useful |
| Expanded: 840–1199px | Rail or sidebar; two panes where appropriate |
| Large: 1200–1599px / Extra-large: 1600px and above | Wider rail or drawer, multiple panes, and suitable maximum content widths |

- Keep the meaning, order, and selected state of primary navigation consistent across widths. Use tabs for related views within a page, not as a substitute for primary navigation.
- Communicate selection with a tonal background, icon fill, and/or text. Fixed navigation must not conceal content or keyboard focus.
- Start with a 4px or 8px spacing scale, 16–24px outer margins, 24–32px on wider windows, and 16–24px between panes. Adapt to available height, text zoom, and longer Japanese or Korean text.
- For web feeds, define a usable minimum card width and let column counts change. Avoid stretching content simply to fill space or introducing unnecessary horizontal scrolling.

## 2. Color and design tokens

Coordinate tonal surfaces and use accents according to action priority. Do not apply the brand color to every element.

| Color role | Use |
| --- | --- |
| Primary / On Primary | Most important actions and their text or icons |
| Secondary / Tertiary | Supporting choices, differentiation, and selective emphasis |
| Primary Container and related paired on-colors | Softer emphasis and the corresponding foreground colors |
| Surface / On Surface | Backgrounds and ordinary text |
| Surface Container (Low through Highest, etc.) | Distinguishing navigation, cards, and other surfaces |
| Outline / Outline Variant | Control boundaries or subtle separators |
| Error / On Error and related roles | Validation errors and abnormal states |

- Pair fill and foreground colors by role. Keep the meaning of tokens consistent across light and dark themes, changing the values as necessary.
- Build a coordinated tonal palette from the brand color. Dynamic Color is optional where supported; provide a fixed theme and preserve brand and semantic colors. There is no need to copy Google's brand palette.
- Share semantic tokens such as `--color-primary`, `--color-on-primary`, and `--color-surface` rather than hard-coding colors throughout components.

## 3. Typography and icons

**Use Roboto or Roboto Flex as the baseline, combined with brand typefaces and suitable language coverage.** For the web, a possible font stack is shown below. Check licenses for fonts you load and provide a fallback.

```css
font-family: Roboto, system-ui, "Noto Sans JP", "Noto Sans KR", sans-serif;
```

- Assign Display, Headline, Title, Body, and Label according to the text's purpose. Use size and weight to establish hierarchy rather than enlarging and bolding all headings.
- Suggested web starting sizes: Display 36–48px, Headline 24–32px, Title 18–22px, Body 14–16px, Label 12–14px. Use relative units where appropriate and start body line height around 1.5.
- Use tabular figures for number comparisons and monospace for code or logs. Keep labels concise, natural, and specific.
- Choose recognizable icons, such as Material Symbols, with consistent weight, size, and style. Start around 24px and consider a filled style for selected icons. The visual icon size and the interactive target are separate concerns.

## 4. Shape and elevation

- Use a small set of shape tokens by role. Web starting values: 4–8px for fields, 12–16px for cards, 24–28px for sheets and dialogs, and generous rounding for ordinary pill-shaped buttons. Not everything should be a capsule.
- Use opaque, neutral-toned surfaces as the base. Subtle tonal differences between adjacent surfaces communicate layering.
- Reserve shadows for floating actions, menus, and meaningful overlaps. Choose between elevated, filled, and outlined cards without nesting cards merely for borders or shadows.
- Use a scrim behind a modal dialog to direct attention. Avoid strong gradients, heavy shadows, and artificial depth as substitutes for hierarchy.

## 5. Component design

- Use filled buttons for primary actions and tonal, outlined, or text buttons for supporting actions. Use a floating action button (FAB) only for a clear, frequently used primary action.
- Align button and field heights, label-to-input gaps, and rows. Keep input labels identifiable instead of relying on placeholders. Display actionable validation errors near the affected field.
- Align comparable list content. If opening details is the row's action, make the whole row interactive. Use checkboxes, radio buttons, and switches according to their meaning.
- Reserve chips for real tasks such as filtering and showing selected conditions. Prioritize actionable counts or statuses in badges; avoid adding them indiscriminately.
- Use snackbars for brief feedback. Do not rely on disappearing notices alone for important failures or required decisions. Use dialogs for high-risk confirmations and dedicated pages for substantial editing.
- Choose progress indicators or skeletons appropriate to the process, reserving the final content space. Give useful next actions in empty and error states.

## 6. Motion and interaction states

- Distinguish hover, focus, pressed, selected, and disabled states. Use a subtle state overlay or ripple to provide Material-style feedback. Provide an explicit keyboard focus indicator.
- Open menus and sheets in a direction consistent with their origin. Move briefly and laterally between tabs, and make the relationship between a list and its detail apparent in transitions.
- For routine work interfaces, favor brief, functional Standard-style motion. Reserve expressive spring motion and shape changes for meaningful interactions. Suggested web timing: 120–180ms for state changes, 200–280ms for menus, and 250–350ms for view transitions. Do not force users to wait for animations before proceeding.
- Respect `prefers-reduced-motion`. Preserve functionality and content when reducing movement or shape changes. Avoid continuous decorative motion and provide a stop control or equivalent when required.

## 7. Accessibility

- Target WCAG 2.2 AA on the web. Verify actual color combinations: at least 4.5:1 for ordinary text, 3:1 for large text, and 3:1 for required non-text UI boundaries and state indicators.
- Start with touch targets around 48 × 48 CSS px. Maintain distinguishable targets and adequate spacing even in dense interfaces.
- Do not use color alone to signal state. Use appropriate HTML semantics, labels, selection states, focus order, and dialog focus management for keyboard and assistive technology access.
- Preserve functionality with text enlargement, zoom, landscape orientation, and narrow windows. Provide alternatives to drag- or gesture-only interactions.

## References

> **Reference policy for AI agents**
> Use this document as the primary design guide. Normally, there is no need to open the links below. Consult only the relevant source and section when a required detail is missing or a current official specification must be verified. Do not retrieve all links at once or crawl related pages exhaustively.

- [Material Design 3 — Canonical layout examples](https://m3.material.io/foundations/layout/canonical-examples/overview)
- [Material Design 3 — Scaffold](https://m3.material.io/m3/pages/scaffold)
- [Android Developers — Canonical layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts)
- [Android Developers — Window size classes](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes)
- [Android Developers — Adaptive navigation](https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation)
- [Material Design 3 — Grids & spacing](https://m3.material.io/foundations/layout/grids-spacing/density)
- [Material Design 3 — Color roles](https://m3.material.io/styles/color/the-color-system/)
- [Material Design 3 — Design tokens](https://m3.material.io/m3/pages/design-tokens)
- [Material Design 3 — Typography](https://m3.material.io/styles/typography/overview)
- [Material Design 3 — Fonts](https://m3.material.io/styles/typography/fonts)
- [Material Design 3 — Shape](https://m3.material.io/styles/shape/overview-principles)
- [Material Design 3 — Elevation](https://m3.material.io/styles/elevation/applying-elevation)
- [Material Design 3 — Components](https://m3.material.io/components/)
- [Material Design 3 — States](https://m3.material.io/m3/pages/interaction-states)
- [Material Design 3 — Motion](https://m3.material.io/styles/motion)
- [Material Design 3 — Transitions](https://m3.material.io/styles/motion/transitions)
- [Google Fonts — Material Symbols](https://developers.google.com/fonts/docs/material_symbols)
- [Material Design 3 — Accessibility](https://m3.material.io/foundations/designing/structure)
- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)

This document is an independent interpretation of Google's Material Design 3 for web applications. Numerical values, CSS, and adaptation examples are starting points defined by this guide, not official Google specifications. It does not imply official status or endorsement by Google.
