# Hermes on Beam: the business's own agent

Part of the YEA docs. Written 2026-12-12. This is how every YEA project runs a Hermes agent: one Beam VM per agent, holding everything the agent needs, so it answers with every laptop and office machine switched off. When the chat panel is upgraded past the agent in the app, this is what it talks to.

**Status.** The machine, the wake-up path, the two-user split, the key broker, the outbox and the scheduled wake run in production for one agent since 2026-12-11. That agent serves a client team over Telegram, and before it moved it ran the same job from a container on an office Mac for four months. **Connecting the chat panel to it (section 6) and driving its schedules from the app (section 8) are not yet proven.** Build those from the spec and test harder.

`shared/agent-platform.md` owns where agents fit, `shared/chat.md` owns the panel, `admin/run/agents/` owns the screens and tables, `shared/roles.md` owns what the agent may do alone.

---

## 1. When to use it

The chat panel ships with the agent in the app: it runs on Vercel, needs only a model key and answers inside a request. Most businesses start there and many never need more.

Upgrade to Hermes on Beam when the business wants any of these:

- **Memory that lasts.** It remembers people, decisions and corrections across weeks, not only within one thread.
- **Its own schedules.** A weekly research sweep, a morning digest, a follow-up check, run by the agent that knows the context.
- **A workspace.** A repo it edits, tests and pushes. Files it keeps. Tools a serverless function can't hold: a browser, a CLI, a long build.
- **Turns that outlast a request.** Research or a code change that takes minutes, not seconds.
- **A channel outside the app.** Staff or a client team talk to the same agent on Telegram, Slack or email.

The upgrade changes where the agent runs. The panel, the anchor contract, the roles and the gates stay the same.

**Every Hermes agent in a YEA project runs this way.** Not on a laptop, not on an office Mac, not in a container on someone's desk. A Mac mini, where a business has one, does its own job (local models, a private slice of data, on-site work). The agent never depends on it.

---

## 2. The shape

```
Chat panel (app on Vercel)  --HTTPS + API key-->  agent VM, public port  -->  Hermes API server
Telegram, Slack, email      --webhook---------->  agent VM, public port  -->  Hermes gateway
The app's scheduler         --HTTPS------------>  agent VM, public port  -->  a Hermes run

On the VM:
  user gw     Hermes gateway and API server, channel tokens, outbox relay, keep-awake
  user agent  the model loop and its tools, the workspace (/workspace), reads the web
  root        the deploy key, loaded into an agent socket the agent user can use but not read
Keys:         Beam secrets, swapped in at Beam's egress proxy. The VM holds placeholders
```

**One VM per agent.** Everything the agent needs lives on it: the gateway, the model loop, the tools, the workspace, memory, sessions, scheduled jobs and the outbox. Nothing of the agent runs anywhere else. The app on Vercel holds the data and the screens; the VM holds the worker.

---

## 3. The machine

- **A Beam VM** in the business's own Beam workspace, named for the agent (`wexmoor-agent`). Ubuntu 24.04, shared tier.
- **Size:** 2 vCPU and 4 GiB runs the gateway plus a coding agent. The gateway alone runs in 1 GiB (about 480 MB idle). Keep the Beam defaults otherwise.
- **The VM's own disk** holds memory, sessions and the workspace. Snapshot it before any big change.
- **Pause when idle, wake on traffic.** Idle action `pause` after 15 minutes, auto-resume on URL access on. It pays for compute only while awake. Never keep it warm on a schedule, and never use `stop` as the idle action: waking from stop took 12 to 22 seconds, from pause under 2.
- **Built from files in the repo,** never by hand. `apps/agent/vm/` holds an idempotent provision script and the systemd units (`agent-gateway`, `agent-shim` if the loop is a separate process, `agent-relay`, `agent-keepawake`). Adding a tool means editing the script and rerunning it. Save the provisioned VM as a template: a new VM from a template answered in 13 seconds in our test.
- **systemd runs every service,** enabled, so a VM restart brings the agent back with no one logged in.

---

## 4. Waking up

- **Every way in is an HTTPS request to the VM's public port,** and that request is what wakes it. Channels use **webhook mode**, never polling: polling needs a process that is always awake, and a paused VM polls nothing.
- **Measured:** a Telegram message to a paused agent got its answer in about 13 seconds. Awake, 4 to 7 seconds.
- **Stay awake while working.** Beam's idle timer counts inbound traffic only, so a long turn can be paused mid-run. A keep-awake service hits the VM's own public URL every 4 minutes while any run is in flight, and stops when it ends.
- **A paused VM runs no cron.** Anything scheduled needs an outside wake (section 8).
- **The pause race.** A message that lands in the few seconds while the VM is pausing takes about twice as long. Rare. Accept it.
- **Check the request at the door.** Every public route checks a secret: the channel's webhook secret header, the API server key, the scheduler's secret. Port 7681 (Beam's terminal) is published on every VM and can't be removed; it refuses anyone without the traffic token. Never make it public.

---

## 5. Who holds what

### Two users

- **`gw`** runs the Hermes gateway and API server. It alone can read the channel tokens, the webhook secret and the API server key. Its home folder is closed (700) to everyone else.
- **`agent`** runs the model loop and its tools, and reads the open web all day.

**Why the split.** The agent reads email, pages and documents, and any of them can carry hostile instructions. A successful injection gets the agent user's powers: its workspace and its tools. It does not get the bot token, which would let it talk as the business to anyone. Some tokens can't be hidden behind the broker below (a Telegram token sits inside the API's URL path), so a separate user is the only wall.

### Keys

- **Model key, GitHub token, search and scrape keys:** Beam workspace secrets, each bound to its host. The VM sees a placeholder. Beam's egress proxy swaps the real value into the HTTPS header on the way out, for that host only. A placeholder copied off the VM is worthless.
- **What the broker can't carry:** anything that isn't a literal header value.
  - A key in a query string: a small relay run by `gw` on `127.0.0.1` adds the key. The agent calls the relay.
  - git over HTTPS (Basic auth is base64, which the broker can't rewrite): an SSH deploy key with write on one repo, owned by root and loaded into an agent socket the agent user can use but not read. To open pull requests, use a GitHub App.
- **The broker re-signs TLS with its own CA.** `beam vm exec` sets the CA variables, ssh sessions and systemd services don't. Put `NODE_EXTRA_CA_CERTS`, `SSL_CERT_FILE` and `REQUESTS_CA_BUNDLE` in the agent's env file, or Node tools fail with "self-signed certificate in certificate chain".
- **Model access:** API keys in the business's name (`shared/agent-platform.md` section 5, Model access). Never a personal subscription login on a hosted machine.
- **No database login on the VM.** Ever. The agent reaches the app's data through the app's tools (section 6).
- Hermes reads keys from its profile `.env`, not from the process environment. Write the placeholders there.

---

## 6. The chat panel upgrade

**Not yet proven.** This section is the contract. The first build proves it and sends back what broke.

### Picking it

The agent's record on Agents gets a runtime: `in_app` (the default) or `hermes_beam`. The panel looks and behaves the same either way, and streams the same events (`shared/chat.md` section 8). Switching runtime is an Owner setting.

### One turn

1. The browser posts to the app's chat route as always. The app checks the session, builds `page_context`, and writes the user's message to the thread.
2. The app posts the turn to the Hermes API server on the VM (`/api/sessions/{session}/chat/stream`), with the API server key from its own env. **One Hermes session per app thread:** the session id is the thread id.
3. Hermes streams its events back. The app maps them onto the panel's events (`text`, `tool_start`, `tool_end`, `approval`, `done`) and stores the reply in the thread.
4. The app's thread is the record. Hermes' copy is the agent's working memory.

### Waking and falling back

- **The panel says it's waking.** If the VM is paused, the panel shows "Waking Wexmoor's agent" with the seconds counting. Target under 15 seconds to the first word.
- **Never a silent hang.** If the VM hasn't answered in 45 seconds, the agent in the app answers instead and says so in one line, and the failure goes on the error backlog (`shared/agent-platform.md` section 7, quiet mode).
- **Long turns outlast the function.** Hold the stream just inside the function's time limit. Past that, the run keeps going on the VM (Hermes runs can be started and followed by id) and the reply lands in the thread when it ends. The panel shows "Still working" and picks it up.

### Access

The rule from `shared/agent-platform.md` section 2 holds: **the agent's access never goes above the signed-in user's role.**

- **The turn token.** For every turn it relays, the app signs a short-lived token naming the user, the organization, the thread and an expiry. Any call the agent makes back into the app's tools (`packages/tools`, the same list the panel uses) must carry it. The app runs each call as the lower of the user's role and the agent's role, through `can()`, row rules and `change_log`. Gated writes come back to the panel as `approval` events.
- **No turn token, no user.** Scheduled runs and channel messages run as the agent's own user (`runs_as_role`).
- **Channel identities map to users.** Each Telegram or Slack id the agent will talk to is linked to an app user, and that user's role applies. Anyone not on the list gets nothing.
- **UI events need the tool path.** `navigate`, `highlight` and `changed` come from app tools, so the agent can point at the page only when its tool calls go through the app.

**Not yet proven: carrying the turn token on Hermes' tool calls.** Until a build proves it, run context-only turns: the app sends `page_context` with the chips' records already read as that user, the agent answers from that plus its own memory, and any write comes back as a proposed action the app runs as the user. Prove the token path before the agent reads anything beyond the page.

---

## 7. Reaching people: the outbox

The agent never holds a channel token, so it can't message anyone directly. Replying in a chat someone else started is not outbound: the gateway carries that reply.

To start a message, the agent writes a file:

```
/workspace/.outbox/<name>.txt

To: telegram:<id>

The finished message.
```

A relay run by `gw` checks the outbox every minute while the VM is awake and:

- **sends only to an allowlist** of recipients. Anything else goes to `failed/`, unsent.
- **holds what needs a yes.** A held message moves to a queue outside the agent's reach, so it can't approve itself. A person approves or rejects it, and the agent reads the verdict.
- **enforces a daily cap** per recipient, an off-switch file, and sends the Owner a copy of every message after it goes out.
- **reports where each file landed:** `sent/`, `failed/` or `pending/`. The agent says "sent" only after it sees the file in `sent/`. Writing the file is not sending it.

This is the gate in code that `practices/running-agents.md` asks for. Every recipient outside the organization is held by default (`shared/roles.md` section 5, rule 8). The Owner can relax one named recipient (see Decided, below).

---

## 8. Scheduled work

- **A paused VM runs no cron.** In production, a weekly job got its own outside wake: a Beam schedule hits the VM's public port a few minutes before the job, so the VM is up when Hermes' cron fires.
- **For YEA, the app is the one schedule.** Rows on Agents > Schedules for a `hermes_beam` agent are run by `agents.scheduler`: it posts the job to the VM, which wakes it, and writes the result to `agent_runs`. The Owner sees and pauses every job in one place. **Not yet proven.**
- **Hermes cron on the VM is for housekeeping only,** such as the outbox relay. Those jobs only matter while the VM is awake anyway.

---

## 9. Rules that came from real failures

- **Kill timed-out runs on the VM.** Dropping the connection does not stop the run on the other end. The process that starts a run on the VM reaps it when it times out. An abandoned run once pushed a change 15 minutes after nobody was waiting for it.
- **One gateway per bot token.** Two gateways on one channel steal each other's updates. To move an agent, stop the old one first, then start the new one, then check the channel's webhook points at the new host.
- **One live copy of the agent's config and instructions.** They live on the VM. Mark every old copy as stale in writing. After a move, a second session edited the old copy of the model setting and nothing changed.
- **Monitors must not touch the VM.** Any ssh or exec session counts as activity and keeps it awake, and billing. Read state from the Beam API. Probe end to end only when it's already awake.
- **ssh to a paused VM hangs.** It doesn't wake it. Start it through the Beam API and retry until it's running: a start sent just before a pause lands does nothing.

More in `practices/traps.md`, Workers and hosting.

---

## 10. Watching it

- **The Agents card shows the VM:** paused or awake, the last turn, the last error, from the Beam API.
- **A separate monitor is the Owner's choice.** The panel's waking and fallback states already show a broken agent to whoever is using it. If you run a monitor, follow `practices/running-agents.md` (watch from outside, alert on transitions) and section 9 here (never touch the VM).

---

## 11. Cost and hand-over

- **It pays only while awake.** One summon costs a turn plus the 15-minute idle tail. A storage charge for the disk may apply. Check Beam's current pricing. Model cost is separate, and lands in `model_calls` from each run's reported cost, so the agent's monthly cap on Agents covers it.
- **Everything in the business's name from day one:** the Beam workspace, the secrets, the model account, the bot. Hand-over is a change of who drives (`shared/agent-platform.md` section 3).
- **Moving the agent between hosts:** copy memory, sessions, the workspace and any held messages; stop the old gateway; start the new one; point the channel webhook at it; send a real message. Keep the old host stopped, not deleted, for a week, and write down the rollback.

---

## 12. Acceptance criteria

1. With every machine at the business switched off, a message on the agent's channel gets an answer from a paused VM in under 20 seconds.
2. After 15 minutes with no traffic, the Beam API shows the VM paused.
3. A turn that runs 20 minutes finishes: the VM is not paused mid-run.
4. As the agent user, reading the bot token or the deploy key fails. `printenv` shows only placeholders for brokered keys.
5. A request to any public route without its secret gets a 401 or 403 and starts no run.
6. The agent writes an outbox file to a recipient not on the allowlist: it lands in `failed/` and nothing is sent. A held message stays held until a person approves it.
7. The agent says "sent" only for files in `sent/`.
8. Rebuilding the VM from `apps/agent/vm/` and the template gives a working agent with no manual step besides restoring its disk.
9. Panel (once section 6 is proven): with the VM paused, the panel shows the waking state and answers; with the VM down, the agent in the app answers within 45 seconds and the failure is on the backlog.
10. Panel (once the turn token is proven): a Contractor asks the Hermes agent about another Contractor's record and gets no data.

---

## Decided

- **One VM per agent** (2026-12-12). Separate keys, separate idle timers, and one agent's runaway job can't stall another. Never several agents on one VM.
- **The Owner can let the agent message one named outside recipient without a yes** (2026-12-12). Per recipient only (`agent_channels.outbound = send`), never as part of YOLO, always with a daily cap, a copy to the Owner after each send, and an off switch. Grant it after the agent has a track record of held messages approved unchanged. This is the one exception to `shared/roles.md` section 5, rule 8.

## Open questions

1. **How does the turn token ride on Hermes' tool calls?** Recommended: prove it on the first build with read-only tools, context-only turns until then.
