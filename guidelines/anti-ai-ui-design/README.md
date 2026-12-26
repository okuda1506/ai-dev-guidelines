# Anti-AI-Looking UI Design Guidelines

[English](README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) · [Repository](../../README.md)

## Core approach

Do not use decoration as a substitute for quality. Structure the UI so that users can accomplish their goals easily.
Rather than adopting familiar AI-generated UI patterns unchanged, decide whether each element is necessary before implementing it.

These guidelines apply to web applications generally. There is no need to imitate any particular product. Respect explicitly specified design directions, existing brands, and business requirements.

## 1. Avoid decoration without a purpose

- Do not add thick colored stripes to the left edges of cards or lists for decoration.
- Instead of using color coding for its own sake, communicate structure through backgrounds, subtle borders, spacing, and typographic hierarchy.
- Avoid excessive gradients, shadows, corner radii, icons, and cards.
- Reserve color emphasis for meaningful purposes such as primary actions and important states.

## 2. Remove redundant explanations

- Do not repeat information that is already apparent from labels, inputs, or buttons in supporting text.
- When the interaction is obvious, make the UI work with labels and controls alone.
- Retain information users need to make decisions, including input requirements, error recovery instructions, outcomes, and important warnings.

## 3. Avoid stacking modals

- As a general rule, avoid opening a modal from inside another modal.
- Complete related input and selection tasks within the same screen using dropdowns, inline fields, selection tags, or similar controls.
- Consider a dedicated page for workflows that require many input fields.
- Do not omit necessary confirmation for actions such as deletion or discarding unsaved data. Present it without creating nested modals.

## 4. Keep headings and wording concise

- Use plain, natural labels for page names, headings, menus, and buttons that describe their actual function or action.
- Avoid poetic slogans, excessive exclamation marks, and formulaic, dramatic sentence fragments in admin and functional screens.
- For example, use "Files" rather than "Set your files free," and "Organize" rather than a slogan about saying goodbye to clutter.
- Use promotional copy on marketing pages only where appropriate to the product and brand.

## 5. Keep only necessary information

- Limit the UI to elements needed for the user's actions or decisions on that screen.
- Do not add purposeless greetings, decorative KPI cards, repeated supporting information, or unnecessary sections.
- In lists, prioritize the data needed for comparison, searching, and actions. Move detailed information to a detail view when appropriate.
- Adjust information density and spacing to reduce unnecessary vertical scrolling, without removing important information or actions.

## 6. Reserve badges and emphasis mainly for exceptions

- Do not show every normal state or ordinary piece of information as a colored badge.
- Show ordinary states in plain text or understated styles when needed, and prioritize emphasis for abnormal, unresolved, or attention-required states.
- Keep state information visible when it is important to the workflow. Use labels or icons as well as color to distinguish states.

## 7. Prevent layout shifts during loading

- Reserve space for images, video, asynchronously loaded data, and similar content whenever possible.
- Specify image width and height or a CSS `aspect-ratio` so surrounding elements do not move when content loads.
- Avoid layouts where buttons or links shift during loading and cause accidental clicks or taps.
- Apply the same principle to responsive layouts.

## 8. Make interactive targets easy to activate

- When a list navigates to a detail view, generally make the entire row clickable or tappable instead of limiting the interaction to a tiny "View" button on the right.
- Clearly indicate hover, focus, and selected states, and use a subtle chevron to communicate navigation when appropriate.
- If a row contains separate actions such as edit, delete, or a checkbox, ensure these are not confused with row navigation.
- Support keyboard interaction, visible focus, appropriate semantics, and adequately sized interaction targets.

## 9. Consult design references when requested

- Consult relevant reference URLs, images, apps, or design directions only when explicitly provided or specified by the user.
- Understand the reference's information architecture, spacing, grouping, control placement, and navigation, and adopt elements that suit the task.
- Without explicit direction, do not make research or imitation of third-party interfaces a prerequisite.
- Even when a reference is specified, adapt it to the application's purpose, existing structure, and target devices rather than applying it indiscriminately.

## 10. Match skeletons to the actual layout

- Design loading placeholders based on the layout that will be shown after loading completes.
- Match the position, shape, size, and spacing of lists, cards, images, icons, and text as closely as possible.
- When the number of results is unknown, preserve an appropriate height and expected structure to reduce unnecessary movement when loading completes.
- Avoid excessive skeletons and flashing, and account for short loading times and reduced-motion preferences.

## References

The following related resources discuss similar UI improvements. These guidelines generalize the ten ideas for web applications and add independent design criteria; they do not reproduce the posts or video.

- [gokhan (@gkurttech) — How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589) (December 24, 2026; original explanatory video)
- [Nidone (@nmdev_v) — Japanese summary of ten tips](https://x.com/nmdev_v/status/2136308464192209400) (December 25, 2026)

There is normally no need to open reference links during implementation. Consult only the relevant sources when needed.
