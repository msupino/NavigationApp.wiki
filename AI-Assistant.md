🇮🇱 [עברית](AI-Assistant-he)

# AI Assistant

A chat assistant that answers questions and plans routes in plain language,
using **your own** LLM API key (BYOK). It runs entirely in the browser — NavAid
stays a static site with no backend — so your key and conversation never touch a
NavAid server.

Open it with the **💬** launcher in the bottom-right control column (above the
zoom buttons). The panel can be **dragged** by its header and **resized** from
its corner; the position and size are remembered.

> Planning aid only — not an operational briefing. The assistant answers from
> the app's live data and never invents a NOTAM, weather value, or frequency;
> always verify against the official AIP, NOTAM office and a proper weather brief
> before flight.

## Providers (bring your own key)

Pick a provider in the settings (⚙), paste your key, optionally set a model:

| Provider | Default model | Notes |
|----------|---------------|-------|
| **Google Gemini** | `gemini-2.5-flash` | Free tier; works directly from the browser. [Get a key](https://aistudio.google.com/apikey) |
| **Anthropic (Claude)** | `claude-sonnet-5` | Works directly from the browser. [Get a key](https://console.anthropic.com/settings/keys) |
| **OpenRouter** | `openai/gpt-4o-mini` | One key, many models; works directly from the browser. [Get a key](https://openrouter.ai/keys) |
| **DeepSeek** | `deepseek-chat` | May block direct browser calls (CORS) — if so, set an OpenAI-compatible **Base URL** (a proxy) in settings. [Get a key](https://platform.deepseek.com/api_keys) |
| **NVIDIA NIM** | `meta/llama-3.3-70b-instruct` | Any model on build.nvidia.com, over an OpenAI-compatible endpoint — type its id into the model field. It must be one that **calls tools**, or the assistant can only chat. Server-side API: it sends no CORS headers at all, so a browser cannot call it directly — an OpenAI-compatible **Base URL** (a proxy) is required, not optional. [Get a key](https://build.nvidia.com/settings/api-keys) |

Each provider's key and model are stored separately, so you can switch without
re-entering them. Keys live only in your browser's `localStorage` and are sent
only to the provider you chose.

## What it can do

**Answer (read-only):**
- NOTAMs for an airfield or near a point (`get_notams`)
- Surface weather at a point (`get_weather`, via Open-Meteo)
- Airfield info + primary frequency, VOR radial/DME, resolve a code to coordinates
- Describe the current route with **full per-leg detail** — heading, distance,
  altitude, speed, time, fuel, VOR radial/DME and comm frequency

**Plan / edit the route (applied immediately, one-tap Undo):**
- Build a route between airfields. It follows real CVFR routing in this order:
  a curated **route template** → otherwise the published **CVFR leg network**
  (reporting points inserted) → only a direct segment if no route exists (and it
  says so). It will **not** draw a straight "direct" leg that isn't an actual
  route.
- Reverse the route, set a leg's altitude/speed.

**Outbound (asks first):**
- Save the current route to your saved-route library.

## Safety model

Actions are tiered: read tools run freely, route edits apply immediately but are
**Undo-able**, and anything that leaves the app (save) asks for confirmation.

## Privacy

- Your API key never leaves the browser except in the request to your chosen
  provider.
- No NavAid backend is involved; there is no server-side logging of your chats.
- See [LocalStorage Schema](LocalStorage-Schema) for the `navaid.ai.*` keys.
