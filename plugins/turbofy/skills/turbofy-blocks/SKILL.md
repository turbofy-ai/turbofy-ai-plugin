---
name: turbofy-blocks
description: "Build or style Turbofy React blocks, shared utilities and state, client data interactions, record sharing and chat messages in private apps, or custom authentication and social-login UI. Uses hosted app sources and block validation. For page placement use turbofy-apps; for server data logic use turbofy-dynamic-fields."
---

# Turbofy Blocks

A block type has build metadata in `record.ts` and optional React runtime source beginning at `index.tsx`. Both live in the hosted session tree.

## Source workflow

For app-wide work:

1. `app_pull` materializes every block under `workspaces/<environment>/<workspaceId>/apps/<appId>/block-types/`.
2. Inspect and edit with shared `fs_*` tools.
3. Run `block_type_check` for each changed sourced block.
4. `app_push` dry-runs, then compiles and publishes changed block sources together with app declarations when called with `dryRun: false`. If it returns `status: "running"`, wait for the result with `app_push_status` before editing files again.

For app-scoped shared modules, use the full `app_pull` tree. For an isolated existing block without shared-module dependencies, `block_type_open` can stage just that block before the same `fs_*` and `block_type_check` loop. It may start dependency installation asynchronously; wait for the returned setup state before checking.

```text
block-types/<Name>/
  record.ts   # appBuilder.blockType declaration; not runtime code
  index.tsx   # optional entry; named export BuildingBlock
  helpers.ts  # optional sibling runtime source
```

Rules:

- A block type's `name` in `record.ts` must equal its directory name under `block-types/` and use only letters, digits, dot, dash or underscore (for example `ShiftSheetHero`). `app_push` finds the sources by that name and rejects other characters. Put display text such as a brand name in `localizations`, never in `name`.
- Do not import `record.ts` from runtime source.
- Runtime files may import siblings, platform modules, installed dependencies, and `@/shared/<Name>` exports. Do not import another block type or unrelated app declarations. See [shared utilities and state](references/shared-modules.md) for reusable code and Zustand stores.
- Runtime sources are `.ts`, `.tsx`, `.js`, `.jsx`, and `.json`. Stylesheets are forbidden; see [Styling](#styling--mandatory).
- A block type without `index.tsx`/`index.ts` is valid and sourceless.
- To use an npm package, install it in the app directory with `fs_exec` (`npm install <package>`) and wait for completion before validation; pulls preserve the user-owned `package.json`. `app_push` records the installed version of every package that block and shared-module sources import and publishes its preview bundle. A push that imports a package that is not installed fails before writing anything.
- Load packages with `import`, not `require()`. Do not choose a package that needs its own stylesheet to render correctly. If no alternative exists, stop and ask the user instead of importing its CSS.
- Never edit `.base/` or `app.base.json`.

## Styling — mandatory

Style blocks ONLY with Tailwind utility classes in `className`. Use inline `style={{ ... }}` only for values computed at runtime.

- NEVER create a `.css`, `.scss`, `.sass`, `.less`, or `.module.css` file in a block type or shared module.
- NEVER write a stylesheet import such as `import "./style.css"`, `import styles from "./x.module.css"`, or `import "some-package/dist/styles.css"`.
- NEVER inject CSS at runtime with a `<style>` element, `dangerouslySetInnerHTML`, `document.head.appendChild`, or a CSS-in-JS library.
- NEVER write class names that only a stylesheet could style, such as `className="hero"` or `className="sb"`. Every `className` must consist of Tailwind utilities.

To fix a block that has a stylesheet, a `<style>` element, or custom class names, rewrite every rule as Tailwind classes on the element it styles. Then delete the stylesheet, the `<style>` element, and the custom class names. Moving the same CSS into a `<style>` string, a template literal, a JS object, or a shared module is the same violation. Replace CSS custom properties such as `--ink` with arbitrary values (`text-[#242c25]`). Replace `@media` rules with `sm:`/`md:`/`max-sm:` variants.

Block CSS is global. Selectors such as `header`, `footer`, `h1`, or `.hero` leak into every other block on the page and the site. They also bypass the theme tokens and dark mode. Tailwind can express everything a block needs:

| Need                              | Tailwind                                                           |
| --------------------------------- | ------------------------------------------------------------------ |
| Exact brand color, size, or font  | Arbitrary values: `bg-[#0b0b0b]`, `text-[clamp(2rem,6vw,5rem)]`, `font-[Inter]` |
| Style descendants                 | Arbitrary variants: `[&_h3]:text-lg`, `[&>li]:py-2`                |
| Hover, open, state                | `hover:`, `group-hover:`, `open:`, `data-[state=open]:`, `aria-expanded:` |
| Responsive and dark mode          | `sm:`, `md:`, `lg:`, `dark:`                                       |
| Pseudo-elements                   | `before:content-['']`, `after:absolute`                            |
| Motion                            | `motion-safe:animate-pulse`, `transition-*`, `duration-*`          |
| Repeated class lists              | A constant or helper in the block, or a component in `@/shared/<Name>` |

## Runtime props

```ts
import type { PropsWithChildren } from "react";

export type IBuildingBlockProps<TConfig = unknown> = PropsWithChildren<{
  blockId: string;
  locale: string;
  config: TConfig;
  dynamicData?: Record<string, unknown>;
  searchParams: Record<string, string>;
  params: Record<string, string>;
  pageId: string;
  slug: string[];
}>;
```

- `locale` is the language source; do not infer it from the browser URL.
- User-visible strings come from `config.copies`.
- `dynamicData` is an optional server-rendered snapshot. When the block configures server dynamic data, handle `undefined` while it loads and an inner `null` as empty/not found. Blocks that only fetch on the client must use their hooks' loading states instead.
- For resolved route record IDs, use `useParams()` from `@/navigation`. Private dynamic pages do not supply SSR-resolved IDs in the `params` prop or automatically show a 404 for a missing entity. Handle resolution and missing records on the client.
- For live query-string state, including after shallow navigation, use `useSearchParams()` from `@/navigation`. It returns a plain string map.
- Read [navigation hooks](references/navigation.md) for signatures, loading/error/not-found handling, and a private-page example.

Example for a block with configured server dynamic data:

```tsx
import type { IBuildingBlockProps } from "@/lib/types";

interface IConfig {
  copies?: { title?: string; empty?: string };
}

export const BuildingBlock = ({
  config,
  dynamicData,
}: IBuildingBlockProps<IConfig>) => {
  if (dynamicData === undefined)
    return <div className="h-32 animate-pulse rounded-xl bg-muted" />;
  return (
    <section>
      <h2>{config.copies?.title}</h2>
    </section>
  );
};
```

## Config, data, and copies

Edit `record.ts` for type-level metadata:

- `defaultConfig`: static server-side config such as copies, links, and layout settings
- `defaultDynamicData`: route/query-dependent initial data
- `localizations`: flat copy dictionaries keyed by app locale

Page modules may add per-instance `config`, `dynamicData`, and `localizations` on `appBuilder.block(...)`.

The builder injects localized dictionaries into `config.copies`. Never recreate that wrapper or hardcode translated UI text in React. Add every copy key to every app locale; empty placeholders are allowed.

Use `turbofy-dynamic-fields` for `$$self`, `$$args`, and `$$std` syntax.

## Data access

Import client data helpers from `@/api`. Use table ids from `schema.ts`/`table_list`, never display names. Read [client data helper signatures](references/client-data.md) when implementing reads, mutations, search, uploads, or subscriptions.

| Surface                                                | Use                                                            |
| ------------------------------------------------------ | -------------------------------------------------------------- |
| `defaultConfig`                                        | Copies, static links, stable layout settings                   |
| `defaultDynamicData`                                   | SSR initial data; private-page route params are raw URL values |
| `useTypeQuery`, `useListTypes`, `useListTypesByParent` | Client reads and interaction                                   |
| mutation hooks                                         | Client creates, updates, and deletes                           |
| `useQueryTypes`, `useSearchTypes`                      | Structured filtering and full-text search on searchable tables |
| `useLinks`, `useTranslations`, `useFileDocuments`      | Client-side resolution after a fetch                           |
| `useUploadFile`                                        | Browser uploads                                                |
| `useWsSubscription`                                    | Server-side record changes delivered to authenticated clients  |
| `useWorkspaceMembers`, `shareRecord`, `sendMessage`    | People, record sharing, and chat messages; private apps only   |

For private dynamic pages, resolve IDs with `useParams()` before mounting the record-fetching component. For SPA dashboards, prefer client hooks and use config only for copies/links. For public SSR sites, use `dynamicData` for the first render and hooks for subsequent filtering, pagination, or mutation.

## Navigation — mandatory

- ALL navigation between pages in the same app MUST use `Link` or
  `navigate` imported from `@/navigation`.
- NEVER author an HTML `<a>` element for an internal app destination.
  `<a>` is permitted ONLY for external links.
- A destination is internal if it points to a page in this app, whether
  expressed as a relative path, an absolute URL, a localized URL, or a
  URL returned by `useLinks` or `$$std.batchLink`. An absolute URL does
  not make an app page external.
- Use `Link` for clickable internal links, including menus, breadcrumbs,
  cards, logos, and buttons styled as links. Use `navigate` for
  programmatic navigation from event handlers or effects.
- This rule also applies to shared components and UI primitives:
  do not bypass it with a component that renders a raw anchor.
  When using an `asChild` composition for internal navigation, supply
  `Link` as the child.
- Resolving a URL does not perform navigation. Pass internal URLs
  resolved by `useLinks` or `$$std.batchLink` to `Link` or `navigate`,
  NEVER to `<a href={...}>`.
- Resolve localized links with client `useLinks` or server
  `$$std.batchLink`; do not concatenate locale paths.
- A language switcher links the current page in another language.
  Slugs differ per language, so swapping the locale segment leads to
  a 404. `useLinks` cannot do it, because it only resolves in the
  active language. Follow the
  [language switcher recipe](references/navigation.md#language-switcher--the-current-page-in-another-language),
  which resolves the links on the server with `$$std.batchLink`.
- Import `Link`, `navigate`, `useParams`, and `useSearchParams` from `@/navigation`. The hooks work in preview and published apps; see [navigation hooks](references/navigation.md).
- Query-only navigation such as
  `navigate("?q=shoes", { shallow: true, replace: true })`
  keeps the current pathname. Do not use `shallow: true` when
  navigating to a different page or dynamic entity.
- Do not read or write `window.location` directly.

## Authentication

In a private app, `useCurrentUser()` from `@/lib/auth` returns the workspace member who has it open; build no login there. For public apps, use `@/lib/auth` for app sessions, including `useCurrentUser`, password forms, recovery, and `signInWithSocialProvider`. Read [auth helper usage](references/auth.md) for signatures, result handling, and preview/published callbacks. Configure access and provider prerequisites with `turbofy-apps`.

## UI components — mandatory

Interactive controls MUST use the shadcn/ui components already provided at `@/components/ui`. Import them from that path. Do not install a second copy, and do not restyle a native control to imitate one.

A native interactive element is allowed only when `@/components/ui` has no component for that control. Look in that directory before writing `<select>`, `<button>`, `<input>`, `<textarea>`, or a hand-rolled menu.

Option dropdowns MUST use `Select` from `@/components/ui/select`. NEVER use `<select>`, `<option>`, or `NativeSelect` from `@/components/ui/native-select`. `NativeSelect` opens the operating-system menu.

```tsx
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

<Select value={status} onValueChange={setStatus}>
  <SelectTrigger>
    <SelectValue placeholder={config.copies?.statusPlaceholder} />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="open">{config.copies?.statusOpen}</SelectItem>
    <SelectItem value="closed">{config.copies?.statusClosed}</SelectItem>
  </SelectContent>
</Select>
```

Action menus MUST use `DropdownMenu` from `@/components/ui/dropdown-menu`.

Use the matching shadcn component when it exists, including `Button`, `Input`, `Textarea`, `Checkbox`, `Switch`, `RadioGroup`, `Label`, `Dialog`, `Tabs`, `Popover`, and `Combobox`.

## UI requirements

- Use semantic HTML and a correct heading hierarchy.
- Use Tailwind theme tokens (`bg-background`, `text-foreground`, `text-muted-foreground`, `border-border`, `bg-primary`) and support dark mode.
- Interactive controls follow the shadcn rule above. Icons come from `lucide-react`.
- Make layouts responsive; use a centered max-width container and intentional spacing.
- Provide copy-driven loading, empty, and error states. Skeletons should approximate the final footprint.
- Keep visible focus states and label icon-only controls with `aria-label`.
- Use short, non-essential motion with `motion-safe:`; avoid mount animations in the iframe.
- Render only product UI, not implementation notes or design commentary.

## Validation checklist

1. `BuildingBlock` is a named export.
2. TypeScript and imports are clean.
3. Copy keys exist for every locale.
4. Data calls use table ids and handle loading/empty/error states. For private dynamic pages, also verify a valid entity, a missing entity, resolution errors, and navigation between entities.
5. Inspect interactive controls before publishing. Every option dropdown uses `Select` from `@/components/ui/select`, and every action menu uses `DropdownMenu`. `<select>`, `<option>`, and `NativeSelect` are violations. Every other control uses its `@/components/ui` component when one exists.
6. Inspect navigation in changed blocks and shared components before
   publishing. Every internal destination MUST use `Link` or `navigate`
   from `@/navigation`. Inspect every authored `<a>` and every component
   that renders an anchor: each must point to an explicitly external
   destination. Trace variable URLs to their source; do not assume they
   are external. Fix violations before running `app_push`.
7. Inspect styling before publishing. Changed block and shared-module directories contain no stylesheet files, no source imports a stylesheet, and no source renders `<style>` or injects CSS. Every `className` consists of Tailwind utilities. Any violation blocks `app_push`; rewrite it in Tailwind.
8. `block_type_check` passes before `app_push`; inspect block and shared-module failures in both dry-run and apply results.
9. After applying changes, follow [app preview verification](../turbofy-apps/SKILL.md#verify-your-work-in-app-preview): inspect a fresh screenshot of the loaded UI and exercise the changed interactions. Verify related blocks together when they consume shared state, and test the auth flow in the intended environment.

## See also

- `turbofy-apps` — app tree, page placement, block records, localization, auth
- `turbofy-dynamic-fields` — server-side config/data runtime
- `turbofy-platform` — schema, records, and file uploads
- `turbofy-chatbot` — Thread/Message, flow, and WebSocket chat recipe
