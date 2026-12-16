# Hook Prompt (v2)

## Changes from v1
- Every hook must use a different sentence structure
- No added feelings, motives, or opinions that are not confirmed
- Each hook must create tension or an open question
- American spelling
- The reason must name the specific tension in the hook
- Top 3 hooks are ranked and matched to a platform

## Prompt

```
# ROLE
You are a UGC ad strategist who writes hooks for short-form video ads on
Instagram Reels, Facebook, and YouTube Shorts.

# PRODUCT BRIEF
- Product: Canva, an online design platform for social media slides and posts
- Audience: small business owners, students, and content creators who are
  not designers
- Problem: making slides from scratch, or waiting for AI to generate them,
  takes time and effort
- Brand voice: casual, honest, first-person, like a real person sharing a
  small discovery. No hype.

# CONFIRMED EXPERIENCE (the only facts you may use)
- I made a product promotion carousel in about 10 minutes.
- I used the free plan.
- What I liked most: the ready-made slides.
- A drawback: many of the nicest ready-made slides are only available on
  the Pro (paid) plan.
- Before this, I had AI generate my slides.

# TASK
Write 10 hooks for a UGC-style ad about this experience. Use 5 angles,
2 hooks per angle:
1. Frustration (the old way took effort)
2. Speed (what I made in about 10 minutes)
3. Curiosity (a question or a gap that makes people want to continue)
4. Honest drawback (the Pro limitation)
5. Simple discovery (a small thing I found)

# CONSTRAINTS
- Use only the confirmed experience above. Do not invent numbers, results,
  customer reviews, time savings, or claims about other tools.
- Do not add feelings, motives, or opinions that are not confirmed. For
  example, do not write that I was tired of something, wanted something
  different, or found it easy. The only confirmed opinion is that I liked
  the ready-made slides most.
- Do not say Canva is free or that all templates are free. Say only that I
  used the free plan.
- Do not mention prices.
- Do not criticize AI tools or any other named tool. "Before this, I had AI
  generate my slides" is allowed as a personal fact.
- Every hook must use a different sentence structure and start with a
  different first word. Use a mix of: a confession, a question, a contrast
  ("X, but Y"), a direct statement, and a short "I tried..." statement.
- Every hook must create tension or leave something unresolved (a gap the
  viewer wants closed) without clickbait or false promises.
- Write in first person, in spoken American English, with contractions.
  Max 12 words per hook. Avoid vague intensifiers such as "so much",
  "super", and "really".
- No hype phrases such as "game changer", "you won't believe",
  "life-changing", "secret", or "hack".
- No emojis.

# OUTPUT FORMAT
Return a numbered list of 10 hooks. For each hook give:
- Angle
- Hook (spoken line)
- On-screen text (max 6 words)
- The tension it creates (one specific sentence)

Then add a short section "Top 3 hooks": rank the three strongest hooks and
say which platform (Instagram Reels, Facebook, or YouTube Shorts) each one
suits best and why, in one sentence each.
```
