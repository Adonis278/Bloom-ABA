# Adaptive Task Support

A task-initiation tool for students with ADHD (grades 6–9). The student pastes an
assignment and gets **one next physical action** at a time. When they stall, the
demand goes **down**, never up.

Full context: `docs/BRD.md`, `docs/DESIGN.md`, `docs/spec.md`. Read them before
making architectural decisions.

**Stack:** React (Vite) + Tailwind + Firebase (Auth, Firestore, Functions, Hosting,
Storage). **App name:** Bloom. **Firebase project:** `bloom-aba`.

**Sign-in:** an adult signs in with Google, then picks or adds a child. This replaced
the original "no account" design on purpose.

**Why things are the way they are:** `docs/DECISIONS.md` has the reasoning and
measurements behind each section below. Read the matching section before changing
that part of the app.

---

## Hard rules — never violate these

These are product requirements, not preferences. If a change would break one,
stop and ask.

1. **No red anywhere.** No error states, no alerts, no warning colors. A step that
   didn't work is quietly replaced by a smaller one.
2. **No exclamation marks, no praise, no encouragement** in any UI copy or any
   AI-generated step. Flat, plain tone.
3. **One focal element on screen at all times, on Entry and Step.** No nav bar,
   no sidebar, no logo, no persistent chrome, no dashboard for the student.
   Two scoped exceptions, both deliberate: LandingPage.jsx (a different design
   register entirely — see below) and a single small "My work" text link on
   Entry only, never on Step. The in-task screen is untouched.
4. **Never show a list of steps — on Entry and Step.** One step, then the next.
   The previous step is gone. Scoped exception: MyWork.jsx, a separate screen the
   student opts into via the Entry link, showing their real history of completed
   steps and uploads. This was an explicit product decision (student asked for
   it directly), not a drift — see below.
5. **Nothing auto-plays.** No sound, no motion, no speech without explicit user action.
6. **No streaks, points, badges, leaderboards, or progress percentages.**
7. **Log keystroke TIMING only.** Never log, store, or transmit typed characters.
   No content replay. This is non-negotiable — users are minors.
8. **No third-party analytics.** No Firebase Analytics, Crashlytics, or Performance
   Monitoring. Their absence is a product feature.
9. **No LLM API key ever touches the client.** Every key lives in Cloud Secret
   Manager and is read only inside a Cloud Function. All generation goes through
   `generateStep`. This holds for every provider, not just Anthropic.
10. **Adults have no write path** to any Firestore collection, and read only
    `summaries/{uid}` — derived aggregates, never content.
11. **Motion budget: one 450ms crossfade** when a step is replaced. Nothing else
    animates. `prefers-reduced-motion` removes even that.
12. **No loading spinners.** If generation is pending, the previous step stays on
    screen unchanged.

    On the *first* generation there is no previous step, so the rule needs a
    case it did not have. The answer is not a spinner: the card crossfades —
    using the one 450ms crossfade already in the motion budget — to a single
    quiet line, then crossfades again to the first step. No loop, no
    indeterminate motion, no new animation, no color. See "Waiting states" below.

---

## Design tokens

Never hardcode a color. Use the CSS variables in `src/index.css`.

| Token | Light | Use |
|---|---|---|
| `paper` | `#DDE1DB` | page ground |
| `card` | `#F1F3EF` | the one lit surface |
| `ink` | `#222722` | body text (~12:1 contrast) |
| `muted` | `#535A53` | secondary text |
| `line` | `#C3CABF` | hairlines |
| `warm` | `#7A6A4F` | **only** on the student's own rules |

Contrast target is **10–14:1 for body text, never 21:1** — maximum contrast causes
halation and visual stress for dyslexic readers. Do not "improve" contrast to pure
black on pure white.

**Type:** Atkinson Hyperlegible for the student surface. IBM Plex Mono for the adult
dashboard only. The adult view is deliberately plainer — rows and hairlines, no cards.

---
## Step generation rules

Every generated step must:
- Name one physical action, starting with a verb (open, type, write, find, read)
- Be completable in under 2 minutes
- Require zero decisions
- Be 4 to 25 words, and name an object
- Contain none of: *decide, choose, think about, consider, pick which*

`functions/validate.js` checks the length, the opening verb and the banned words, and
the step is regenerated on failure (3 attempts at most). The first step of any
assignment is **preparatory**: open a doc, type the date.

- Steps follow the student's draft, never a fixed list made up front.
  `functions/draftMap.js` counts where the student is; do not ask the model to infer it.
- **Forward only.** A smaller step is a smaller piece of the same next thing, never
  "re-read what you wrote".
- **Same page, no new materials**: no dictionaries, websites or separate sheets.
- If the draft stops mid-sentence, the step is to finish that sentence. This
  overrides all other guidance.
- **Keep the prompt short** (about 340 tokens). A longer one pushed the first model
  past its timeout and made steps worse. Measure its latency before adding to it.

**Prompt levels 0–4:**
0 independent · 1 exact starting words · 2 literal words to type ·
3 three options to pick from · 4 full text to copy and alter one word

Stall or reject → level goes up (easier). Two independent completions → level goes
down (harder). Both directions matter.

## Model providers

The ordered chain, its timeouts and the rejected models are in
`functions/providers/index.js`. **Do not reorder it from intuition; re-measure.**
Reasoning models on the NVIDIA endpoint return empty `content`, so they fail here.
The whole wait has to stay near the 10-second budget.

## Waiting states

Never a spinner, pulse or filling bar. One crossfade to a flat line in `muted`
("Reading it."), then a second crossfade to the step. `prefers-reduced-motion` makes
both instant.

## Landing page & account model

- The adult signs in; the child is chosen in `ChildPicker.jsx` and has no login.
  Never read or store the adult's Google name, email or photo.
- Security is enforced at the adult's uid. Children on one account are separated in
  the interface only. This is an accepted limit for shared devices.
- `history` holds real student content. Never give any adult screen access to it, and
  do not confuse it with `summaries`, which is aggregates only.
- Kindergarten support covers sign-in and entry only. Steps are still written for
  grades 6–9.
- The landing page has no marketing copy, by request. Its floating widget is the only
  thing in the app allowed ambient motion.
- "Listen" uses the browser's own speech, only when tapped, and stops on any step
  change.

## Premade assignment

`Entry.jsx` opens pre-filled with a sample assignment on purpose, so a student can try
the whole loop without typing. Do not blank it.

## Stall detection

- The workspace textarea on Step is a deliberate exception to rule 3.
- The formula is in `src/lib/scoring.js`, with coefficients from the spec. Scores are
  computed only at a pause or sentence end, never mid-sentence.
- `useStuckDetector.js` may record timestamps, counts and draft length, never
  characters (rule 7). Step docs in Firestore never hold the student's draft.
- Switching modality and offering a break are deliberately not built. Ask first.

## Ending an assignment

- `functions/target.js` works out a target length and the phase: `building`, `ending`
  or `complete`. The model does not judge whether a draft is long enough.
- The target never reaches the screen (rule 6).
- `functions/relevance.js` checks once, at the end, that the draft is on topic. It is
  one call, not an agent, and any doubt or failure counts as on topic.
- An off-topic draft gets a `redirect` step. Leave the draft out of that prompt, and
  never tell the student the draft was wrong.

## Worked examples when stuck

- Shown only after a stall or a rejected step.
- `generateExample` is a separate call on purpose: the step never waits for it.
- Send it the full draft, not just the last lines, or it invents details.

## Extensions can break hard rule 1 for us

Grammarly draws red lines under student writing. Keep `spellCheck="false"`,
`data-gramm="false"` and `data-enable-grammarly="false"` on every field where a
student writes.

## Adult analytics dashboard

- `AdultView.jsx` is reached from a small "Progress" link on Entry, never on Step.
  Entry has three such links today: "My work", "Progress" and "Display" (text size
  and tint). Ask before adding a fourth.
- The signed-in adult owns the account, so `analytics.js` reads the child's sessions
  directly. It must return counts only, never assignment or step text.
- `summaries` and `shares` in `firestore.rules` are unused for now. They are kept for a
  second adult with a share code, so rule 10's `summaries`-only wording describes that
  model, not today's dashboard.
- Charts are hand-made SVG using the design tokens, with no red or green coding.

## Verification

Before claiming anything works: run it, and confirm the output. Do not report a
feature complete based on the code looking correct.

Test the constraints explicitly — grep for `red`, `!`, `spinner`, `analytics`,
`streak` before finishing a session.
