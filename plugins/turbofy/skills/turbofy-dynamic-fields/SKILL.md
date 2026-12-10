---
name: turbofy-dynamic-fields
description: "Write or debug Turbofy server-side data for blocks and pages: initial records, route-dependent content, translations, and localized links. Use for defaultConfig, defaultDynamicData, config, dynamicData, or other dynamic-field JavaScript. For React UI use turbofy-blocks."
---

# Turbofy Dynamic Fields

Dynamic fields compute config and data using server-side JavaScript and the `$$std` helpers. Use TypeScript for the surrounding app declarations; dynamic-field code itself is JavaScript.

## Where to edit

- Type defaults: `defaultConfig` and `defaultDynamicData` in `block-types/<Name>/record.ts`.
- Instance overrides: `config` and `dynamicData` on `appBuilder.block(...)` in the relevant page module.
- Use the app pull/edit/push workflow in `turbofy-apps`.

Use config for stable layout settings and links. Use dynamic data for public route-dependent initial content, then client hooks for subsequent interactions. UI strings belong in `localizations`; the platform supplies `config.copies` automatically.

## Evaluation contract

- `$$self` is the record that owns the field, as a snapshot. Another dynamic field on it is still its original source, not its computed result.
  - In a block type's `defaultConfig` and `defaultDynamicData`, `$$self` is the **block type** (`id`, `name`, `appId`, `defaultConfig`, `defaultDynamicData`). It has no page.
  - In a placed block's `config` and `dynamicData`, `$$self` is the **block**. The published app loads only some of its fields: `dynamicData` sees `id` and `buildingBlockTypeId`, `config` sees `id`, `position` and `buildingBlockTypeId`. The app preview and `data_get` load the whole block, so code that reads another field, such as `$$self.pageId`, works there and fails live. Look the field up with `$$std.getRecord("cmsbuildingblock", $$self.id, { dynamicArgs: { fields: ["pageId"], skipDynamicResolver: true } })`.
  - To reproduce the published app with `data_get`, pass the same `fields` in `dynamicArgs`, e.g. `fields: ["id", "buildingBlockTypeId", "dynamicData"]`.
  - Code that needs the page id belongs on the block, or the block passes it to the type default; see the [language switcher recipe](../turbofy-blocks/references/navigation.md#language-switcher--the-current-page-in-another-language).
- `$$args` contains request arguments such as `lang`, `params`, `slug`, and `searchParams`. It carries no page id.
- `$$std` provides record, translation, and link helpers. Calls are synchronous.
- Do not wrap `$$std` calls in `try`/`catch`. On a first pass the resolver throws a "Data access cache miss" signal to prefetch the data. Catching it makes the call fail for good. Check returned values for `null` instead.
- Return the last expression or use `return`. Return plain objects, arrays, scalars, or `null`; no functions, Dates, or browser objects.
- Syntax or runtime errors can appear as `null` data. Handle absent arguments explicitly.

## Writing `$$` from code

The names are `$$self`, `$$args` and `$$std`, with two dollar signs. `$self` is an undefined name, and the field then quietly evaluates to `null`.

When a script generates or rewrites dynamic-field code, never pass the code as the replacement **string** of JavaScript `replace`/`replaceAll`: `$$` in a replacement string means one `$`. Pass a function (`text.replace(old, () => code)`), use `split(old).join(code)`, or serialize with `JSON.stringify(code)`. The same applies to `sed` and `perl` replacements, where `$` has its own meaning. After any scripted edit, search the changed files for a single `$` before `self`, `args` or `std`.

Read [server data helper signatures](references/server-data.md) for fetching, filtering, pagination, translations, links, and reserved arguments. Use actual table ids from `schema.ts` or `table_list`.

## Private dynamic pages

Private pages (`authenticated`, `group`, or `user`) do not resolve route entities during SSR and do not automatically redirect to a 404 when an entity is missing. Explicitly configured server dynamic data can still run, but its `params` are raw URL values, not resolved record IDs. Do not pass those values to `getRecord` as if they were IDs.

Resolve IDs in React with `useParams()` from `@/navigation`, handle loading, resolution errors, and `notFound`, then fetch the record with client data hooks. See [navigation hooks and the private-page example](../turbofy-blocks/references/navigation.md). Do not wait for SSR `dynamicData` when the block only fetches on the client.

## Initial record example

For a public dynamic page with a configured record parameter, inside a block type's `defaultDynamicData` string:

```js
const productId = $$std.getDynamicArg("params.product");
if (!productId) return { product: null };
const product = $$std.getRecord("<product-table-id>", productId, {
  dynamicArgs: $$args,
});
({ product });
```

Use the route parameter name declared by the app. Pass `dynamicArgs: $$args` when fetching records whose nested dynamic fields need the same language or route context.

## Lists and filtering

`listRecords` returns one page; pass its returned `nextToken` as `cursor` to continue. Filtering that array only filters the fetched page. For complete server-side filtering/sorting use `queryRecords` on a table marked `@fts_searchable`, and handle its `error` result.

```js
const result = $$std.listRecords("<product-table-id>", {
  limit: 10,
  cursor: $$std.getDynamicArg("cursor"),
}, true);
({ products: result.items, nextToken: result.nextToken });
```

## Debugging

For unexpected `null`, verify the table id, argument names, and return shape. Temporarily return a constant to isolate evaluation errors, then restore the intended code. If nested evaluation is the problem, use `skipDynamicResolver` only when raw source is the desired input. Keep requested fields available when using `dynamicArgs.fields`.

When server dynamic data is configured, the React block must handle the initial `undefined` loading state and distinguish it from loaded-but-empty data. For client-only data, use the hooks' loading states. See `turbofy-blocks`.

After applying app data changes, follow [app preview verification](../turbofy-apps/SKILL.md#verify-your-work-in-app-preview). Check the rendered data on the affected routes and locales, including the relevant loading, empty, or error states; successful evaluation alone does not verify the page.
