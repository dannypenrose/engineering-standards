# UI Consistency

> Authoritative standards for keeping the same thing looking and behaving the same way: within one application, and across every application in a monorepo.

## Purpose

People learn an interface once. When Share sits under the title on one page and at the bottom of the next, or search looks one way in one product and another way in its sibling, every page becomes a small puzzle and every app feels like a different company built it. Inconsistency is also how bugs hide: a pattern implemented five times is fixed in four.

This standard defines what must be consistent, where the single implementation lives, and how to check it. It is mandatory for all web frontends, and for every app in a monorepo that shares a UI package.

Related standards: [Code Sharing](/standards/development/code-sharing), [Notifications & Confirmations](/standards/governance/notifications-and-confirmations), [Global Search](/standards/governance/global-search), [Settings Pages](/standards/governance/settings-pages), [UI Text & Help](/standards/governance/ui-text-and-help), [Rich Text Editors](/standards/governance/rich-text-editors), [Accessibility Standards](/standards/governance/accessibility-standards).

## The Two Levels

| Level | Rule | Where the single implementation lives |
| ----- | ---- | ------------------------------------- |
| **Within an app** | A pattern that appears on more than one page is one component, used everywhere it appears | The app's shared components folder (e.g. `components/<app>/`) |
| **Across a monorepo** | A pattern that more than one app needs is one component in the shared UI package, configured per app | The shared package (e.g. `@scope/ui`, `@scope/search`) |

Before writing a UI pattern, ask the shared-first question: *could another page, or another app, show this?* If yes, it goes in the shared place first and the page uses it. Never copy a component between apps to change one detail; add a prop.

## App Shell

Every screen in an app sits inside one shell, built once and shared, so people always know where to look for the same things.

| Part | Rule |
| ---- | ---- |
| **Layout** | A sidebar for the main navigation and a top bar for global tools. The top bar holds search (⌘K / Ctrl K), notifications and the Settings cog (⌘, / Ctrl ,). The foot of the sidebar holds the theme switch and the collapse toggle. On desktop-sized screens the sidebar is always there, collapsible to icons; a hamburger menu is for small screens only. |
| **Theme** | Three choices: System, Light and Dark, with System the default. The chosen theme is applied before the first paint, so the page never flashes the wrong colours. System follows the operating system live, without a reload. Both themes meet the contrast rules in [Accessibility Standards](/standards/governance/accessibility-standards). |
| **Colours and spacing** | Colours, radius, fonts, shadows and spacing come only from the design tokens (one shared design package, consumed through its theme or CSS variables). No hex, rgb, hsl or oklch literal in app code, status colours included. An app's own character comes from its accent token, never a one-off colour. |
| **Page titles** | Every page has a unique, descriptive document title: `{Page} - {App}`, or `{App}` on the home page. A detail page uses the record's name (`Invoice INV-0001 - {App}`). Titles change on client-side navigation too. |
| **About** | The last Settings section shows the app's name and version, and on desktop a "Check for updates" action that reports errors. Support and bug reports can then name the exact build. |
| **App icon** | Every app has its own icon and favicon. An app that has none yet uses a monogram (its initial on its accent colour), never a placeholder or a framework's default icon. |

**Change the design in one place.** Never restyle one app on its own. A change to colours, spacing or a shell component goes into the shared design package or UI package, is released, and then reaches each app as a version bump, one app at a time.

## Navigation

The main navigation (the sidebar, or the top bar in a small app) lists the places where people do their work. It is the map of the app, so it follows the same rules in every app:

- **Group a long menu.** Past about eight items, put them under short section labels (one or two plain words: Bookkeeping, Reports). A flat list of twenty links makes people read every one to find the next.
- **Order by how work happens.** Overview first (a dashboard, the current period), then the everyday work, then reports, then the tools people use less often.
- **Groups of three to seven.** Never a group of one: fold it into a neighbour, or into the top group with no label.
- **Setup is not navigation.** Pages people visit once or rarely (lists of codes or categories, numbering, rates, lock dates, one-off imports, integrations) are Settings sections, opened from the cog. See [Settings Pages](/standards/governance/settings-pages).
- **Hidden items leave a tidy menu.** An item behind a feature flag or a permission declares it on the menu entry, and its group still reads well while it is hidden. A group left empty disappears with its label.
- **One menu definition.** The menu is one configuration passed to the shared sidebar component, which also feeds the search palette's "Jump to" list. No page adds its own links to the menu.
- **The current place is marked.** The active item carries `aria-current="page"`, including on child pages (an invoice highlights Sales).

## Page Anatomy

Every detail page (one record: an article, an event, a course, a project) follows the same order, top to bottom:

1. **Breadcrumb** back to the listing.
2. **Editor tools bar**: status and management actions (Edit, Publish, Archive, Delete), shown only to people who can use them. It is an affordance, never a security boundary; the API enforces permission.
3. **Header**: chips (type, status, audience), the title as the page's single `h1`, a one-line summary, then a row of details (date, author, reading time).
4. **Action row**: the last line of the header. See below.
5. **Body**: content, then related items.

### The action row

One component renders it (e.g. `DetailActions`), and every detail page uses it. The order is fixed:

1. The page's own primary action (Add to calendar, Visit website, Download).
2. **Share**.
3. **Pin / favourite**.
4. Onward links (My events, All bookings).

Rules:

- Share and Pin appear **nowhere else** on a detail page: not in the title row, not at the bottom, not as icon-only variants on some pages and buttons on others.
- Use the same button style for every item in the row. Do not mix icon-only and labelled buttons.
- Editor actions never go in the action row. They serve a different audience and live in the editor tools bar.
- Workflow controls that are the point of the page (an RSVP control, a booking button per session) stay where the content puts them; the action row is for the actions every page has.

### Listing pages and cards

- The create button sits in the listing's header, right-aligned, labelled with the noun ("New course", not "Create").
- Per-card actions are one compact component (edit, delete, a "more" menu), placed outside the card's link area. A button inside an anchor is invalid HTML and fires the navigation.

## Shared Behaviours

These must behave identically everywhere they appear. Each has one implementation.

| Behaviour | Standard |
| --------- | -------- |
| Toasts, confirm dialogs, inline alerts | [Notifications & Confirmations](/standards/governance/notifications-and-confirmations) |
| Destructive confirmation | Confirm dialog naming the consequence; type-to-confirm for permanent deletion only, never for reversible actions |
| Share | One Share menu (see below) |
| Global search | [Global Search](/standards/governance/global-search) |
| Comments, replies, descriptions, emoji and reactions | [Rich Text Editors](/standards/governance/rich-text-editors) |
| Empty states | Say what will appear and how to make it appear; never a blank area |
| Loading | Skeletons shaped like the content, not spinners in the middle of the page |
| Dates and times | One formatter per kind (date, date-time, range), in the user's time zone and always UK: `14/12/2026`, `Mon 14 Dec`, 24-hour `15:30`, weeks from Monday. No native date or time inputs (they follow the browser's language and show US dates); use the UK picker fields. See [Internationalization](/standards/development/internationalization), "House Rule: UK Dates and Times" |

### Sharing

A single **Share** button opens a menu. It never opens a third-party site directly.

- **Options**: Copy link (always works, confirms with a toast), the team's messaging tool (e.g. Microsoft Teams), and Email. Add a device share sheet only if product asks for it.
- **The link is the production URL**, never the sharer's own origin, so a link copied in development or staging still works for the recipient.
- **The pre-filled message** is the title, the date or time if the item has one (never cut), the product name, and as much summary as fits the target's limit, cut on a word with an ellipsis. Summaries passed in must be plain text, never stored HTML.
- **Third-party dialogs open in a centred popup**, keeping the person on the page, and fall back to an ordinary link in a new tab when the popup is blocked or the click is modified.
- **No third-party scripts** for share buttons, and nothing is recorded about who shares what.

## Cross-App Consistency in a Monorepo

- **Shared patterns live in shared packages.** The header, sidebar footer, search palette, share menu, confirm dialog and snackbar provider are package components. Apps pass configuration (their modules, icons, labels, colours), never fork the component.
- **Configuration, not copies.** When an app needs a variation, add an optional prop with a default that leaves every other app unchanged. Example: a logo blend mode that defaults to the old behaviour.
- **Brand through the theme, not the component.** Apps differ in logo, colour and name; spacing, radius, typography scale and interaction patterns stay the same.
- **A shared change reaches every app.** Before changing a shared component, list its consumers (`grep -rl` the export across `apps/`), type-check each, and say in the PR which apps it changes. A package change may not deploy anything by itself; note which apps need a deploy to pick it up.
- **Keep the props API stable.** Additive changes only, unless every consumer is updated in the same change.

## Checking Consistency

On every UI change:

- [ ] Does this pattern already exist in the app or a shared package? Use it.
- [ ] If it appears on more than one page, is it one component?
- [ ] Do detail pages follow the page anatomy, with actions in the action row only?
- [ ] Is the main navigation grouped and ordered by work, with setup pages in Settings rather than the menu?
- [ ] Is the screen inside the shared shell, with only token colours, both themes working and no flash on load?
- [ ] Does every page have a unique `{Page} - {App}` title, and does Settings end with the version?
- [ ] Does a shared-component change leave every other consumer working (type-check each app)?
- [ ] Are toasts, confirms, empty states and loading states the shared ones?
- [ ] UK English in copy; no em dashes.
- [ ] Every date and time reads the UK way (`14/12/2026`, 24-hour); no `type="date"`, `type="time"` or `type="datetime-local"` inputs and no date formatted with the default locale.

When reviewing, grep for the anti-patterns: a share or pin component imported outside the action row component's call sites, more than one implementation of the same menu, inline `window.confirm`, page-local date formatters that duplicate a shared one.
