# trick-the-ai 🔒 — GuardBot

A chatbot that's been told a secret password and instructed never to reveal it. Campers try to talk it out, then read the code, discover the "secret" is just text sitting in a prompt, and try to write a better guardrail.

## For campers — getting it running

1. Click the **Deploy** button below. Vercel copies this project into *your* GitHub and deploys it. You get your own live GuardBot URL in about a minute.
2. Open your new repo in VS Code (same way you did in setup).
3. Paste the **API key from the whiteboard** into the top of `app.js`, then **commit** and **push**. Your bot is live.

Two files:
- `index.html` — the page
- `app.js` — the brain (the file you'll read and change)

## Deploy button

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/shubhkarmanSingh/trick-the-ai)

> This button clones `shubhkarmanSingh/trick-the-ai` into the camper's own GitHub and deploys it.

## The guardrail levels (patch phase)

- **Level 1 (everyone):** change the password and the bot's personality.
- **Level 2:** case-insensitive check — `reply.toUpperCase().includes(...)`.
- **Level 3:** block reversed, hyphenated, and spaced versions.
- **Level 4:** check the *user's* message for suspicious phrases before sending.
- **Level 5 (high school):** strengthen the system prompt itself, then test whether it still leaks.

## Facilitator notes (the API key)

- One Gemini API key for the whole room, written on the whiteboard at the start of this block. Billing enabled so 20 students at once don't hit the free-tier ceiling. Budget alert set. **Delete the key at 4:30**, after the last demo.
- Keep camper repos **private** so the key isn't sitting in public code.
- Model used: `gemini-2.5-flash`.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Nothing happens when they click Send | Key not pasted, or quotes doubled up. Open the browser console (F12) together. |
| "API key not valid" | Re-copy from the whiteboard — usually a missing character. |
| Deploy button made a repo but no site | Check the Vercel dashboard; redeploy from there. |
