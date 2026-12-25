# Client data helpers

Import these helpers from `@/api`. Supply table ids from the app schema, not table names.

| Read | Signature |
|---|---|
| One record | `useTypeQuery(tableId, recordId)` |
| List | `useListTypes(tableId, options?)` |
| Children | `useListTypesByParent(tableId, parentTableId, parentRecordId, options?)` |
| Structured query | `useQueryTypes(tableId, { where?, orderBy?, order?, limit?, offset?, dynamicArgs? })` |
| Text search | `useSearchTypes(tableId, query, fields, { limit?, dynamicArgs? }?)` |

The first three expose `data`, `isLoading`, `isFetching`, `error`, and `refetch()`. List `data` is the accumulated record array, not `{ items }`. Before the first page arrives, and while a required id is empty, `data` is `null`, not `undefined`: write `const items = query.data ?? []`, never `const { data: items = [] } = …`, whose default does not apply to `null` and crashes on spread or `.map`. Lists also expose `hasNextPage`, `isFetchingNextPage`, and `fetchNextPage()`. `refetch` and `fetchNextPage` return `void`; consume updates from the hook rather than awaiting a result.

List options include `limit`, `sortOrder`, and `sortRange` on the table's sort key. They do not accept arbitrary field filters. For filtering across records, use `useQueryTypes` on a table with `@fts_searchable`; filtering one fetched page only filters that page.

`useQueryTypes` and `useSearchTypes` expose `isPending`, `error`, and `data: { items, total, error? } | null`. Inspect both the hook error and `data.error`. Do not interpret a missing search index as an empty result. Use an explicit localized search field such as `title.en` when language matters.

For a record selected by a dynamic route, first resolve its ID with `useParams()` from `@/navigation`. Mount a child that calls `useTypeQuery` only once the ID exists; this hook takes a required string ID and has no `enabled` option. See [navigation hooks](navigation.md) for a complete example.

## Mutations

```tsx
const { mutateAsync: createRecord, isPending, error } = useCreateType({
  ofType: config.tableId,
});
const record = await createRecord({ fields: { title: input } });
```

`useUpdateType({ ofType })` accepts `{ id, fields }`; `useDeleteType({ ofType })` accepts `{ id }`. Catch mutation failures and preserve user input when a write fails. Query/list hooks react to mutations made through these helpers.

For an imperative read outside React, use `getType`, `listTypes`, `listTypesByParent`, `queryTypes`, or `searchTypes`. Imperative lists return `{ items, nextToken }`; this differs from the list hooks' `data` shape. Consult the project's typings for optional parameters.

## Cloud functions

`callFunction<T>(name, input?, { warmup? }?)` calls a cloud function that declares `callable` and resolves with what it returns; it rejects when the function refuses the call or fails. Call it with `{ warmup: true }` when the page loads so the first real call skips the cold start. Loaded data refreshes after each call. Declaring and writing the function is covered in `turbofy-flows`.

## Server updates

Flow and other server writes need a WebSocket subscription when the UI should update immediately:

```tsx
useWsSubscription(
  { ofType: config.tableId, operations: ["INSERT", "UPDATE", "DELETE"] },
  () => refetch(),
);
```

Events expose `operation` and `record`. Delivery goes to any visitor with read access to the record: a signed-in user, or, on a deployed app, a signed-out visitor's guest identity for records it owns (see "Signed-out visitors (guests)" in `turbofy-platform`). Reconcile the event into state or refetch the relevant list. The subscription alone does not rerender your component.

Signed-out writes on a deployed app run as the visitor's guest: records created on `@public_create` tables belong to that guest, and list/get return only what the guest may read. No extra code is needed; `useCurrentUser()` stays `null` for guests.

## Private apps: people, sharing, and messages

These helpers work in private apps, where people use their Turbofy account. In public apps, listing members and sending messages fail. They need a current `@turbofy-ai/app-runtime`; if the types are missing, update that dependency in the app directory.

### Workspace members

`useWorkspaceMembers()` → `{ members, isLoading, error }`. Each member has `userId`, `name`, `email`, `picture?`, and `presence` (`"active"`, `"away"`, or `"offline"`), which stays up to date. `listWorkspaceMembers()` reads them once. Store the `userId` in records, for example as the assignee; it equals `sub` of `useCurrentUser()`. Do not create a table that copies the members.

### Sharing a record

Use this with `@confidential` tables, where a record is otherwise visible only to its owner. In ordinary tables everyone already has access.

```tsx
import { getRecordShares, shareRecord, unshareRecord } from "@/api";

await shareRecord(config.tableId, noteId, { with: member.userId, access: "editor" });
await shareRecord(config.tableId, noteId, { with: "members", access: "viewer" });
const shares = await getRecordShares(config.tableId, noteId);
await unshareRecord(config.tableId, noteId, member.userId);
```

- Access: `viewer` reads, `editor` also updates, `full` also deletes and shares. Sharing again replaces the person's access.
- `"members"` stands for everyone in the workspace.
- Only the owner and people with `full` access can share or read the shares. Everyone can remove themselves.
- Records of a table with `@parent_access` follow their parent; share the parent instead.

### Sending a chat message

`sendMessage` writes to people or a channel. The message arrives in their Turbofy Inbox in the current user's name, marked "via" and the app's name.

```tsx
import { sendMessage } from "@/api";

const assignTask = async (task: ITask, assigneeId: string) => {
  await updateTask({ id: task.id, fields: { assigneeId } });
  await sendMessage({
    people: assigneeId,
    text: `<@${assigneeId}> ${config.copies.assigned}: ${task.title}`,
  });
};
```

- Pass either `people` (a user id or email, or several, who then share one conversation) or `channel` (name or id of a channel the current user can open). It resolves with `{ messageId }`.
- `text` is plain text of up to 4,000 characters. `<@userId>` mentions a member.
- Call it from an event handler for something the user did, after the write it reports has succeeded. NEVER call it while rendering, in an effect, or in a subscription callback: it would send again on every load and for every person who has the app open.
- Make it clear in the UI that a message goes out, and skip it when people would message only themselves, such as assigning a task to oneself.
- An app can send 20 messages per minute. Catch errors, and don't undo the user's change because a message failed.
- Messages sent while you test in the preview are real. Don't trigger them without the user's consent.

## Links, translations, and files

- `useLinks([{ pageId, path }])` resolves localized page links; read its `result` array in input order.
- `useTranslations` resolves data translations after a fetch. Ordinary UI strings belong in `config.copies`.
- `useFileDocuments` resolves file records after a fetch.
- `useUploadFile()` provides `mutateAsync({ file, key, accessControl?, meta? })` for a browser `File`. Use the returned file document for subsequent data writes.
