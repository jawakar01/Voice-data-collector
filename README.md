# Voice sample collector

A web page for recording voice samples to train a keyword-spotting model. It walks a speaker through five short recordings, cuts each one into separate clips at the pauses, and uploads the clips they keep to [Supabase](https://supabase.com).

It is plain HTML, CSS and JavaScript with no build step.

## Recording a session

1. Enter the PIN, then pick a speaker or add one.
2. Tick the box if the room is noisy.
3. Record each word when it appears, repeating it with about a second between repeats.
4. Listen to the clips and delete the bad ones, or redo the step.
5. Confirm. The clips upload and the next word appears.

| Step | Word | Length |
| :--- | :--- | :--- |
| 1 | the keyword | 30 s |
| 2 and 3 | words that sound like it | 5 s each |
| 4 and 5 | unrelated words | 5 s each |

You can change the length of any step, from 5 to 30 seconds, before recording it.

Each recording is cut wherever there is at least 0.3 seconds of quiet, and pieces shorter than 0.2 seconds are dropped. Clips are saved as 16 kHz mono WAV.

## Run it

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/jawakar01/Voice-data-collector.git
cd Voice-data-collector
node server.js
```

Open http://localhost:3000. Opening `index.html` as a file doesn't work, because the page loads JavaScript modules.

As it comes, the page uploads to the Supabase project named in `supabase-config.js`. Set up your own before you try it.

## Use your own Supabase project

1. Create a project and run `supabase_schema.sql` in its SQL Editor. It creates the `speakers` and `voiceSample` tables and the `recordings` storage bucket.
2. Put your project's URL and anon key in `supabase-config.js`.
3. Copy your words from `words_config.json` into the `CONFIG` block of `supabase_edge_function.ts`, which has its own list. Then deploy it as `get-session-words` and set `BACKEND_API_URL` to its address.

If the function can't be reached, the page uses the words written in `app.js`.

### Serve the words from your computer instead

```bash
pip install -r requirements.txt
python server_words.py
```

This reads `words_config.json` and runs on port 8000. Set `BACKEND_API_URL` to `http://localhost:8000`.

## Privacy

The PIN only hides the recording screen. It is written in `app.js`, so it doesn't protect the data. The rules in `supabase_schema.sql` let anyone read the recordings and add new ones. Tighten them before you record anyone who expects their voice to stay private.

## Where the data goes

Each clip is stored as `dataset/<category>/<speaker>/<speaker>_<word>_<noisy or silent>_<time>_<number>.wav` in the `recordings` bucket, with one row in `voiceSample`:

| Column | Meaning |
| :--- | :--- |
| `name` | the speaker |
| `targetword` | the word |
| `category` | `Trigger Word`, `Rhyming Word` or `Negative Word` |
| `hasbackgroundnoise` | whether the noisy room box was ticked |
| `audiourl`, `audiopath` | where the clip is |
| `mimetype` | `audio/wav` |
| `durationMs` | length in milliseconds |
| `createdAT` | when it was uploaded |

## Known problems

- `download_and_organize_dataset.py` doesn't download anything yet. Running it creates an empty catalogue.
- There are no automated tests.

## Files

| File | What it is |
| :--- | :--- |
| `index.html`, `styles.css`, `app.js` | the page |
| `supabase-config.js` | which Supabase project it uses |
| `supabase_schema.sql` | tables, storage and access rules |
| `supabase_edge_function.ts` | picks the words for a session |
| `server_words.py` | the same job, run on your computer |
| `server.js` | serves the page on your computer |
| `words_config.json` | the word lists |

## Licence

Provided as is, for educational and commercial use.
