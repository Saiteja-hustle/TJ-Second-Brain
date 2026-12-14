# Every prompt used

Part 1's rounds (steps 3-6) ran on the assignment page itself, scored there, and synthesized into me.md's "How I judge what I save" — not reproduced here. Below is everything run after that, in order.

## Step 7: test all three files on a real request

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

===== me.md =====
[full me.md content]

===== now.md =====
[full now.md content]

===== told.md =====
[full told.md content]

My ask: here are things I saved today. Pick the one most worth my time today, given my North Star and the time in now.md. Say why in one line, and name the line in my files that decided it. If none is worth it, say none.

Things I saved today:
1. iOS app, 15-30 signups/day with zero ads, all from Google
2. "We cracked AI SEO" — programmatic SEO, 30K impressions/day
3. SEO gurus gatekeeping AI, charging $8K/month for it
4. Tally's full AI playbook — how a 10-person company gets users from ChatGPT
```

Run in a normal (non-incognito) chat, since the test was about me.md/now.md/told.md working together on a request, not about isolating context.

**Result:** picked #1 (iOS app). **Gap found:** I'd have picked #4 (Tally) — personal lived experience with a competitor I've AEO-audited beats a stage-matched example for a product type I don't have (no mobile app). Fed back into me.md.

## Step 10: pick, and quote the line that decided it (first run)

```
Below are three files about me: me.md, now.md and told.md. Read them first. Follow told.md always. My ask comes after the files.

[me.md / now.md / told.md, as of after the step 7 fix]

My ask: here are things I saved. Which are worth my time, given my North Star and the time in now.md? One pick a line, in exactly this shape:
number | "the one line from my files that decided it, copied word for word" | two or three plain words I could search my course notes for
If none is worth it, reply: none

Things I saved:
1-10: [5 Instagram SEO/AEO posts never used + 4 pending AEO blog-challenge links + 1 ChatGPT-citations link, all known "not used"]
```

Run in an **incognito** chat — no account memory, so the only context is what's pasted.

**Result (run 1):** `6 | "I use things with a direct, doable action tied to what I'm working on right now" | ChatGPT citations`

## Step 10: does each line support its pick? (second-chat check, run 1)

```
[me.md / now.md / told.md]

For each one: does that line, read with the rest of my files, support picking this thing? One line each, in this shape: number | yes or no | why, in under fifteen words.

6. [Ahrefs ChatGPT-citations post + the quoted line]
```

**Result:** `6 | yes | Directly feeds this week's DR work and AEO fixes; matches his citation-focused saves.`

## Step 10: pick, and quote the line that decided it (rerun, same files, same list)

Identical prompt to the first run above — re-run in a fresh incognito chat to check consistency.

**Result (run 2):**
```
6 | "I use things with a direct, doable action tied to what I'm working on right now" | ChatGPT citations
1 | "improving domain rating for signalux.co (DR Improvement December Challenge)" | offsite backlinks
```

## Step 10: does each line support its pick? (second-chat check, run 2)

Same shape as above, run on both picks from run 2.

**Result:**
```
6 | yes | Ahrefs citation insight gives direct AEO action for Signalux, but it's tactical research, not manual.
1 | no | Generic SEO montage; no specific doable step, and "offsite matters" doesn't match his DR work.
```

Full analysis of both runs is in checks.md and gaps.md.
