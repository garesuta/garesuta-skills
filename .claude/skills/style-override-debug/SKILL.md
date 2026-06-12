---
name: style-override-debug
description: Diagnose why a CSS value set via MUI `sx`, `className`, or inline style is NOT taking effect on screen — usually a higher-specificity theme `styleOverrides` descendant selector beating it. Use when a font-size / weight / color / spacing you set renders as a different value, when only SOME sibling elements respect your value, or when DevTools shows your rule crossed out.
---

# Style Override Debugging (MUI + Emotion)

When a style you set "doesn't apply," do not re-edit the same `sx` again and again. The value is almost always correct; a more specific rule is winning. Find the winning rule, then escape or outrank it. This skill is the repeatable process, distilled from a real case (the StaySync calendar identity headers rendering 12px when `sx` said 10px).

## Symptom

You set a value (e.g. `sx={{ fontSize: 10 }}`) but the element renders at a different value. Editing the `sx` has no visible effect.

## The asymmetry tell (read this first)

If some elements respect your value and visually-similar siblings do not, that asymmetry IS the diagnosis. It means a parent/descendant rule is forcing the value, and the elements that "win" do so because they carry their *own* explicit value, while the broken ones are bare inheritors.

Worked example: in a calendar header row, the date numbers rendered at the intended 10px but the identity labels (`ROOM NAME`…) rendered at 12px. Reason: the date numbers were `<Typography sx={{ fontSize: 10 }}>` (own value, escapes the parent rule); the identity label was a bare `<Box component="span">` with no own `fontSize`, so it inherited the cell's globally-forced 12px. Same row, two outcomes, one cause.

## Process

1. **Confirm in DevTools, do not guess.** Inspect the element. In the Styles panel, find the rule actually setting the property (the one NOT crossed out). Copy its full selector and the file/line if shown. Note the emotion class suffix — e.g. `.css-1fcmffe-MuiTableHead-root` tells you the source is the `MuiTableHead` theme override.

2. **Locate the source in code.** Grep for the winning *values* and *selector fragments*, not just the property. Distinctive values are the fastest hook:
   - the literal numbers/colors from the winning rule (`letter-spacing: 0.5px`, `#ECEEF0`, `font-size: 12`)
   - the component name from the class suffix (`MuiTableHead`, `MuiTableCell`)
   - `styleOverrides` in the theme (`src/theme/**/create-components.js`, `create-typography.js`)

   ```
   Grep: "MuiTableHead|0\.5px|ECEEF0|font-size: 12"  in src/theme
   ```

3. **Do the specificity math.** Theme `styleOverrides` for a component frequently emit a *descendant* selector. Compare class counts:
   - `.MuiTableHead-root .MuiTableCell-root` = **two classes** → specificity (0,2,0)
   - a per-element `sx` prop = **one class** → specificity (0,1,0)

   Two classes beat one. This is why `sx` on the inner element silently loses to a component-level `styleOverrides` descendant rule. `sx` only reliably wins ties (equal specificity, where it is injected later).

4. **Classify the property.** Is it *inherited* (font-size, font-weight, color, letter-spacing, text-transform, line-height) or *not* (background, border, padding, width, position)? Inherited properties can be fixed by styling a child; non-inherited ones cannot (the child has nothing to inherit, so you must outrank the rule on the same element).

## Fix patterns (prefer earlier ones)

1. **Move the style onto a child the override does not target.** Best fix for inherited properties. The global rule styles the cell (`.MuiTableCell-root`); put the `fontSize`/`fontWeight`/`color` on the inner `<span>`/`<Typography>`. The child's own value (0,1,0) competes against nothing on the child, so it wins, and the parent override never reaches it. No `!important`, no specificity war, localized to one component.

   ```tsx
   // BEFORE — loses to .MuiTableHead-root .MuiTableCell-root
   <TableCell sx={{ fontSize: 10, fontWeight: 700 }}>{label}</TableCell>

   // AFTER — type on the span the global doesn't target
   <TableCell>
     <Box component="span" sx={{ fontSize: 10, fontWeight: 700, color: s.text }}>
       {label}
     </Box>
   </TableCell>
   ```

2. **Outrank locally by nesting the selector.** For non-inherited properties, or when you can't restructure, write the override at the parent with ≥ the global's specificity:

   ```tsx
   <Table sx={{ '& .MuiTableHead-root .MuiTableCell-root': { background: 'var(--surface-header)' } }} />
   // .css-x .MuiTableHead-root .MuiTableCell-root = (0,3,0) > global (0,2,0)
   ```
   Caution: a descendant override like this also beats any per-cell `sx` for the same property — so don't use it for values that need to differ per element (it will clobber them). Use it only for uniform chrome (background, border, divider).

3. **`!important` in `sx`.** Last resort. `sx={{ fontSize: '10px !important' }}`. Works against any non-`!important` rule regardless of specificity, but it's a smell and the next person fights you. Leave a comment with the reason.

4. **Fix the global override itself.** If the theme `styleOverrides` value is wrong for *all* consumers (not just your surface), correct it in `src/theme/**`. Only when the change is intended app-wide — a shared theme edit ripples everywhere.

## Verify

Reload, re-inspect the element, confirm the computed value and that your rule is now the winning (non-struck-through) one. Run `npx eslint <file>`. Run the production build only at end of task (see the build-cadence convention), not after each tweak.

## Pitfalls

- **Re-editing the losing `sx`.** If a change has no visual effect, stop editing it — you are not the winning rule. Go to DevTools.
- **Assuming `sx` always wins.** It wins ties, not higher specificity. Component `styleOverrides` descendant selectors outrank it.
- **`tnum` / `text-transform` are not size.** Tabular-nums and letter-spacing change width/shape, never glyph height; don't chase them when the real issue is `font-size`.
- **Inherited vs not.** Don't try to fix `background` by styling a child — nothing inherits it.
- **Shared shells.** A component reused across surfaces (e.g. a shared grid) means a fix there changes every consumer. Localize to the surface when the intent is local.
