# Throughline

A private daily journal that reads what you wrote, names the patterns, and lines
them up against what you actually got done in Habit Casino.

Everything is one file — `index.html`. No build step, no package manager, no
server of mine. Your entries live in your browser; the only outbound calls are
to the AI provider you configure and (if you switch it on) your own Firebase
project.

**Live at https://thruline-a12e4.web.app** — Firebase Hosting, the only host.

GitHub Pages was switched off on 2026-09-08. Two hosts fed by two unlinked
pipelines could drift silently, and only the Firebase domain is auto-authorized
for Google sign-in, so a stale Firebase deploy was the one failure that actually
mattered. The repo is still the home of the code — every change is committed and
pushed — it just does not serve anything.

Any other origin you want to open the app from (a Tailscale name, a custom
domain) must be added by hand under Authentication → Settings → Authorized
domains, or sign-in fails with `auth/unauthorized-domain`.

## Run it locally

```bash
python3 -m http.server 4780 --directory /Users/simonsakata/Downloads/ThruLine
```

Then open http://localhost:4780. (Also registered as the `throughline` launch
config, so Claude Code can start it directly.)

## Shipping a change

Two steps, and **both are required** — nothing links them, so skipping either
leaves the repo and the live site disagreeing:

```bash
git add -A && git commit -m "your change" && git push
```

```bash
firebase deploy --only hosting
```

The first records the change; the second is what users actually get. Firebase
uploads from this folder on disk, not from GitHub.

HTTPS is on by default, which matters here — the microphone (Web Speech
dictation) only works on a secure origin, so the deployed page can do voice
input where a plain `http://` host could not. On your phone, open the URL and
use Share → Add to Home Screen; it runs full-screen like an app.

If the two-step ever becomes a nuisance, `firebase init hosting:github` will
generate a GitHub Actions workflow that deploys on push, collapsing it back to
one command.

### Reading Habit Casino

Settings → Habit Casino → **Connect Habit Casino cloud** signs in to Habit
Casino's own Firebase project (`habitcasino-5d08b`) and reads its cloud save —
one document at `users/{uid}` holding its whole state as a JSON string —
directly. It refreshes on every load, and again when you open Patterns if the
last read is over five minutes old, so there is no export file to fetch.

Nothing in Habit Casino changes. Its rules already allow only the owner to read
that document, and this runs as a second, separate Firebase app instance
(`'habits'`), so Throughline's own sync is untouched.

Two things have to be true. You must be signed in to cloud save inside Habit
Casino — only its `habitcasino-5d08b.web.app` origin can do that, since the
GitHub Pages copy is not on that project's authorized-domains list. And this
app's own domain has to be on that same list, or sign-in fails with
`auth/unauthorized-domain` (the card in Settings says so when it happens).

The file import and "Paste JSON" remain as fallbacks, and if Habit Casino is
ever served from this same origin, "Read from this browser" reads its
`localStorage['habitCasino.v1']` with no account involved at all.

## Three ways to talk to it

| | What it does | Where it lives |
|---|---|---|
| **Reflect** | two calls: a cheap one searches the journal, an expensive one reads the day. Returns a summary, what stands out, what the conversation got to, what it connects to, tags, a mood read. No conversation of its own. | the day's entry |
| **✦ Go deeper** | the back-and-forth. Opens under the entry and keeps going as long as you like; depth setting controls length and effort. | the day's entry |
| **Chat** | its own tab, not tied to a day. Knows your profile, lessons, recent entries, and pulls up an older day or an earlier chat when what you say matches one. | `state.chats` |

The Chat tab is laid out like a chat app rather than like the rest of Throughline: it drops the 760px column (`body.chatmode`) and takes the window as a conversation list on the left and the thread on the right, with the composer pinned under it. Below 860px the list becomes a drawer behind the hamburger. The point is familiarity — it is the surface you reach for with the questions you would otherwise take somewhere else, so it should not feel like a form. The composer has two controls: a depth menu (brief / conversational / deep, the same `state.prefs.depth` Settings sets, so the two stay in step) and a mic.

Dictation is one `SpeechRecognition` with two destinations, picked by `dictTarget`. `startDictation('chat')` fills `#chatBox` the way typing would and writes nothing to a journal entry; `stopDictation` only commits to an entry when the target was the editor, which is the branch that matters — without it, stopping in chat would call `ensureEntry()` and leave a blank day behind. Both mic buttons repaint from the same state via `paintMic()`, sending stops dictation first so the last words land, and leaving the tab stops it too. The button only renders where `SpeechRecognition` exists.

The sent-message bubble uses `--ubub` / `--ubub-fg` / `--ubub-line`, which point at the accent tint so it reads as part of the app rather than as a different one.

The composer changes shape with the text. It is a grid: one row while the message fits on a line, and `fitComposer()` adds `multi` the moment it wraps, which drops the controls to a second row and gives the text the full width — otherwise a long message is typed into a narrow column with the buttons holding open an empty gap beside it. Height and row layout are the same decision, so one function makes both, and everything that changes the text calls it. It measures twice on purpose: once at the narrow width, which is what decides whether the text wraps at all, then again in the layout it ends up in, because going wide re-wraps the text onto fewer lines and a height taken before the swap leaves a dead gap underneath. Past `COMPOSER_MAX` (260px) the box stops growing and scrolls.

Enter sends; Shift+Enter breaks the line. This is on in the chat composer and in Go deeper, and deliberately off in the lesson box, which is prose you may want a line break in. `sendOnEnter()` lets three cases through: a touch keyboard, which has no Shift to hold, so Return stays a Return there and the button does the sending; an IME mid-composition, or choosing a candidate with Enter would fire the message instead of accepting the word; and Cmd/Ctrl+Enter, which already worked.

The type scale was measured off chatgpt.com, not recalled: their body and conversation container are 16px/24px, the column is 720px, and the empty-state h1 is 24px/28px at weight 400. Thruline sets Inter, so matching those numbers would not match the look — Inter's x-height measures 3.7% taller and its advance width 5% wider than the system font at the same size, which puts 15.5px Inter within a rounding error of 16px system. So the chat reads at 15.5px/1.55, a 24px line box, which is what the sent bubble already used; the assistant text at 1.75 was the odd one out. If the Inter stack ever changes, these sizes need re-deriving, because they are optical matches rather than copied values.

## Conversations sync too

Chats get their own subcollection, one document each, for the reason entries did: a conversation grows without a ceiling, and anything unbounded in the root document eventually walks into Firestore's 1 MiB limit. Their pushed map is separate from the entry one, so adding this did not invalidate what entries had already uploaded.

**Merging is not last-write-wins.** A conversation only ever grows, so the longer copy is the more complete one and length decides first, with `updatedAt` breaking a tie. Otherwise a device holding a stale copy with a fast clock could truncate a conversation it never saw the end of.

**Deletion propagates without tombstones.** The pushed map is this device's own record of what the server was holding, so a chat that is in the map and missing from the server was deleted somewhere else and goes locally too. A chat made here and not yet pushed is not in the map, so it can never be mistaken for one.

`chatForStorage` is an allow-list rather than a delete-list — nothing live-referenced can ride along the way `__echoes` once did. Blank conversations are UI state and are never written.

## On a phone

`body.phone` is set from one matchMedia, so the CSS and the code cannot disagree about what a phone is: a coarse pointer **and** a small dimension, either one — a rotated iPhone is 812 wide and 375 tall and is still a phone, an iPad clears 560 both ways and keeps the desktop layout, and a desktop fails the pointer test at any size. Media queries read the layout viewport, which the iOS keyboard does not shrink, so it cannot flap while you type.

**The keyboard is the load-bearing part.** `100dvh` does not reliably shrink when the iOS keyboard opens but `visualViewport` does, so `syncViewport()` publishes its height as `--appvh` and the chat shell is measured against that. Safari also scrolls the page up behind the keyboard, which a fixed shell has to undo or the top bar walks off screen.

**While the keyboard is up, two things change.** iOS keeps reporting `env(safe-area-inset-bottom)` even though the keyboard is covering that strip, so the composer was reserving 34pt for the home indicator on top of its own padding — that was the gap under it. `syncViewport` compares the layout viewport, which does not move for the keyboard, against the visual one, which does, and sets `body.kb` from the difference; under `kb` the composer stops leaving that room and the space beneath it goes from 44px to 9px. The starter prompts also go, as they do in the iOS app, and come back when the box is empty again. Safari fires one resize partway through the keyboard animation and then goes quiet, so `focusin` and `focusout` read the height once more after it settles.

**Every field you can type in has a 16px floor.** iOS Safari zooms the page in on any field smaller than that and never zooms back out, so the 15.5px chat box would have zoomed on every tap. The journal editor is already larger and is left alone.

Chat on a phone follows the iOS ChatGPT layout: a round hamburger, a centred title and a round compose button; no tab bar, because that app has none and the drawer navigates instead (`#sbNav`, built from the same `SB_NAV` list the tab bar uses); no heading, with the prompts sitting just above the composer; and the composer rests in its two-row shape rather than earning it, so `multi` stays off there.

Reflect used to hold a thread too, which made it a second, worse version of Go
deeper. It doesn't any more. The reflections and threads you'd already written
were not thrown away: on first load `migrateReflections()` appends each one to
the bottom of its own entry under a `✦ Reflection · <date>` rule, backfills
`ai.summary` if it was empty, keeps the raw copy in `ai.archived`, and writes the
whole pre-migration blob to `throughline.v1.before-reflections-moved` first. It
runs once, guarded by `state.meta.reflectionsInBody`.

## Jumping between days

Click the day name at the top of the write view ("Today", "Tue, Sep 22") for a
month grid: Monday-first, a dot under every day with something written, future
days disabled, ‹ › to change month. Escape or the backdrop closes it.

## Memory

Reflect is two calls, and the cheap one goes first.

**The search call** (`searchSources`, Haiku by default) gets the whole journal
as raw text and hands back at most six of your own paragraphs — quoted, dated,
one line each on why it pulled them. It is looking for connections of *meaning*:
the landlord you avoided emailing in July and the supplier you are not calling
today share no vocabulary, so `findEchoes` can never put them together, and a
model reading both does it instantly. Every quote is checked against the entry
it claims before it goes anywhere (`verifyPassages`, whitespace-insensitive);
anything that isn't word for word is thrown out and counted.

Both surfaces run it. Reflect searches every time, so the reflection is always reading a current journal. Go deeper searches when it opens a conversation, unless a reflection was written first and already paid for one — the entry has not changed between the two presses, and reading the whole journal twice for one day is just cost. Below 15 words there is nothing to search from, so it is skipped; a search that fails records the failure and the conversation goes ahead without it. Both panels show the same `sourcesHTML` receipt, so what came back can be checked rather than taken on faith.

**The reflection call** then reasons over that instead of scanning for it.

What comes back is stored on the entry as `e.sources` and shown under "What it
read first" below the reflection, so you can check a reflection against what it
was actually looking at. It is scratch: no other entry's prompt reads it, and
nothing carries it forward. The one thing that does persist is `ai.summary`, so
the prompt tells that field to describe *this day only* — connections go in
`connections`, which is read and then forgotten.

Costs about a cent per reflection at Haiku's $0.10/MTok, even projected out to
a five-year journal (~81K tokens). Prompt caching doesn't help: journaling is a
once-a-day thing and the cache is cold by then. When the journal outgrows
`SEARCH_CORPUS_CHARS` the oldest entries fall out of the search — that's the
point to put a filter in front of it.

Underneath that, three layers reach a reflection, in ascending durability:

| Layer | What | Cost |
|---|---|---|
| **Recent** | last 12 days in full — context is mostly local | ~500 tokens |
| **Echoes** | older entries pulled in *only* when today's language matches them (`findEchoes`, local term overlap — no embeddings), plus a one-line-per-month skeleton of everything else. These arrive as Claude's summaries; the search call above is what brings back your own words | ~450 tokens |
| **Standing** | the profile the model keeps about you, and the lessons you wrote | grows slowly |

The echo layer is why a reflection in November can reach March. Sending the
whole corpus would also fit — five years is only ~81K tokens — but it buries
today under a year of one-liners; this keeps recall without the dilution.

**What it knows about you** (Patterns tab) is a set of notes the model maintains
about how you think, rebuilt from the whole journal and loaded into every
conversation. It *revises* rather than rewrites, is told to say when it changes
its mind, keeps its last 6 versions, and is editable — anything you correct is
what future reflections read.

**Chat echoes** work the same way in the other direction: a free chat is scored
against your entries *and* your earlier chats (`findChatEchoes`), and whatever
matches rides into the next reply. Chats are memory too — a reflection or a
going-deeper thread can quote one back.

**Life lessons** are the opposite direction: conclusions you wrote deliberately.
They go into every call with an instruction to quote one back only when the day
genuinely touches it, never to recite the list. "Save a lesson" sits on every
reflection, where you tend to have the thought.

## The thinking animation

Before a reflection, a fast low-effort `conceptPass` returns 4–7 concepts, each
with **the exact phrase in your entry it came from**, plus which past themes it
echoes. Quotes that don't appear verbatim are dropped, so a highlight can never
land on the wrong text.

The animation renders that: a transparent mirror of the textarea (a textarea
can't style its own contents) lights up each quoted span, a bubble rises off it,
remembered themes drift in from the edges, and both converge where the
reflection is about to appear. It clears the moment real prose starts arriving.

Every bubble is something actually sent to the model. It is not a decorative
loader — the model's real chain of thought is never returned by the API, so
animating "its thinking" would be fiction. This animates the *inputs*, which are
real, and it covers latency the concept pass genuinely creates.

## Focus mode

Start typing and the app fades out — header, mood scales, panels, buttons and
nav all go, the sheet loses its border, and the editor fills the screen.

Getting out is deliberately hard to do by accident. Only moving the pointer
within **100px of a screen edge** ends it (`ZEN_EDGE`) — roaming around the
middle is reading your own writing, not asking for the app back. The pointer
stays visible throughout, since you have to see it to find an edge. There is no
scroll handler at all, so you can scroll freely while staying in focus. Escape
and the low-contrast "done" chip cover touch and keyboard-only use, it stays off
while dictating so the stop button remains reachable, and leaving the Write tab
always restores the chrome.

The editor auto-grows to fit its content, so the page is the only thing that
scrolls — a textarea scrolling inside a scrolling page is a trap to get stuck
in. In focus mode `sizeZenPad()` adds exactly enough trailing space for the last
line of text to scroll up to the top third of the screen, no further; whatever
the faded panels below already contribute is subtracted, so it lands on the same
mark for a three-line entry and a two-hundred-line one.

Toggle it in Settings → Reflection style.

## Turning on the AI

Settings → AI. Three providers:

| Provider | What you need | Default model |
|---|---|---|
| Anthropic | An API key from console.anthropic.com | `claude-opus-5-5` |
| OpenAI | An API key | `gpt-4.1` |
| Ollama | Ollama running locally | `qwen3:8b` |

Reflections run as **two calls in parallel**: a streaming prose reply with no
JSON schema (that constraint is what made an earlier version answer in clipped
single sentences), and a small structured tagging pass that feeds the Entries
list and the Patterns charts. Both use adaptive thinking. Settings →
"How much should it write back?" picks Brief / Conversational / Deep, which sets
the target length and the reasoning effort (`medium` / `high` / `xhigh`).

**Talk it through** (the button under the editor) opens a conversation *before
or while* you write, as opposed to the reflection, which comes after. It opens
by saying something real — an observation across recent entries, a guess at what
is going on — rather than firing a question and stopping, and then it is just a
chat. It sees the draft you have so far. Threads save on the entry as `muse`
and are separate from the reflection thread. With no API key the button falls
back to dropping a written prompt into the entry, as it used to.

You can reply to any reflection and keep talking — the entry, its context and
the first reflection are replayed as a real conversation, so a follow-up
continues the thread instead of starting over. Threads are saved with the entry.

The key is stored under its own localStorage entry (`throughline.ai`), separate
from the journal, so exporting or erasing your journal never touches it. It is
sent only to the provider, straight from your browser.

Anthropic calls go out with `anthropic-dangerous-direct-browser-access: true`
and the server-side refusal fallback enabled — journals go to dark places, and a
classifier declining to read one is a bad experience. If a browser ever rejects
the beta header on preflight, the app retries once without it automatically.

## Optional: sync across devices

The config is already baked into `FB_CONFIG` at the top of `index.html`
(project `thruline-a12e4`), so on a new device the only step is Settings →
Sync & backup → Firebase sync → **Sign in with Google**. Those values are public
identifiers by design; the rules and the authorized-domain list are what protect
the data. The paste box under "Use a different Firebase project" overrides the
built-in config on one device only.

**The journal syncs as one document per entry**: `throughline/{uid}/entries/{id}`,
with the root document keeping only what stays small (reports, profile,
lessons). It used to be a single JSON string in a single document, and
Firestore caps a document at 1 MiB — a ceiling a journal walks into and then
never leaves. Per entry there is no practical ceiling; only one entry long
enough to fill a megabyte by itself would trip it, and `cloudPush` names that
day and syncs everything else.

It is also much less writing. A push used to re-upload the whole journal every
four seconds of typing. Now it writes only the entries whose `updatedAt` has
moved since the last successful commit — while you type, that is one — tracked
per device in `throughline.fbpushed`. Writes go in batches of 400 (Firestore
allows 500), and the map is recorded after *each* commit, so an interrupted
push resumes instead of restarting.

Migration needs nothing: the first push after upgrading writes every entry to
the subcollection, and only once all batches have committed is the root
document rewritten without them. `cloudPull` reads both places and dedupes by
id, newest `updatedAt` winning, so a journal still in the old shape comes back
intact. A local delete removes that entry's document; a delete made on another
device still does not propagate, same as before.

What gets written is filtered by `entryForStorage()`:

- `__echoes` — never persisted anywhere. `findEchoes` returns `[{entry, score}]`,
  whole entry objects by reference, and `reflect()` parked that on the entry, so
  every entry ever reflected on stored a copy of eight others — each of which
  stored its own eight. Measured at 180 entries with a single level of nesting:
  810 KB against 218 KB without it. Real data nests deeper. Old journals are
  cleaned on load and written back once, with no action needed.
- `sources` — kept locally (it is the receipt under the reflection) but left out
  of the cloud copy: its quotes are copied from entries already in the same
  document, and Redo regenerates it. Safe to omit because `mergeRemote` does
  `Object.assign(local, remote)`, so a key the remote lacks leaves the local one
  alone.

The sync status line shows how many entries moved and how much that was.

`firestore.rules` grants the owner the root document *and* `entries/{entryId}`
beneath it; deploy rules (`firebase deploy --only firestore:rules`) before
shipping a hosting change that touches sync, or the new code writes somewhere
the rules still deny.

Deploy hosting and rules with:

```bash
firebase deploy
```

Entries merge per-entry by `updatedAt`, so writing on your phone and then your
laptop never silently drops one of them.

You need two things enabled in the Firebase console:

1. **Authentication** → Sign-in method → Google.
2. **Firestore Database** → create it, then `firebase deploy --only firestore:rules`
   to apply `firestore.rules` (each user can only read and write their own doc).

Sync is off until you set it up; without it the app is entirely local, which is
also a legitimate way to run it — just export a backup now and then.

## What's where in `index.html`

The `<script>` is banner-commented in this order:

```
DATA MODEL · HELPERS · AI · SOURCE SEARCH · THINKING ANIMATION
WRITE VIEW · MEMORY · CHAT · ANALYTICS · CHARTS · ENTRIES VIEW · PATTERNS VIEW
PROFILE & LESSONS · HABIT CASINO · FIREBASE SYNC · SETTINGS
FOCUS MODE · MODAL + CALENDAR · ROUTING & INIT
```

Storage keys:

| Key | Holds |
|---|---|
| `throughline.v1` | entries (text, reflections, going-deeper threads, the passages each search pulled up), free chats, reports, prefs — the export payload |
| `throughline.v1.before-reflections-moved` | one-time safety copy taken before reflections were folded into entry bodies |
| `throughline.ai` | provider, key, model — never exported |
| `throughline.habits.v1` | the reduced Habit Casino day index |
| `throughline.fb` | your Firebase config (not a secret) |

To syntax-check a JS edit without a test suite:

```bash
awk '/^<script>$/{f=1;next} /^<\/script>$/{f=0} f' index.html > /tmp/tl.js && node --check /tmp/tl.js
```

## How the habit correlation works

Habit Casino's export carries a `history` array of completions
(`{ts, kind, name, category, level, reward}`). Throughline reduces it to one row
per local day, then for each habit compares your average mood on days you did it
against days the tracker was running and you didn't — requiring at least three
days on each side before it will show a row. "Next day" runs the same comparison
against the *following* day's mood, which is the more interesting question.

It is association, not cause. A good day makes habits easier just as readily as
habits make a good day, and the sample sizes are printed next to every row for
exactly that reason.
