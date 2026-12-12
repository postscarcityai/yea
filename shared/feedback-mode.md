# Feedback mode

The owner reads their own app, sees something wrong, and says so on the spot. Anyone signed in gets a **Comment** button bottom right on every public page and every admin screen. Open it, click the part of the page you mean, write one line, save. The comment is pinned to that spot, threaded, and listed in the admin with everything an agent needs to find the thing, fix it, and answer under the comment. Nobody has to ask "which page? which bit? on what screen?"

It is a standard part of every build, on from the first release. It is not a module and has no nav item of its own: it is a component mounted on both sides of the app, a **Feedback** list in the admin where the threads are worked, and a small command-line tool for agents.

Runs in production in three businesses' apps (site and admin), with a watcher that turns new comments into agent work.

---

## 1. Who sees it

- Only a browser with a live admin session. Every staff role can comment and reply. Customers and the public never see it, never load its code and never make a request for it.
- The admin session cookie is usually scoped to the admin path (`/admin`), so the public pages can't read it. The admin sets a second cookie that is **not a credential**: `<app>_admin=1`, path `/`, same lifetime as the session, set on any signed-in admin request and cleared on sign-out.
- The site checks that cookie first. No cookie, nothing happens: no request, no code, the page is the same static HTML. With it, the site calls `GET /admin/api/site/me` (same origin, so the real session cookie rides along). `200 {ok, name, role}` loads the button. `401` clears the hint cookie, so a forged or stale hint costs one request and is gone.
- The button's code is lazy-loaded only after `me` says yes, so public visitors pay zero bytes.
- This needs the site and the admin on one origin (the admin served at `/admin` on the business's own domain). Never a subdomain: the session cookie would not reach the site's requests.
- **Private pages a customer sees** (a proposal, a shared report, a portal page): only owners and admins get the button there, and the API refuses anyone else on those paths. A customer's view never has it.
- Admin screens mount the same gate in the admin layout, so a comment on a back-office screen works exactly like one on the site.

## 2. The button and the panel

- **Comment button bottom right**, a dark pill with a speech bubble and the word Comment. A small accent badge shows how many open threads exist on this page.
- On admin screens the chat button owns the corner (`shared/chat.md` section 2). The Comment button sits to its left (one CSS variable moves it), so the two never overlap.
- Open it: a compact panel opens above it (about 370px, full width minus 24px on phones) and **pin mode** turns on. Click the button again or press **Esc** to close. The draft is kept on close.
- Panel, top to bottom: the current path, a **Pick** toggle (off = use the page normally: links work, forms take input), what is pinned, the comment box with `@` mentions, Attach / paste / **Screenshot**, and **Save**. Below it, the open threads on this page.
- Saved threads show on the page as **numbered dots** on the part they are pinned to. A dot opens its thread.
- **Save** shows a spinner and "Saving…", stays disabled until the request returns, and is disabled while the box is empty. Cmd/Ctrl+Enter saves.

## 3. Picking

- While picking, the cursor is a crosshair. Hover outlines the element under the pointer (dashed accent, with a label tag above it). Click pins it. No pin means the whole page.
- **Clicks on the page are swallowed** while picking (pointerdown, mousedown and click, in the capture phase), so links, buttons and forms don't fire. Scrolling is never blocked.
- Outlines and dots follow their elements on scroll, resize and animation.
- **What counts as a part of the page.** Inline text bits (`span`, `strong`, `em`, `code`...) resolve to their nearest box. SVG internals resolve to their `svg`. Anything under 4px resolves to its parent. The panel itself (`data-fb-ui`) is never picked.
- **The key div, not its text.** On desktop, ↑ while hovering widens to the box around it: the nearest ancestor that is visibly bigger, skipping same-size wrappers. ↓ walks back. On touch there is no hover, so the pinned row has a **Wider** button that does the same.

## 4. Anchoring: finding the spot again

Pages change. A pin stored as one CSS selector breaks the first time someone edits a heading or adds a block above it. So a pin saves several ways to find its element, most stable first, and the page tries them in order.

| key | meaning |
|---|---|
| `section` | `id` (the section's `id`, `data-section` or `aria-labelledby`), `index` (its position on the page), `heading` (its first heading's text) |
| `selector` | the shortest CSS selector that matches exactly that element, at least three steps deep. Starts from the nearest unique `id`. Skips utility classes: they say how it looks, not what it is |
| `tag`, `text` | the element's tag and its visible words, up to 400 characters |
| `label`, `html`, `rect` | a human name (`Heading 1: Book a call`, `Image: Team at the whiteboard`, `Block: ...`), its outer HTML up to 1,200 characters, its box on the page when pinned |

Finding it again: the selector, if its words still read about the same; else the same tag with the closest words inside the same section (copy edited, or a block added above it); else a close match anywhere on the page; else the selector anyway; else the section; else the saved box. Keep these rules in one pure function with tests.

Give the admin's page heads, cards and tiles a `data-section`, so a pin on a back-office screen follows the block and never a table row's data.

## 5. Threads

- A thread is the first comment plus flat replies. Anyone who can comment can reply.
- **`@` mentions**: type `@` for a list of the team. A mention is stored with the comment (`mentions`) so notifications and filters can use it.
- **Screenshots**: Attach, paste (Cmd/Ctrl+V), or **Screenshot**, which asks the browser to share the tab and crops to the pinned part. Stored as files on the comment or reply.
- **Links**: `?c=<id>` on any page opens that thread on its own page. A link to the wrong page forwards to the right one. Every list row, notification and agent reply uses this link.
- **Edit and delete** your own comment until someone replies. After a reply it is part of the record.
- **Status**: `open`, `in_progress` (an agent's card is working it, with `card_id` set), `fixed` (or `resolved`), `wontfix`. Who may set it is in section 8.
- Every comment saves `context`: viewport (w, h, devicePixelRatio), scroll, theme, user agent, referrer, and `build` (the deployed commit, passed from the server at render), so the agent sees what the person saw.

## 6. The admin list

- A **Feedback** list in the admin (on the Board, or its own screen under Run). The nav item shows the open count as a badge.
- Tabs: **Open, In progress, Fixed, All**, each with its count. Filters: **Site / Admin** (from the path), page, person. All in the URL.
- One row per thread: who, first line, page and pinned part, status, card id if any, age, reply count.
- The record (a URL modal, `shared/design-system.md` section 4): the thread, a reply box, status actions, the card id, **Open on the page** (the `?c=` link), and the context. **Copy for agent** copies a plain-text brief.
- Every insert, edit, status change and delete goes through `change_log` with the person's name.

## 7. API

All routes live under the admin and answer JSON. The admin's sign-in middleware lets `/api/site/*` through so a signed-out call gets a `401`, not a redirect. Every write must come from the same origin (`403` otherwise).

- `GET /admin/api/site/me` → `200 {ok, name, role}` or `401` (and clears the hint cookie).
- `GET /admin/api/site/feedback?path=/pricing` → the threads on that path with their replies, pins and status.
- `POST /admin/api/site/feedback` with `{body, url, title, anchor, context, mentions}` → `{ok, id}`. `400` without a body or a parseable URL. Every field is cut to its length on the server; unknown fields are dropped.
- `POST /admin/api/site/feedback/replies/<id>` → a reply. `PATCH` / `DELETE /admin/api/site/feedback/<id>` → status, edit, delete, each checked against section 8.
- `POST` / `GET /admin/api/site/feedback/file/<id>` → screenshots, served only to signed-in staff.

## 8. Who may do what

| | comment, reply | set status | edit or delete | comment on private customer pages |
|---|---|---|---|---|
| Owner, Admin | yes | yes | own, until someone replies | yes |
| Staff | yes | yes, if the role has Edit on feedback | own, until someone replies | no |
| Contractor | the owner decides (default: no button) | no | own, until someone replies | no |
| Customer, public | no button, no code, no request | | | |

Checked by `can()` in the API on every call, with the pure rules (who may edit, who may close, which paths are private) in one tested file.

## 9. Data

```sql
create table feedback (
  id          serial primary key,
  tenant_id   int not null references tenants(id) on delete cascade,
  body        text not null,
  url         text not null,
  path        text not null,
  area        text generated always as (case when path like '/admin%' then 'admin' else 'site' end) stored,
  page_title  text,
  anchor      jsonb,
  context     jsonb not null default '{}',
  mentions    int[] not null default '{}',
  status      text not null default 'open' check (status in ('open', 'in_progress', 'fixed', 'wontfix')),
  card_id     text,
  created_by  int references users(id) on delete set null,
  resolved_by int references users(id) on delete set null,
  resolved_by_agent text,
  resolved_at timestamptz,
  resolution  text,
  edited_at   timestamptz,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now()
);
create table feedback_replies (
  id          serial primary key,
  tenant_id   int not null,
  feedback_id int not null references feedback(id) on delete cascade,
  author_id   int references users(id) on delete set null,  -- a person
  agent       text,                                         -- or an agent, by name
  body        text not null,
  mentions    int[] not null default '{}',
  edited_at   timestamptz,
  created_at  timestamptz not null default now(),
  check ((author_id is null) <> (agent is null))
);
create table feedback_files (
  id serial primary key, tenant_id int not null,
  feedback_id int not null references feedback(id) on delete cascade,
  reply_id int references feedback_replies(id) on delete cascade,  -- null: the first comment
  mime text not null, bytes int not null, width int, height int, data bytea not null,
  created_at timestamptz not null default now()
);
create index feedback_open on feedback (tenant_id, status, created_at desc);
create index feedback_path on feedback (tenant_id, path);
```

All three carry the row rule and the audit trigger (`shared/data-model.md`). Anchor kind for the chat: `feedback:<id>`.

## 10. Agents: the command-line contract

Agents work threads through a small CLI in the app's repo (`scripts/comments.mjs`, run as `pnpm comments`), reading the database URL from the local env file. Same verbs in every build, so one watcher and one worker brief fit every app.

| verb | what it does |
|---|---|
| `inbox` | JSON `{comments: [...]}`: threads from people that are `open` and have no `card_id`. Each has `id, path, area, body, author, created_at, section, label, images, replies, open` (the `?c=` link). The watcher reads only this. |
| `list [--all] [--area site\|admin]` | active threads by area and page, for a person reading in a terminal |
| `show <id>` | one thread as JSON: anchor, context (build), replies, screenshot links, `open` link |
| `track <card> <id> ...` | `in_progress` with that card id. Only threads still `open` change, so a fixed one is never pulled back |
| `ask <id> "<question>"` | a reply under the thread signed by the agent. Status unchanged. For when the ask is unclear: ask, don't guess |
| `close <id> "<what changed, commit>"` | `fixed` with the resolution AND the same note posted as an agent reply, so the person sees the answer where they asked |
| `reopen <id>` | back to `open`, only when the person asks |

Replies are signed `--agent <name>`, else the agent's own name from its environment. An agent reply has no person behind it (`author_id` null, `agent` set) and shows as "<name> · Agent".

Rules for the agent:

- Find the code from `path` (a public path maps to the site's pages, an `/admin/x` path to the admin's), then `anchor.section`, `selector`, `label` and `text`. `context.build` is the commit the person saw.
- Ship the fix the usual way, check it on the live page, and only then `close`. Never close something it hasn't seen live.
- Won't fix needs a reason, and the owner's yes when the comment came from the owner.
- Never delete threads people left. Delete only test rows it made.

## 11. The watcher

A small script on a schedule, no model in it, turns new comments into work:

1. Run `inbox`.
2. Group by page. One card per page on the Board (or the business's task tracker): title `Comment: <path>`, body with each thread's id, author, pinned part, words and `?c=` link, and the worker brief (find, fix, ship, verify live, `close` each thread, or `ask` and wait).
3. `track <card> <ids>`, so the next run doesn't card them again.

Dedup three ways: the database (inbox only returns `open` with no card), a small state file (a thread carded but not tracked goes back to the same card, never a second one), and an idempotency key on card creation. Silent on a normal run; errors go to the scheduler's log.

Threads created before the watcher was switched on are left for the owner to decide, not carded in one burst.

## 12. Loading without waking the database

Serverless Postgres bills every wake. Feedback mode must never keep the database up on its own.

- **No polling.** The layer reads threads when the panel opens, when a `?c=` link lands, and after a change. Nothing on a timer.
- **Public pages stay static.** A visitor without the hint cookie makes no request at all, so the site's caching is untouched.
- **The watcher rides on other wakes.** Schedule it often (every 15 minutes is fine), but before each query, read the database provider's own operations log (which does not wake anything): if the database went to sleep after the watcher's last query and has not started since, nobody has been in the app, so there can be no new comment, and the run skips. Query anyway once a day. If the log can't be read, query at most once an hour. Overnight, only the hourly run gets that far.

## 13. Acceptance criteria

1. A public visitor (no hint cookie) loads any page: no feedback request is made, the code is not downloaded, and the HTML is byte-identical with and without a forged hint.
2. An Owner signed in to the admin opens any public page and any admin screen: the Comment button shows bottom right within a second of load, and on admin screens it does not overlap the chat button.
3. The Owner signs out, then reloads a public page: no button.
4. With pin mode on, the Owner clicks a link: nothing navigates, the link's box is pinned.
5. On desktop, hovering a word inside a heading outlines the heading. ↑ outlines the block around it. On a phone, **Wider** does the same.
6. A saved comment shows as a numbered dot on its element. After the heading above it is reworded, the dot is still on the same element.
7. A staff member replies with an `@` mention and a pasted screenshot; the thread shows both. The author can no longer edit or delete the first comment.
8. `?c=<id>` on the wrong page forwards to the right page and opens the thread.
9. The admin list shows the thread under Open with the Site filter, the badge counts it, and **Open on the page** lands on it.
10. `inbox` returns the thread; `track` moves it to In progress with the card id; a second `inbox` no longer returns it.
11. `ask` adds an agent reply and leaves the status alone. `close` sets Fixed and the person sees the agent's reply in the thread on the page.
12. A customer signed in to the portal gets no button, and a `POST` from them is refused. A private customer page shows the button to an Owner but not to Staff.
13. A `POST` from another origin gets `403`. A signed-out call gets `401`.
14. Over a quiet hour with nobody signed in, the watcher makes no database query after its first.

## 14. Build split

- **Admin:** the three tables, the API, the hint cookie in middleware and sign-out, the gate in the admin layout, the Feedback list and record, `change_log`, and the CLI.
- **Site:** a gate component in the root layout (hint cookie, `me`, lazy load, server-passed build SHA). The layer itself (portal into `body`, styles scoped so the site's CSS can't touch it, highest z-index on the page) is one folder shared by the site and the admin. If they are separate repos, keep the folder byte-identical in both and check it in CI.
- Local dev: the site's `/admin` rewrite takes its target from an env var (`ADMIN_ORIGIN`), so both apps run side by side.
- **QA:** one script that drives a real browser through criteria 1 to 13 with throwaway users and deletes everything it made.

## 15. One record, many comments

One text box per record fails in two ways. A new thought overwrites the last one, and nobody can tell what landed. So every record the owner reviews (a video, a graphic, a site comment) takes many items, and each file version stays playable.

```sql
create table feedback_items (
  id serial primary key, tenant_id int not null,
  subject_kind text not null,  -- what kinds of record you review
  subject_id text not null,
  version_n int not null default 1,  -- the version it was raised on
  body text not null,
  status text not null default 'open',  -- open, shipped, fixed, not_quite, superseded
  follows_id int references feedback_items(id),  -- the item this one retries
  created_by int, resolution text, shipped_version_n int, shipped_at timestamptz,
  decided_by int, decided_at timestamptz, created_at timestamptz not null default now()
);
create table content_versions (
  id serial primary key, tenant_id int not null,
  subject_kind text not null, subject_id text not null, n int not null,
  video_url text, tg_url text, poster_url text, what_changed text not null default '',
  created_by text not null, created_at timestamptz not null default now(),
  unique (tenant_id, subject_kind, subject_id, n)
);
```

Both carry the row rule and the audit trigger. Check constraints hold the two rules below in the database: shipped needs a resolution and a version, fixed and not quite need a person.

**Who moves what.**

| Move | Who |
|---|---|
| Add an item | A person |
| Open to shipped, with what changed and the version | An agent |
| Shipped to fixed | A person |
| Shipped to not quite, with a note | A person |
| Open or shipped to superseded, by closing the record anyway | A person |

An agent can never set fixed. Not quite creates a new open item with `follows_id` set, so the chain reads as the story of that one ask.

**The record.** Top to bottom: **Did this land?** beside the player, with Fixed and Not quite on each shipped item. Open items and an add box, one thought each, saved without touching the verdict. **History**: versions newest first, each with its player, what changed, and the items raised on it with their outcome. Asking for changes needs at least one item. Closing the record with items waiting is allowed, with one line naming the count, and those items become superseded.

**The list.** One list across every kind, oldest first, filtered by **Needs you** (shipped), **Open** and **Done**. Each row opens its record in a modal. Older links land on the nearest filter.

**Files.** A new cut never overwrites an old one. Each file gets its own path, named by a hash of its content, and an upload that changes something makes a new version. A swap that shouldn't reopen a verdict still makes a version. One upload tool owns this, so no one-off script can lose a cut.

**Agent tools.** List what's open, ship one item with a version and a note, and name the items an upload answers. A read-only MCP tool lists items with counts by status.

**Moving from one box.** Import last, once the backlog is audited. Keep the old columns and their text for rollback, and stop writing to them. A "fixed" an agent wrote imports as shipped, so a person still checks it. Only a person's own imports as fixed. Today's file becomes version 1. Run it on a throwaway database branch first and match the counts.

**Acceptance.**

1. Three comments on one record save as three open items, and the verdict doesn't change.
2. An upload naming two of them makes version 2. Those two read shipped, and the third stays open.
3. Fixed on one and Not quite on the other: the second has a new open item following it.
4. Version 1 still plays in History after version 2 ships.
5. Running the same upload again makes no new version.
6. An agent tool can't move a fixed item, ship with no note, or ship into a version that doesn't exist. A direct write of fixed with no person named is refused by the database.
7. Closing a record with two items waiting shows "2", and both read superseded after.
8. The list's three filters hold the right rows, on desktop and at phone width.
