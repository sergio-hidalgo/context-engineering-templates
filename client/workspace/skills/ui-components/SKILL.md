# SKILL: UI Components

> Design System · Design Tokens · Component Library · Styling · UI Strings

## Purpose

Guide creation and extension of UI components. All visual output must follow the
project's design system. Load this skill before creating any new component or
modifying visual output.

---

## Design tokens (these are the ONLY values ever used for colour)

Define design tokens as CSS custom properties and expose them through your CSS framework
(e.g. Tailwind theme extension). Never use arbitrary hex values in component code.

```css
/* src/styles/global.css — replace with your actual palette */
:root {
  --color-primary:     oklch(57% 0.10 [hue]);   /* primary actions, nav, headers */
  --color-text:        oklch(10% 0.00 0);        /* body text */
  --color-secondary:   oklch(68% 0.07 [hue]);   /* hover states, transitions */
  --color-warm:        oklch(85% 0.04 [hue]);   /* cards, soft backgrounds */
  --color-surface:     oklch(97% 0.01 [hue]);   /* main background canvas */
}
```

| Role                | Token        |
|---------------------|--------------|
| App background      | `--color-surface`    |
| Primary buttons     | `--color-primary`    |
| Hover states        | `--color-secondary`  |
| Nav / headers       | `--color-primary`    |
| Cards / featured    | `--color-warm`       |
| Body text           | `--color-text`       |
| Panel background    | `--color-warm` @ 30% opacity  |
| Panel border        | `--color-warm` @ 50% opacity  |
| Accent panel bg     | `--color-primary` @ 30% opacity |
| Accent panel border | `--color-primary` @ 50% opacity |

> Replace the token names and values with your actual design system.
> The table structure above is the recommended format.

---

## The No-Line Rule

**`1px solid` borders are prohibited for layout sectioning.** Define boundaries through:

- Tonal shifts (warm card on a lighter background)
- Generous negative space
- Ghost / low-opacity borders on inputs only

---

## Typography

```css
/* Replace with your chosen font and scale */
.text-display  { font-size: 3.5rem; font-weight: 700; letter-spacing: -0.02em; }
.text-headline { font-size: 2rem;   font-weight: 700; }
.text-body     { font-size: 1rem;   line-height: 1.6; }
.text-label    { font-size: 0.6875rem; font-weight: 500;
                 text-transform: uppercase; letter-spacing: 0.05em; }
```

---

## Component patterns

### Primary button

```tsx
<button className="bg-[var(--color-primary)] text-white rounded-xl px-6 py-3
                   hover:bg-[var(--color-secondary)] transition-colors font-medium">
  [Action Label]
</button>
```

### Secondary / ghost button

```tsx
<button className="border border-[color-mix(in_oklch,var(--color-primary)_20%,transparent)]
                   text-[var(--color-text)] rounded-xl px-6 py-3
                   hover:bg-[color-mix(in_oklch,var(--color-secondary)_10%,transparent)]
                   transition-colors">
  [Action Label]
</button>
```

### Card (warm background)

```tsx
<div className="bg-[var(--color-warm)] rounded-2xl p-6 space-y-3">
  <h3 className="font-bold text-[var(--color-text)]">{title}</h3>
  <p className="text-base leading-relaxed text-[var(--color-text)]">{content}</p>
</div>
```

### Glassmorphism nav

```tsx
<nav className="sticky top-0 z-50 h-20 flex items-center px-8 gap-8
                bg-[color-mix(in_oklch,var(--color-surface)_50%,transparent)]
                backdrop-blur-[16px]">
  {/* nav links */}
</nav>
```

### Frosted panel

```tsx
<aside className="bg-[color-mix(in_oklch,var(--color-secondary)_30%,transparent)]
                  border border-[color-mix(in_oklch,var(--color-warm)_50%,transparent)]
                  rounded-2xl p-5">
  {/* secondary content */}
</aside>
```

### Input field (label above, not placeholder-only)

```tsx
<div className="space-y-1.5">
  <label className="text-[0.6875rem] font-medium uppercase tracking-[0.05em]
                    text-[var(--color-text)]">
    {label}
  </label>
  <input
    className="w-full bg-[var(--color-surface)]
               border border-[color-mix(in_oklch,var(--color-warm)_15%,transparent)]
               rounded-lg px-4 py-3 text-[var(--color-text)]
               focus:outline-none focus:ring-2
               focus:ring-[color-mix(in_oklch,var(--color-primary)_40%,transparent)]"
  />
</div>
```

---

## Search form component breakdown

### Filter chips (multi-select)

```tsx
{FILTER_OPTIONS.map(option => (
  <button
    key={option}
    onClick={() => toggleFilter(option)}
    className={selected.includes(option)
      ? "bg-[var(--color-primary)] text-white rounded-full px-5 py-2 text-sm"
      : "bg-[var(--color-warm)] text-[var(--color-text)] rounded-full px-5 py-2 text-sm"
    }
  >
    {option}
  </button>
))}
```

### Free-text query textarea

```tsx
<div className="space-y-1.5">
  <label className="text-[0.6875rem] font-medium uppercase tracking-[0.05em]
                    text-[var(--color-text)]">
    [Search input label]
  </label>
  <textarea
    value={query}
    onChange={e => setQuery(e.target.value)}
    minLength={[MIN]}
    maxLength={[MAX]}
    rows={5}
    placeholder="[Placeholder text]"
    className="w-full bg-[var(--color-surface)]
               border border-[color-mix(in_oklch,var(--color-warm)_15%,transparent)]
               rounded-lg px-4 py-3 text-[var(--color-text)] resize-none
               focus:outline-none focus:ring-2
               focus:ring-[color-mix(in_oklch,var(--color-primary)_40%,transparent)]"
  />
  <p className="text-right text-[0.75rem] text-[var(--color-text)] opacity-50">
    {query.length} / [MAX]
  </p>
</div>
```

---

## UI string reference (template)

> Replace with your project's actual UI strings. Keep all strings in the same language
> throughout the app. Use domain vocabulary defined in the root `AGENTS.md`.

| Context              | String                                           |
|----------------------|--------------------------------------------------|
| Nav: Search          | `[Search area label]`                            |
| Nav: Saved           | `[Saved area label]`                             |
| Nav: Deleted         | `[Deleted area label]`                           |
| Nav: Catalogue       | `[Catalogue area label]`                         |
| Primary CTA          | `[Action verb + noun]`                           |
| Loading state        | `[Loading message...]`                           |
| Empty saved state    | `[No saved results yet.]`                        |
| Save confirmation    | `[Save this result?]`                            |
| Error state          | `[Something went wrong. Please try again.]`      |
| Restricted page      | `[Your account does not have access to this app.]` |

All button labels must use action verbs. No mixed-language strings in the UI.
