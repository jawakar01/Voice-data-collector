# Voice sample collector

A static page (`index.html`, `app.js`) that records clips and uploads them to Supabase.

There are no tests. `node server.js` serves the page, which uploads to the live project in `supabase-config.js`.

## Writing

- README and docs: no emojis in headings, no "Key Features" marketing, no "it's not just X, it's Y".
- Use the standard technical term in code, comments, docs and commits: mock, timeout, emulator, fixture.
- Comments say why, never what the code does.
- Commits: short, lowercase, imperative. `fix token refresh bug`, not `feat(auth): enhance JWT lifecycle resilience`.
- When rewriting the README, ask for a few paragraphs the owner wrote and match that voice.

## Accuracy

- Say what was tested and how. Don't claim a check that didn't happen.
- Never commit a service role key, a password or a recording.
