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
