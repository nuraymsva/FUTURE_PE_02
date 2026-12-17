# Testing Notes (Canva UGC Concept Ads)

## Hook Prompt v1 Evaluation (ChatGPT)
**What worked:**
- Used only confirmed facts; no invented results, numbers, or prices
- Did not claim Canva is free; the Pro limitation was stated honestly
- Spoken, first-person style with short hooks
- Followed the requested structure (angle, hook, on-screen text, reason)

**Issues found:**
- Near-duplicate hooks inside the same angle (#3 and #4, #5 and #6, #9 and #10)
- Added feelings and motives that were not confirmed ("wanted something
  different", "this straightforward")
- Several hooks lack tension or a question, so they are weak scroll-stoppers
- British spelling ("favourites", "realise")
- The "why it stops the scroll" lines are generic

**Changes planned for v2:** require a different sentence structure for every
hook, forbid added feelings and motives, require tension or a gap in each
hook, use American spelling, and ask for a specific reason plus a ranking of
the top 3 hooks by platform.

## Hook Prompt v2 Evaluation (ChatGPT): Final Prompt Version
**Improvements over v1:**
- Removed most added feelings and motives
- Sentence structures are more varied
- American spelling
- Added a "Top 3 hooks" ranking matched to platforms

**Remaining issues:**
- Four hooks start with "I", despite the "different first word" rule
- The "tension" lines are all the same formula (a question restating the hook)
- The Frustration angle has no confirmed fact behind it, so hooks #1 and #2 are weak
- #9 has no tension; #2 implies a behavior that was not confirmed
  ("starting from scratch"); #7 softened "many of the nicest" to "some"

**Lesson:** ad angles must match confirmed facts. An angle that needs an
unconfirmed feeling forces the model to guess or write weak copy.
**Decision:** v2 accepted as the final hook prompt. The final hook set was
edited by hand.

## Script Prompt v1 Evaluation (ChatGPT)
**What worked:**
- Used only confirmed facts; no invented results, numbers, or prices
- Pro limitation stated honestly; did not claim Canva is free
- Correct table format, captions, 3 hashtags, 2 alternative CTAs each
- End card "Concept ad. Not affiliated with Canva." added to every script

**Issues found:**
- No real problem-solution-CTA structure (the problem line was missing)
- The three scripts are too similar: one line repeated across scripts, near-identical CTAs
- "Ready-made" repeated 5-6 times per script, which sounds robotic
- Scripts assume the carousel started from a ready-made slide (not yet confirmed)
- My prompt contradicted itself: hooks had to be used as written, but the
  spoken-line limit was 10 words (one hook has 13)
- The model's spoken word counts were wrong (53/58/48 reported; about
  50/63/41 actual), so LLM word counts cannot be trusted
- Target lengths exceeded the brief (Reels 30-35 s instead of 15-25 s)
- Visual directions assumed interface details ("Pro labels")
- The ad brief's "problem" line described my own assumption as the
  creator's experience; it was rewritten to address the audience instead

**Changes planned for v2:** force a different structure per script
(problem-solution-CTA, honest review, mini-story), give a problem line
addressed to the viewer, limit repeated words, allow hooks to exceed the
line limit, remove model word counts, keep visual directions generic, and
mention AI in only one script.

## Script Prompt v2 Evaluation (ChatGPT): Final Prompt Version
**Improvements over v1:**
- Three different structures (Problem-Solution-CTA, Honest Review, Mini-story)
- Script 1 addresses the viewer's problem instead of claiming it as my own
- "Ready-made" repetition reduced; AI mentioned in only one script
- Word limits mostly respected; end card on every script
- Only confirmed facts used

**Remaining issues:**
- The Pro limitation was softened ("some nicer slides" instead of "many of
  the nicest"); "my favorite options" is not a confirmed claim
- Near-duplicate lines across scripts ("product promotion carousel in about
  ten minutes"); Script 1 repeats "ten minutes" in the hook and a later line
- Hook says "ten minutes" while the confirmed fact is "about ten minutes"
- Script 3 is slightly over its word limit (about 52 vs. max 50)
- Grammar slip in Script 2 ("What I liked most was the ready-made slides")
- Visual directions are repetitive ("show your finished project" about ten
  times) and one suggests a blank slide, which does not match what I did

**Decision:** v2 accepted as the final script prompt. The final scripts were
corrected by hand.

## Reusable Template and Brand-Type Demos (ChatGPT)
The same template was used for a D2C product and a local business (both
fictional). The SaaS concept ad (Canva) is the third brand type.

**What worked:**
- The tone changes by brand type: product-focused for D2C, neighborly for the local business
- The structure stays the same (three hooks, one script, CTA, caption)
- Spoken lines stay within the limits; hashtags and generic visuals as requested

**Issues found:**
- The D2C script invented a personal experience ("I've been looking for a
  reusable option") despite the placeholder rule
- Placeholder handling was inconsistent: the D2C output added a creator note,
  the cafe output added nothing
- The cafe output called the venue "relaxed", which the brief did not confirm
- "Easy to carry" and "looked this good" go beyond the confirmed facts
- Two D2C hooks have the same structure (both questions)
- A clichéd hook in the cafe copy; the D2C tone is less energetic than requested

**Decision:** accepted as demonstrations of the template. Fixes were made by
hand and listed in each demo file.
**Lesson:** the model fills in missing personal experience unless the rule
is repeated at the point where the experience is used.

## Video
Background visuals were generated with AI video tools using prompts that
forbid text, logos, people, and any software interface. Text overlays and
the end card ("Concept ad. Not affiliated with Canva.") were added after
generation. No footage of Canva or of my own work is simulated; the
experience statements come from my own hands-on test. AI use is disclosed in
the video caption and in the Instagram post.
