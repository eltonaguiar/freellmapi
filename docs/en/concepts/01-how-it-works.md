# How FreeLLMAPI works (for a new user)

Read this after [Install & deploy](../install/01-install.md). It explains what a provider
address is, how one request gets a model, and what a new install can do before you add a
key. Words in **bold** are explained where they first appear.

## 1. Provider API base URL: cloud and local

FreeLLMAPI does not run AI models itself. It sends each request to a
**provider**: a server that runs models and speaks the OpenAI API format.

A **provider API base URL** is the address of that server. FreeLLMAPI adds
`/chat/completions` to the end, so give the part that comes before it. For
OpenAI-compatible servers that part ends in `/v1`.

You have two kinds of provider:

| Kind | What it is | Who pays | Example base URL |
| --- | --- | --- | --- |
| **Cloud provider** | A company's server, reached over the internet | The company's free tier, or your paid credit | `https://ollama.com/v1` (Ollama Cloud), `https://api.groq.com/openai/v1` |
| **Local model** | A server program that you run, on your machine or your network | Nobody per token: your own electricity and hardware | `http://localhost:11434/v1` |

Common local servers, and the base URL to give each one:

| Program | Default address | Base URL to give FreeLLMAPI |
| --- | --- | --- |
| Ollama (local) | port 11434 | `http://localhost:11434/v1` |
| Ollama (local), FreeLLMAPI in Docker | port 11434 on your host | `http://host.docker.internal:11434/v1` |
| LM Studio | port 1234 | `http://localhost:1234/v1` |
| llama.cpp server | your choice | `http://localhost:<port>/v1` |

Two rules. **`localhost` means "this machine"**, so inside a Docker container it is the
container, not your computer: the bundled compose file maps `host.docker.internal` to your
host. And **cloud or local, the shape is the same** — only the host name differs.

### When a custom provider needs an API key

Add a local server with **Keys → Add key → Custom (OpenAI-compatible)**, and
give it a base URL. The API key field is optional there:

| Situation | Give an API key? |
| --- | --- |
| Local server that accepts any client (default Ollama, LM Studio) | No. Leave the field empty. FreeLLMAPI stores a keyless row and sends no `Authorization` header. |
| Local server started with an auth token of its own | Yes. Give that token. |
| Cloud relay, or any endpoint that checks a token | Yes. |

A keyless endpoint counts as configured. A key added later to the same base URL
updates that row instead of making a second one.

**Ollama Cloud is not a local server.** If you keep an Ollama Cloud paid account, add
that provider with base URL `https://ollama.com/v1` and its API key. For that
provider, using the free Ollama layer is optional, and you can label that fact for
FreeLLMAPI only. This is not an Ollama change.

A custom provider is any OpenAI-compatible server you choose. A keyless local server
uses an empty key and sends no `Authorization` header; the rest is the same as any
other provider: FreeLLMAPI reads its available models and their capabilities,
then dispatches to them like any other entry.

## 2. Cloud models and local models

A **cloud model** runs on a company server. It is often large and fast, and it
may have a free tier with a request or token limit. Each provider sets its own
limit, and FreeLLMAPI tracks it per model.

A **local model** runs on hardware that you own, so nobody bills you per token.

When you enable a local provider, you get:

| You get | You accept |
| --- | --- |
| No per-token charge from that provider | Slower answers on most machines |
| Full privacy: the prompt never leaves your network | Smaller models, with less knowledge |
| No quota and no rate limit from a company | Your own machine must stay on |
| A last resort when every cloud key is used up | Load on your CPU or GPU while it answers |

When a provider answers `429`, it benches that key. A per-minute limit benches
the key for 90 seconds. A repeated or quota limit climbs a ladder: 2 minutes,
10 minutes, 1 hour, then 24 hours. A local endpoint is capped at 5 seconds,
because it protects no shared quota and is often your only route to that model.

## 3. How a request gets a model

Send `model: "auto"`, or send no model at all. The gateway then reads the
**fallback chain**.

### The fallback chain

A **fallback chain** is one ordered list of models to try, one after another. When an
attempt fails, the gateway moves to the next entry. Some failures skip one entry; others
skip a whole provider for that request.

- One chain is **active** at a time. You can reorder it, enable or disable
  rows, and save it as a **named chain**.
- A **named chain** has a name, and a client can ask for it with
  `model: "auto:<name>"`. Example: `auto:coding`. That way one client can use a
  different order without a dashboard change. A named chain that has no
  switched-on model refuses the request with `400` instead of using another
  chain.
- The order of the entries depends on the **strategy**: **Balanced** (default),
  **Smartest**, **Fastest**, **Most reliable**, **Custom**, **Manual order**, or
  **Decision**. **Manual order** follows your list exactly, top to bottom. The
  API value for it is `priority`.
- One request makes at most 20 attempts, inside a time budget (45 seconds by
  default).

### The direct question: is there a fallback tree for each model?

No. There is no tree of alternatives per model. The chain is **per request**,
not per model. Here is the precise picture:

| Thing | Scope | Notes |
| --- | --- | --- |
| The chain | The request, or the named chain the client asked for | One ordered list of model rows. The next entry is the only alternative. |
| Keys | Per provider platform, with an optional pin per model row | A row uses the keys of its platform. One platform can hold many keys, and a row may name one of them. A `custom` row uses the keys of its own endpoint. |
| Cooldown | Per provider, model and key | One exhausted key does not bench a sibling key, and it does not bench the same key on a different model. |
| Quota and rate limits | Per provider, model and key | Tracked separately for each combination, from the row's own catalog limits. |
| Unified model group | One logical name, several providers | Grouping is always on. A request for the group fails over **inside the group only**, never to another model. |

So the depth of failover is the length of that request's chain, not a branching
tree under each model. A row's own keys, cooldowns and counters decide whether
that row can be tried. They do not add a second list of alternatives. Three
details follow from that:

- **A named chain changes the order, not the shape.** `auto:coding` and plain
  `auto` are two different single lists. Both are linear.
- **A pinned model name stays inside its group.** Unification is always on, so
  a catalog model that several providers serve is one name. Naming that model
  fails over between its providers only, and the error says why no other model
  was tried.
- **An id that no group covers continues down the chain.** A `custom:` model,
  for example, is tried first and the walk then continues below it.

## 4. Cloud first, or local first?

By default, FreeLLMAPI sends each request to the **best available model**. It scores each entry from live data: reliability, speed, intelligence, and the
headroom left in the quota. It does not care whether an entry is cloud or local,
and it does **not** prefer a local model. A local model can still rank high on
its own: FreeLLMAPI records no quota for it, so its headroom stays at full, and
other headroom factors such as the rate-window headroom can still matter. A
strained cloud chain can fall below it. That is a scoring side effect, not a
policy.

To prefer local models, change the order yourself:

| Method | What to do | Effect |
| --- | --- | --- |
| **Manual order** strategy | Dashboard → Fallback → strategy **Manual order**, then drag the local model to the top | The chain is followed top to bottom, with no scoring |
| Named chain | Put only your local models in a chain, then send `model: "auto:local"` | Those clients use local models first |
| Turn rows off | Switch off the cloud rows you do not want for that chain | The chain cannot reach them |

The **minimum reliability floor** is not the same thing: it is a filter that
drops a model when its observed success rate falls below your value. It ignores
whether a model is local, and it never empties a chain.

## 5. What to enable for which feature

| Feature | What it needs |
| --- | --- |
| Chat with any model (`model: "auto"`) | At least one provider key, **or** a local endpoint added with an empty key, **or** a keyless provider enabled |
| Use one specific model | The same as above, plus that model's provider configured |
| Tool calling | A model flagged **supportsTools** with its row switched on in the active chain. With none, a request that carries tools gets `422` and code `no_tools_model` |
| Vision (image input) | A vision-capable model that also has a usable key. With none, a request that carries an image gets `422` and code `no_vision_model` |
| Web search (`POST /v1/search`) | At least one search engine entry, with a key or a keyless engine |
| Decision routing | A **Cloudflare** or **OpenRouter** key, then switch on a model under Models → Decision. The code registers more decision platforms than the dashboard names: **check this** on that page |
| Ollama emulation (`/api/chat`, `/api/tags`) | Keys → Agent compatibility → Ollama emulation. **Off by default.** Choose "Open on loopback" or "API key required" |
| MCP server (`/mcp`) | Keys → Agent compatibility → MCP server. **Off by default** on a fresh install; an older install that already had keys stays on |
| A custom OpenAI-compatible provider | Keys → Add key → **Custom (OpenAI-compatible)** → base URL, then the models and their capabilities |
| An Anthropic or OpenAI client | The unified key (`freellmapi-…`) from the Keys page header, and base URL `http://localhost:3001/v1` |

## 6. What a default install needs

| Item | Why |
| --- | --- |
| `ENCRYPTION_KEY` | **Required.** It encrypts provider keys at rest, and the server refuses to start in production without it. Use 64 hex characters. Outside production the server writes a local key file instead, but do not rely on that with real keys. |
| The first dashboard account | **Required.** An admin email and password on the sign-up form, plus the one-time setup code below when the dashboard is not reached over loopback. |
| Provider keys | **Optional** at install time. Add them when you want that provider. |

The first account has one extra guard. While no account exists, the server
prints a one-time code in its log:

```
First-run setup code: <code>
```

A browser **on the same machine** does not need that code. A request from any
other address does. With Docker, a port published on `127.0.0.1` only counts as
the same machine. A declarative `admin` entry in the startup config makes the
account instead, and then no code is made.

### Does a default install work with zero provider keys?

**Partly. It starts, it serves the dashboard, and it can route to models — but
only to providers that need no key.**

| It can | It cannot |
| --- | --- |
| Start, migrate the database, and serve the dashboard and `/v1` | Serve a request for a provider you have not configured |
| List the models it could dispatch to in `/v1/models`, with `available: false` and reason `no_key` for the ones lacking a key | Answer on a model whose provider has no key and no keyless access |
| Chat through a local endpoint you add with an empty key | Use search, decision routing or tool calling without the pieces in section 5 |
| Chat through the **no-key providers that the catalog lists**, once the catalog sync has run | Guarantee that such a provider exists in your catalog tier |

That last row needs care. A brand-new database marks `keyless_defaults` as pending. After
the first verified catalog fetch, the server enables the no-key providers that catalog
lists, each with a `no-key` placeholder row; providers it never lists stay off. A Premium
catalog gets new providers at once, a free catalog only after a 30-day delay. An older
install gets a "No-key providers available" notice on the Keys page instead.

So a fresh free install may have no usable model at all, until the catalog offers a keyless
provider or you add a key. **Check this:** open the Keys page and read the checklist line
("N of M providers configured"). If it shows none, add a key or a local endpoint.

Name a model whose providers hold no enabled key, and the gateway answers `503` with code
`no_providers_configured`. That is a setup problem, not a rate limit.

## 7. Troubleshooting: three different failures

| What you see | Meaning | Fix |
| --- | --- | --- |
| "no usable key configured" in the summary, or a model with `available: false` / `no_key` | **No key.** That provider was never configured | Keys → Add key |
| "rate-limited or on cooldown", plus "Soonest reset ~2m" | **Key on cooldown.** The provider answered a limit error, or the gateway benched the key after failures | Wait for the listed time, or add keys from more providers. The Keys page shows the benched key and its return time |
| A **Retired** badge in Models, and the chain row switched off | **Model retired.** The provider said the model is gone for good, so FreeLLMAPI switched it off in every chain | Pick another model, or switch the row back on if you disagree |

A key and a model are different things: one key can serve model A but not model B, and a
model can be fine while all its keys are benched.

Retirement needs proof. A "`410` end of life" answer retires a catalog model at once. A
vaguer "`404` not found" waits for a second, different request within an hour, so one bad
reply from a load balancer cannot kill a healthy model. A model you added by hand never
retires.

### The exhaustion message

When every entry fails, one message lists the counts **per reason**:

```
All models exhausted: 5 routes checked (3 rate-limited or on cooldown, 2 no usable
key configured). Add more API keys or wait for rate limits to reset. Soonest reset ~2m.
```

Read the counts, not the total. Mostly "no usable key configured" means add
keys. Mostly "rate-limited or on cooldown" means wait or add providers. The
message also names models skipped because their provider has no key, and does
not count them as routes checked.

## Markdown follow-ups (read these next)

- `/v1/models` routes and model listing: `docs/en/api/01-rest-api.md`.
- Routing and scoring: `docs/en/architecture/01-routing-and-bandit-scoring.md`.
- Fallback chains: `docs/en/fallback/01-named-chains.md`.
- Key management: the Keys page in the dashboard; docs live under `docs/en/providers/` and `docs/en/install/` instead of a standalone keys file.

## Sources

Docs: `docs/en/install/01-install.md`, `docs/en/architecture/01-routing-and-bandit-scoring.md`,
`docs/en/fallback/01-named-chains.md`, `docs/en/api/01-rest-api.md`.

Server (`server/src/`): `lib/crypto.ts`, `lib/credential.ts`, `lib/fallback-loop.ts`,
`services/router.ts`, `services/scoring.ts`, `services/keyless-defaults.ts`,
`services/catalog-sync.ts`, `services/custom-endpoint.ts`, `services/model-state.ts`,
`services/model-listing.ts`, `services/model-retirement.ts`, `services/ratelimit.ts`,
`services/decision.ts`, `services/routing-decision.ts`, `services/search.ts`,
`providers/index.ts`, `providers/openai-compat.ts`, `routes/proxy.ts`, `routes/keys.ts`,
`routes/settings.ts`, `db/migrations/20260903_000001_mcp_enabled_default.ts`.

Client: `client/src/components/keys/provider-checklist-section.tsx`,
`client/src/components/reliability-floor-control.tsx`, `client/src/i18n/locales/en.json`.
