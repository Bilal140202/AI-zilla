# AI-zilla

A Next.js dashboard that puts several language models behind one chat box. You type a command, optionally tagged with the provider, and the app routes it: OpenRouter for hosted models, a local WebLLM model that runs in the browser with no key, a reasoning persona, and an image path.

## How routing works

`lib/zilla.ts` parses a tag anywhere in the message:

| Tag | Where it goes |
| --- | --- |
| `@openrouter` (default, no tag needed) | OpenRouter chat completions, streamed back to the page |
| `@nyok` | same endpoint with a strict reasoning/architecture system prompt |
| `@local` or `@webllm` | WebLLM in the browser, default model `Llama-3.2-1B-Instruct-q4f32_1-MLC`, no API key |
| `@pollinations-img` | the model turns the request into an image prompt, the page renders it from Pollinations |

## Files

- `app/page.tsx` - mounts the dashboard
- `components/zilla-dashboard.tsx` - the UI: agent list, prompt box, streamed replies
- `store/zilla-store.ts` - Zustand store (agents, recent prompts)
- `lib/zilla.ts` - tag parsing, system prompts, Pollinations URL building
- `lib/local-llm.ts` - loads the WebLLM engine once and reuses it
- `app/api/zilla-command/route.ts` - server route, streams the model response as SSE
- `BUILD_PLAN.md` - the original plan; it describes more than is built

## Run it

```bash
npm install
cp .env.example .env.local     # set OPENROUTER_API_KEY, optional OPENROUTER_MODEL, POLLINATIONS_API_KEY
npm run dev
```

## What it does not do

- No accounts, no saved history: refresh and the conversation is gone.
- No tests, and no rate limiting or error UI around provider failures.
- The local model downloads roughly a gigabyte into the browser on first use.
- `@nyok` assumes a NYOK-compatible endpoint on the OpenRouter key path; there is no separate NYOK key field.
