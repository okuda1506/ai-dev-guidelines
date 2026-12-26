# Apple UI Design Guidelines

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) · [Repository](../../README.md)

## Design direction

Use Apple's latest Human Interface Guidelines (HIG) and Liquid Glass design language as the foundation for UI implementation.
Do not merely take inspiration from Apple's design philosophy: **bring the polished appearance, material qualities, and interaction feel of Apple products and its official website into the actual UI.**

- Clear typography, generous but purposeful spacing, and content-first composition, as seen on Apple's website.
- Precise alignment, floating menus, translucent materials, and smooth, natural motion, as seen in iOS and macOS.
- Express premium quality through attention to detail, depth, spacing, light, and typographic balance rather than excessive decoration.
- Preserve each application's brand, purpose, and business requirements. When applying these guidelines to an existing screen, maintain consistency within the requested scope.

## 1. Core Apple design principles

### Hierarchy

Make content the focus. Design navigation and controls as a separate layer that does not interfere with the content.
Communicate the relative importance of headings, body text, supporting information, and primary actions through size, weight, position, and spacing.

### Harmony

Do not decorate each element in isolation. Align the composition, shapes, spacing, lighting, and shadows across the screen.
Create continuity between the corner radii of containers and their contents for a coherent silhouette.

### Consistency

Apply the same appearance, dimensions, states, and motion to elements with the same role or function.
Manage colors, radii, spacing, typography, shadows, and motion through shared design tokens instead of introducing inconsistent styles across screens.

## 2. Typography

**Use system fonts that approximate Apple's San Francisco (SF Pro) as the standard.**

On the web, use the Apple device's system font, with fallbacks to the operating system's system font and readable Japanese fonts on other platforms. Unless an existing brand font is specified, use a font stack such as:

```css
font-family: -apple-system, BlinkMacSystemFont, system-ui,
  "Hiragino Sans", "Noto Sans JP", "Segoe UI", Meiryo, sans-serif;
```

Apple devices use the San Francisco system font family and fall back to appropriate fonts for Japanese. Do not bundle or distribute SF Pro, SF Mono, or similar font files with a website. Other operating systems may not use the same typeface; prioritize readability and consistency.

- Use Semibold to Bold for headings, Regular to Medium for body text, and Regular for secondary information. Avoid excessively thin type.
- Give page titles a clear presence and establish typographic hierarchy through size and weight. Use bold hero headings on landing pages and prioritize information density in administrative interfaces.
- Use slightly tighter spacing for Latin-letter and numeric headings where suitable. Avoid excessive negative letter spacing in Japanese; maintain readable line height and natural wrapping.
- As a starting point, use a body size of 14–16px for web apps, 16–18px for descriptions, and 24–32px for ordinary page titles. Scale landing-page headlines responsively. Adjust these values to suit the use case and existing design instead of treating them as fixed rules.
- Use a readable monospace font (such as `ui-monospace`) for code and logs.
- Use concise, natural language. Avoid unnecessary arrows, badges, labels, and formulaic promotional copy.

## 3. Liquid Glass design

**As a general rule, use a Liquid Glass-inspired material for headers, navigation, dropdowns, context menus, tab bars, and floating toolbars.**

- Create a transparent functional layer that appears to float above the content. The underlying colors and content should show through softly while controls retain clear outlines.
- Combine a translucent material, background blur and saturation, fine borders, subtle highlights, and restrained shadows. Aim for glass-like thickness and depth rather than simply a translucent white card.
- Group floating navigation into capsules where appropriate. Arrange controls into meaningful groups and indicate the selected item through material brightness, fill, or shape.
- Give menus and popovers smooth corners and comfortable padding. Align items visually and distinguish hover, selected, and disabled states.
- Keep glass edges fine and lighting consistent. Avoid heavy white outlines, flashy glows, excessive gradients, and strong drop shadows.
- Use a soft milky white base in light mode and deep gray materials in dark mode. Increase opacity when needed to maintain text contrast against underlying content.
- Keep primary content, lists, tables, and forms on readable opaque surfaces as a rule. Do not apply glass materials everywhere or stack multiple glass layers.

### Material starting point for the web

The following values are examples from this guideline, not official Apple specifications. Adjust them for light and dark modes, the background, and the use case.

```css
/* Floating menus and similar controls with content behind them */
background: rgba(255, 255, 255, 0.64);
backdrop-filter: blur(24px) saturate(160%);
border: 1px solid rgba(255, 255, 255, 0.65);
border-radius: 20px;
box-shadow:
  inset 0 1px 0 rgba(255, 255, 255, 0.65),
  0 8px 28px rgba(0, 0, 0, 0.12);
```

In dark mode, adapt the background and border colors and reduce the white highlights. When backdrop filters are unsupported or transparency cannot be used, switch to a readable opaque surface.
This is a static web approximation, not Apple's native Liquid Glass feature.

## 4. Layout and colors

- Build around neutral colors such as white, off-white, light gray, and charcoal, using the product's accent color only where needed.
- Organize information with spacing and alignment rather than relying heavily on borders and cards. Keep related elements close and clearly separate distinct groups.
- Standardize spacing using multiples of 4px or 8px as a starting point. Distinguish outer margins, gaps between sections, and internal component padding.
- Start with corner radii of around 8–16px for content areas and 16–24px for floating menus, modals, and larger panels. Reserve capsule shapes for appropriate controls rather than rounding everything.
- Make important text and visuals clear. Reserve the accent color for primary actions and keep secondary actions understated.
- Build landing pages around bold headings, real product screens, and high-quality visuals. Use spacing and scrolling rhythm intentionally, removing unnecessary explanations and decoration.
- In dashboards and admin screens, balance density and readability. Clarify structure through headings, borders, and grouping.
- From desktop to mobile, rearrange elements according to their priority while maintaining readable sizes rather than merely scaling the layout down.

## 5. Motion design

**Use light, smooth, continuous interactions like those in Apple products.**

- On button press, use a very slight scale reduction and changes in color, brightness, or shadow to provide tactile feedback. Return naturally to the original state.
- Menus should expand smoothly from their originating control or position, combining opacity and scale. Avoid abrupt appearances and disappearances.
- For tab and segmented-control changes, maintain visual continuity, for example by moving the selection indicator to the next position.
- For modals, drawers, and page transitions, make the origin and direction of movement understandable. Do not animate unrelated elements together.
- Give scroll-triggered reveals a meaningful order for headings, explanations, and visuals. Prevent later content from appearing prematurely on initial render.
- Start with around 150–220ms for routine interactions, 200–320ms for menu and panel transitions, and 300–600ms for landing-page reveals. These are defaults in this guideline, not official Apple specifications.
- Prefer easing curves that start promptly and settle naturally over linear movement (for example, `cubic-bezier(0.2, 0.8, 0.2, 1)`). Use spring-like motion sparingly where appropriate.
- Avoid excessive bouncing, rotation, flashing, long waits, and meaningless continuous animation. Motion should help users understand and interact comfortably.
- Respect `prefers-reduced-motion` so that reducing motion does not remove content or functionality. Consider ways to stop or hide content that moves automatically for extended periods.

## 6. Icons, states, and accessibility

- Choose simple, meaningful, optically consistent icons in the spirit of SF Symbols. On the web, use existing icon sets with appropriate licenses or original line art; do not distribute Apple's font or symbol assets without authorization.
- For brand logos or app icons, use identifiable simple shapes, layer relationships, light, and shadow. Convey Liquid Glass-inspired depth through outlines and materials rather than intricate ornamentation.
- Visually distinguish hover, pressed, focus, selected, disabled, loading, success, and error states without relying on color alone.
- Prioritize readability, usability, and accessibility over aesthetic effects. Maintain text contrast even on translucent surfaces and support keyboard navigation and text enlargement. Aim for WCAG 2.2 AA on the web.

## References

> **Reference-reading policy for AI**
> Use this file as the primary design guideline. By default, there is no need to open the linked pages below. Only consult the relevant source and section when this file lacks information required for implementation or when current official specifications must be verified. Do not fetch every link at once or read related pages exhaustively.

- [Apple HIG — Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)
- [Apple HIG — Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
- [Apple HIG — Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
- [Apple — Managing the fonts for your app](https://developer.apple.com/documentation/technologyoverviews/managing-the-fonts-for-your-app)
- [Apple HIG — Materials](https://developer.apple.com/design/human-interface-guidelines/materials)
- [Apple — Adopting Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass)
- [Apple HIG — Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
- [Apple HIG — App icons](https://developer.apple.com/jp/design/human-interface-guidelines/app-icons)
- [Apple HIG — Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [WCAG 2.2 (W3C)](https://www.w3.org/TR/WCAG22/)

This document interprets Apple's official principles for web applications and defines independent design guidance. Its numerical values and CSS are implementation examples, not official Apple requirements.
