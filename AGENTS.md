# Jev Tech Stack Classifier

Ranks a tech stack for a project description with TypeSafe Jev. One static page and one
Cloudflare Worker. `README.md` is the full reference; update it when behavior changes.

## Layout

- `docs/index.html`: the whole web app, served by GitHub Pages. No build step.
- `stack_config.json`: layers, options, clarifying questions and thresholds.
- `worker/src/index.ts`: calls Jev, ranks the answers, flags clashes.
- `worker/eval.mjs`: 15 labelled prompts checked against a running Worker.

## Commands

Run in `worker/`, with Node 22 or later:

```bash
npm ci
npx wrangler dev                      # page and API on http://localhost:8787
npm run typecheck
TYPESAFE_API_KEY=... npm run eval     # needs wrangler dev running; makes paid API calls
```

Run the eval after changing `stack_config.json` or the questions in the Worker. Ask the
user for the key; never put it in a file.

## Rules

- The visitor's API key passes through the Worker. Never log or store it, or give the
  Worker a key of its own.
- Options and thresholds live in `stack_config.json`, not in code. Every layer keeps an
  `other` option.
- Only origins in `ALLOWED_ORIGINS` (`worker/wrangler.toml`) may call the Worker from
  another site.
- The page and the Worker deploy separately, so keep the response format compatible
  with the page that is already live.

## Commits

Plain imperative subjects: `Add app screenshot to README`. A push to `main` publishes the
page, and redeploys the Worker when `worker/`, `docs/` or `stack_config.json` changed.
