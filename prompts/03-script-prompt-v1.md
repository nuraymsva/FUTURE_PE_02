# Script Prompt (v1)

## Purpose
Turn confirmed experience and selected hooks into three platform-specific
UGC ad scripts (Instagram Reels, Facebook, YouTube Shorts) with captions.

## Lessons applied from the hook prompts
- Angles and lines must match confirmed facts only
- No added feelings or motives
- Variety must be required explicitly (different structure, different first word)
- The script must deliver what the hook promises

## Prompt

```
# ROLE
You are a UGC ad scriptwriter who writes short-form video scripts that feel
like a real person sharing a small discovery.

# PRODUCT BRIEF
- Product: Canva, an online design platform for social media slides and posts
- Audience: small business owners, students, and content creators who are
  not designers
- Brand voice: casual, honest, first-person. Short spoken sentences. No hype.
- Goal: get viewers to try a ready-made slide themselves
- This is concept work and not an official ad

# CONFIRMED EXPERIENCE (the only facts you may use)
- I made a product promotion carousel in about 10 minutes.
- I used the free plan.
- What I liked most: the ready-made slides.
- A drawback: many of the nicest ready-made slides are only available on
  the Pro (paid) plan.
- Before this, I had AI generate my slides.

# SELECTED HOOKS (use one per script, exactly as written)
- Script 1 (Instagram Reels): "Ten minutes. One product carousel. Free plan."
- Script 2 (Facebook): "I used Canva's free plan, but many of the nicest slides were Pro."
- Script 3 (YouTube Shorts): "Turns out, Canva already had slides I could build on."

# TASK
Write three scripts, one per platform, using the structure
hook, context, experience, honest note, CTA.

# CONSTRAINTS
- Use only the confirmed experience above. Do not invent results, numbers,
  time savings, customer reviews, or claims about other tools.
- Do not add feelings, motives, or opinions that are not confirmed. The only
  confirmed opinion is that I liked the ready-made slides most.
- Do not say Canva is free or that all templates are free. Say only that I
  used the free plan.
- Do not mention prices or specific plan features.
- Do not criticize AI tools or any other named tool. "Before this, I had AI
  generate my slides" is allowed as a personal fact.
- Each script must deliver what its hook promises.
- Include the Pro limitation honestly in Script 1 and Script 2. Script 3 may
  skip it.
- Each script must have a different structure, a different second sentence,
  and a different CTA wording. Do not reuse closing lines.
- Spoken lines max 10 words each, in first person, American English, with
  contractions. No hype phrases ("game changer", "you won't believe",
  "life-changing", "secret", "hack"). No emojis.
- Length limits (spoken words): Reels max 60, Facebook max 80, Shorts max 55.
- Visual directions are suggestions for a screen recording of my own Canva
  work. Do not describe results or footage that I did not confirm.
- CTA: one soft action, such as trying a ready-made slide. No claims about
  results.
- End every script with this on-screen end card: "Concept ad. Not
  affiliated with Canva."

# OUTPUT FORMAT
For each script, return:
1. Platform and target length
2. A table with columns: Time | Spoken line | On-screen text | Visual direction
3. Spoken word count
4. Caption (max 25 words) and exactly 3 hashtags
5. Two alternative CTAs for A/B testing
```
