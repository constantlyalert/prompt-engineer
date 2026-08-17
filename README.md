# Prompt Engineer

A 7-question guided flow that turns a vague research want into a structured, ready-to-run research prompt. On the final question, it calls a Cloudflare Worker proxy (which holds the Anthropic API key server-side) to compose the finished prompt from the actual meaning of the seven answers — not template concatenation or keyword matching.

Static site, no build step. `index.html` is the entire app.
