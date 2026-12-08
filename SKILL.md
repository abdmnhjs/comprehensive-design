---
name: comprehensive-design
description: >-
  Build UI for any MVP with shadcn components, Material Symbols Outlined,
  a near-white gray canvas, white surfaces, and black text. No accent color
  until one is chosen. Use when creating or changing pages, layout, cards,
  sidebar, forms, icons, or any visual design. Also use when the user gives
  design feedback so the skill can be updated and committed.
---

# Comprehensive design

A portable UI skill for MVPs. Produce a clear interface. Contrast does the hierarchy. Decoration does not.

The product changes. These roles do not. Copy this file into a project and follow it. Do not invent a second palette per screen.

## Stack

Use the shadcn components already in the project. Do not invent a parallel button, input, dialog, or sidebar. Use the project typeface. Icons are Material Symbols Outlined, nothing else. Put color in semantic tokens, not in one-off classes.

## Icons

Use [Material Symbols Outlined](https://fonts.google.com/icons?icon.set=Material+Symbols&icon.style=Outlined). Load the variable font once:

```html
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,0,0&display=swap" rel="stylesheet" />
```

```html
<span class="material-symbols-outlined" aria-hidden="true">arrow_back</span>
```

- Outlined only. Weight 400, fill 0, grade 0, optical size 24.
- 20px next to a label, 24px when the icon stands alone. Do not mix sizes in one row.
- Color is `currentColor`, so the icon matches the text: black on a surface, white on a black button.
- The name is the ligature (`arrow_back`, `palette`), not an SVG copied from another set.
- A control that is only an icon still has an accessible name. The icon itself stays `aria-hidden`.

## Contrast

Three layers, always in this order:

1. **Canvas.** The page behind everything. A gray that is almost white (#F8F9FB). It belongs on the page frame only.
2. **Surface.** What the user works with: sidebar, header, cards, dialogs. White (#ffffff). A surface is lighter than the canvas, so it reads as the object.
3. **Ink.** Text, icons, and actions. Black (#000000) for anything the user must read or press. Secondary text is (#62666d). Do not put gray text on the gray canvas if a white surface can carry it.

There is no accent. Do not add blue, indigo, or any other hue. The main action, links, and focus are black. An accent color is chosen later, per product. Until then, black fills that role.

```text
canvas   (#F8F9FB)   page
surface  (#ffffff)   sidebar, header, card, dialog
ink      (#000000)   titles, body, icons, main action, links, focus
muted    (#62666d)   secondary text
line     (#e6e7ea)   borders
accent   —           not chosen yet; do not invent one
```

Hover stays a light gray (#f3f4f6) or lighter.

## Change a color without restyling

Colors are roles. To recolor a product, change the role's value. Do not paint components one by one.

- Canvas, surface, ink, muted, and line are the color decisions. Accent stays empty until that product explicitly chooses one.
- A chosen accent replaces black only on the main action, links, and focus. It does not recolor surfaces or body text.
- Black ink and a near-white gray canvas stay, even after an accent exists.
- Prefer semantic tokens (`bg-card`, `text-foreground`, `border-border`). While there is no accent, the primary button and the focus ring are black.
- Do not set a new hex inside a component unless that component is where the role is defined.

## Components

- One solid black button per view. Other actions stay outline or quiet.
- Cards are white, with a hairline border, on the gray canvas. Keep a modest radius. No drop shadow except a faint one on hover.
- Logos and avatars are square, with a small radius, not circles.
- Labels say what the control does. A field name is specific and short.
- Empty, loading, and error states are one short sentence. No illustration blocks.

## Do not

- Blue, indigo, or any accent hue before one is chosen for that product.
- Gradients, glass, blobs, or a colored icon tile on every card.
- A tinted page background (lavender, blue-gray, cream). The canvas stays a neutral near-white gray.
- Gray text on a gray canvas. Put secondary text on a white surface, or make it black.
- A new visual system beside shadcn.
- Another icon set (Lucide, Heroicons, Phosphor) or a filled, rounded, or sharp Material Symbol.
- Restyling a screen that was not part of the task.

## Check before finishing

- The page frame is the gray canvas. Sidebar and header are white.
- Content sits on white surfaces. Text, the main action, links, and focus are black.
- No blue or other accent appears.
- Every icon is a Material Symbols Outlined ligature, in black or in the text color of its control.
- A future accent could be added by changing one role, without repainting the canvas or the type.

## Feedback and improvement

When the user gives design feedback, points out a visual issue, or asks to improve a rule:

1. Acknowledge the problem clearly.
2. Edit this file directly and add or modify the relevant rule in the correct section.
3. Commit and push the change:

```bash
git add SKILL.md
git commit -m "improve design skill: [short description of the change]"
git push
```

4. Confirm to the user that the skill has been updated and pushed.

Always update the skill file and push it. Do not only suggest the change.
