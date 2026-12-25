---
name: turbofy-chatbot
description: "Build a Turbofy chatbot using Thread/Message tables, a reply flow, and a React chat block. Covers streaming replies, conversation ownership for signed-in users and signed-out visitors (guests), and live updates through the hosted MCP."
---

# Turbofy Chatbot

Turbofy chat is assembled from ordinary platform primitives:

| Piece | Implementation |
|---|---|
| Storage | Workspace `Thread` and `Message` tables |
| Reply logic | A flow triggered by user Message INSERT |
| UI | A block that creates Message records and subscribes to changes |

There is no chat endpoint or chatbot SDK. Sending means creating a Message record; receiving means observing the assistant record written by the flow.

## Message flow

```text
Chat block                  Workspace data                    Flow
useCreateType ── INSERT ──> Message(role=user) ─────────────> table trigger
                                                                  │ history
                                                                  │ genericAI
useWsSubscription <─────── Message(role=assistant) <──────── create/update
```

Workspace record changes are published to authorized WebSocket subscribers automatically; this pattern does not need a `notifyWebSocket` step.

## Who can chat

Decide this first; it changes the schema and the page, not the flow.

| Mode | Page | Tables | Ownership |
|---|---|---|---|
| Signed-in users | `authenticated` (or `user`/`group`) | default access | the app user's sub |
| Signed-out visitors too | `public` | `@public_create` on Thread and Message, **no** `@public_read` | a platform guest per browser |

A signed-out visitor of a deployed app automatically gets a **guest identity**: the first write or live-update subscription creates it, and the app keeps it in an httpOnly cookie for 30 days (renewed while used). The block needs no code for this. A guest owns what it creates, can read and update only its own records, and receives WebSocket updates for them, exactly like a signed-in user. When the visitor signs up or logs in, everything the guest owns moves to the account automatically, so the conversation continues.

Never add `@public_read` to chat tables to make a no-login chat work: it makes every conversation readable by everyone. `@public_create` alone keeps each visitor's chat private.

In a private app, every workspace member can read all threads of these tables. Do not use `@confidential` to change that: the reply flow could not read or write the messages. Tell the user about this when conversations should stay personal. For chat between people, use the Turbofy Inbox instead of building one.

Guest limits: at most 1,000 records per guest (each message counts), new guests are rate-limited per IP, and guest records are not deleted automatically. Guests work on the **deployed** app; the editor preview writes signed-out data as the console, so verify a no-login chat on the deployed app.

## Schema

Use `workspace_pull`, edit `workspaces/<environment>/<workspaceId>/schema.ts`, and apply with `workspace_push` after a dry run:

```ts
const RoleEnum = builder.enumType("Role", ["user", "assistant"]);

const ThreadTable = builder.table(
  "Thread",
  { title: builder.fields.string() },
  // Signed-out visitors too: let guests create (and so own) threads
  { directives: ["@public_create"] },
);

const MessageTable = builder.table(
  "Message",
  {
    content: builder.fields.string(),
    role: builder.fields.enum(RoleEnum),
    isComplete: builder.fields.boolean(),
  },
  { firstParent: ThreadTable, directives: ["@public_create"] },
);
```

Omit `directives: ["@public_create"]` for a signed-in-only chat. Add both tables and the enum to `builder.build(...)`. The parent creates a `threadId` relationship field. Confirm emitted ids and field names in `schema.ts` or with `table_list`; flows and hooks use table ids, not names.

Ownership comes from the record owner (`pbac0sub`), set automatically on create; no user-id field is needed. For a signed-in-only chat you may additionally make the user table the Thread's parent (the user's record id matches `user.sub` from `useCurrentUser()`). Do not do that when guests can chat: a guest has no user record.

## Streaming reply flow

Call `flow_init`, then edit the generated `flows/<flowId>/flow.ts` and push it with `flow_push` dry-run/apply. The safe streaming sequence is:

1. Load recent history.
2. Create an empty assistant draft.
3. Run `genericAI` with `operation: "streamText"`.
4. Update the same draft after every accumulated chunk and final result.

```ts
import { flowBuilder } from "@turbofy-ai/app-runtime/dsl";

export const flow = flowBuilder.buildFlow({
  name: "Chatbot reply",
  triggers: {
    onUserMessage: flowBuilder.trigger.tableDataChange({
      tableId: "<message-table-id>",
      operation: "INSERT",
      condition: "state.role === 'user' && !!state.threadId",
    }),
  },
  steps: [
    flowBuilder.step.listTypeByParent("getHistory", {
      params: {
        ofType: "<message-table-id>",
        parentType: "<thread-table-id>",
        parentKey: "FIRST",
        parentId: flowBuilder.js("state.onUserMessage.threadId"),
        sortOrder: "DESC",
        limit: 30,
      },
    }),
    flowBuilder.step.createType("createDraft", {
      params: {
        ofType: "<message-table-id>",
        fields: flowBuilder.js(
          "({ threadId: state.onUserMessage.threadId, role: 'assistant', content: '', isComplete: false })",
        ),
        dynamicArgs: flowBuilder.js(
          "({ ownerSub: state.onUserMessage.pbac0sub })",
        ),
      },
    }),
    flowBuilder.step.genericAI("generateReply", {
      params: {
        operation: "streamText",
        apiKey: flowBuilder.secret("<secret-record-id>"),
        model: { provider: "openai", model: "gpt-4o" },
        system: "You are a helpful assistant.",
        tools: {},
        messages: flowBuilder.js(
          "state.getHistory.items.map((m) => ({ role: m.role, content: m.content })).reverse()",
        ),
      },
    }),
    flowBuilder.step.updateType("updateDraft", {
      params: {
        id: flowBuilder.js("state.createDraft.id"),
        ofType: "<message-table-id>",
        fields: flowBuilder.js(
          "({ content: state.generateReply.type === 'streamChunk' ? state.generateReply.value : (state.generateReply.type === 'streamResult' ? state.generateReply.value.text : 'Sorry — something went wrong.'), isComplete: state.generateReply.type === 'streamResult' || state.generateReply.type === 'error' })",
        ),
      },
    }),
  ],
});
```

The trigger condition is mandatory: the flow writes to the table that triggers it. Its assistant records must not match the user-message condition. Push validation warns about the guarded self-retrigger; verify that the condition actually terminates it.

Stream chunks contain the accumulated reply, not deltas. The update step overwrites `content` and marks the final result complete. Store provider keys as workspace secrets and reference their record ids with `flowBuilder.secret(...)`.

The trigger payload includes `pbac0sub` from the user message. Forward it as `dynamicArgs.ownerSub` when creating the assistant draft so the reply belongs to the same end user. This gives the reply the same owner as the incoming message, so the user can read it and receive its updates. It works unchanged for guests: their `pbac0sub` is `guest#<id>`, so the reply belongs to that visitor and moves with the conversation when they sign up. Never derive the owner from a field the client sent.

## Chat block

Pull the app, then edit `block-types/Chat/record.ts` and `index.tsx` through `fs_*`. Keep table ids in `defaultConfig` and UI strings in `localizations`; run `block_type_check` and publish through `app_push`.

The component needs:

- `useCreateType` to lazily create a Thread and add user Messages
- `useListTypes` on the Thread table to find the visitor's existing threads (the list contains only their own), so a reload continues the conversation
- `useListTypesByParent` to load the selected Thread's Messages
- `useWsSubscription` for Message `INSERT`/`UPDATE`, followed by `refetch()` or direct event reconciliation
- loading, empty, error, sending, and streaming states from `config.copies`
- Markdown rendering for assistant output; keep user input as plain text

```tsx
const { mutateAsync: createMessage } = useCreateType({ ofType: config.messageTableId });
const messagesQuery = useListTypesByParent(
  config.messageTableId,
  config.threadTableId,
  threadId ?? "",
);
// data is null while loading and before a thread exists; a destructuring default (= []) does not catch null
const messages = messagesQuery.data ?? [];
// with no thread yet the parent id is empty and the request fails: only show messagesQuery.error once threadId is set

useWsSubscription(
  { ofType: config.messageTableId, operations: ["INSERT", "UPDATE"] },
  (event) => {
    const record = event.record as { threadId?: string };
    if (threadId && record.threadId === threadId) messagesQuery.refetch();
  },
);
```

Sort messages chronologically for display. Show a typing indicator after the user message and while the assistant draft has `isComplete === false`. If animating streamed text, honor reduced-motion preferences and avoid replaying completed messages.

WebSocket delivery goes to whoever may read the record: the signed-in owner, or the guest that owns it. For a signed-in-only chat, place it on a protected page. For a no-login chat, use a public page with the `@public_create` tables above; do not gate the block on `useCurrentUser()`, which is `null` for guests. Do not keep thread ids in `localStorage` as the source of truth; list the visitor's threads instead, since ownership, not the id, decides access.

## Checklist

- Schema declarations retain existing ids and include Thread, Message, and Role in `builder.build(...)`.
- No-login chat: Thread and Message have `@public_create` and never `@public_read`; the page is `public`.
- Flow trigger accepts only user messages and references exact table ids.
- History is limited, fetched newest-first, then reversed for the model.
- AI credentials use `secret(...)`; no values are committed to source.
- Assistant creation forwards `pbac0sub` through `dynamicArgs.ownerSub`.
- `streamText` updates one assistant draft; chunks are treated as accumulated text.
- The block subscribes to server writes and handles access-controlled WebSocket delivery.
- `workspace_push`, `flow_push`, and `app_push` are dry-run before apply.
- After applying app changes, follow [app preview verification](../turbofy-apps/SKILL.md#verify-your-work-in-app-preview): inspect the loaded chat UI and, when test messages are within the authorized scope, verify sending, streaming, and conversation access with an app-user session.
- No-login chat: verify on the deployed app in two separate browsers (or one normal and one private window; windows of the same browser profile share the guest cookie and are the same visitor) that each visitor sees only their own conversation and receives streamed replies; the editor preview does not act as a guest.

## See also

- `turbofy-platform` — schema DSL, table ids, secrets
- `turbofy-flows` — full flow DSL and validation
- `turbofy-blocks` — React hooks, copies, and UI rules
- `turbofy-apps` — app tree, page visibility, and auth
