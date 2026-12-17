# FUTURE_PE_02: AI Content Marketing using UGC Ads

**Internship:** Future Interns, Prompt Engineering Track
**Task:** 2

## Overview
This project builds a structured prompt system that generates UGC-style ad
content: hooks, short ad scripts, CTAs, and captions, adapted for Instagram
Reels, Facebook, and YouTube Shorts.

## Product Chosen
**Canva** (online design platform), used as a concept ad for portfolio purposes.

> **Disclosure:** This is concept work for portfolio purposes. It is not an
> official ad and is not affiliated with, endorsed by, or created for Canva.

## Final Deliverable
`outputs/ugc-ad-content-pack.md`: 9 hooks, 3 platform-specific ad scripts,
CTAs with A/B alternatives, captions, and hashtags.
- Instagram post: https://www.instagram.com/p/DhC98NvByO_/
- Video: `outputsvideocanva-concept-reel.mp4.mp4` (background visuals generated with AI; text overlays added separately)

## Honesty Rules
UGC ads should sound like real experience, so every experience statement in
the scripts comes from my own hands-on test of Canva's free plan (see
`docs/ad-brief.md`). No customer reviews, results, prices, or numbers were
invented. Where a template is reused for other brands and no real experience
exists, a bracketed placeholder is used instead.

## Tools Used
- ChatGPT (content generation and testing)
- Claude (guidance on prompt structure and evaluation)
- GitHub (documentation and delivery)
- Google Flow (AI background visuals)

## Prompt Logic
Each prompt uses the same structure:
1. **Role:** the type of writer the model acts as
2. **Brief:** product, audience, problem, and voice
3. **Confirmed facts:** the only experience the model may use
4. **Task:** exactly what to produce
5. **Constraints:** what to avoid (invented facts, hype phrases, claims about
   other tools) and what to require (different structures, honest limits)
6. **Output format:** an exact structure so the content is production-ready

Workflow: hooks (5 angles) -> platform scripts (Problem-Solution-CTA, Honest
review, Mini-story) -> CTAs, captions, hashtags.

## Key Lessons From Testing
- Ad angles must match confirmed facts; an angle that needs an unconfirmed
  feeling makes the model guess.
- Variety must be requested explicitly (different structure, different first
  word, different CTA).
- Models miscount words and add facts, so limits and facts were checked by hand.
- Writing examples inside a prompt can lead to the model copying them.
- The final pack was human-edited, as in a real agency workflow.

## Reusable Template and Brand Types
`prompts/05-ugc-template.md` works for any brand: only the brand brief, the
tone profile, and the creator's confirmed experience change. It was tested on
a SaaS product (Canva, the main pack), a fictional D2C product, and a
fictional local business (`outputs/brand-type-demos/`).

## Repository Structure
- `docs/ad-brief.md`: product facts, audience, and confirmed experience
- `docs/notes.md`: test results, problems found, and decisions
- `prompts/01-02`: hook prompts (v1, v2)
- `prompts/03-04`: script prompts (v1, v2)
- `prompts/05-ugc-template.md`: reusable template
- `outputs/hooks-*.md`, `outputs/scripts-*.md`: raw AI outputs (`v1`, `v2`)
  and human-edited finals (`final`)
- `outputs/brand-type-demos/`: D2C and local business demos (fictional)
- `outputs/ugc-ad-content-pack.md`: the final content pack
