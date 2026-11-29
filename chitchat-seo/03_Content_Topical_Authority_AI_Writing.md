# 03: CONTENT, TOPICAL AUTHORITY & WRITING WITH AI (THE INTERVIEW METHOD)
*[#N] = post caption, C# = carousel, R# = reel*

---

## 3.1 What Google rewards in 2026 (his principles)
- **Topical authority:** answer *all* the questions buyers ask about your products and services (price, specifications, when to buy, when to replace) and link them together. [#22, R-1917999289380780]
- **Information gain and a unique point of view:** Google's own AI-features guidance says "Don't just recycle what others have already said or could easily be produced by a generative AI model." [#56, #84]
- **AI isn't the problem; AI without a human is.** $200/month "AI SEO" tools only rewrite what already exists: it works short-term, then the site gets punished. [#22, #66, #73]
- Google's AI-content guidance isn't anti-AI. The problem is **accuracy (hallucinations)**: fact-check everything before publishing. [#27, #34]
- **AI Overviews and AI Mode use query fan-out.** They run many related searches, so cover the target keyword *and* the surrounding customer questions. [#22]
- **Every era rewards real experts and punishes shortcuts.** "The tactic changes. The principle doesn't." [#92]
- **There is no secret: consistency.** Three fundamentals [#103]:
  1. Real content from real experience.
  2. Other people talking about you (reviews, mentions, podcasts, links).
  3. A clean, crawlable site with no broken links.

---

## 3.2 Finding topics: buyer-intent questions
- **QuestionFinder.io** (his own tool) [#29, #69, #74, #80, #90, R21]:
  1. Enter a core keyword or service and get the questions people actually ask Google and ChatGPT.
  2. Click "Generate Content Ideas" to get headlines plus briefs.
  - Example for "dental implants": how much are they · how long do they last · average price · does Medicare cover them · how long do they take · what type of dentist · how they work.
- **SEMrush Keyword Magic Tool:** filter by **Questions** and keep only questions a **high-intent buyer** would type. [#104, #110, #111]
- **Prioritise decision-stage questions** (asked while choosing who to hire): cost, cost breakdown, cheap vs premium, how long, which type. [#35, #36, C35]
- **Other sources:** GSC question queries (regex, file 02 §2.5) and competitor gaps (file 05).
- **Where each answer goes:** an FAQ on an existing service page, or a full blog post if it deserves one. Add service areas. [#102]

---

## 3.3 The interview method: his core content workflow
**Workflow** [#27, #29, #36, #55, #66, #73, #74, #80, #82, #100, #110, #112]:
1. **Research the SERP:** Google the question and copy the top 3 results into Claude (Research mode) [#82, #112], or start from a QuestionFinder brief.
2. **Outline:** Claude summarises the competitors, finds their gaps, and builds a competing outline: one H1 plus 5–7 H2s, keyword in every heading, no "Introduction"/"Conclusion" headings. Approve it before moving on.
3. **Interview:** a *new* prompt has Claude interview you **section by section, one question at a time**, pushing for specifics, examples and real job stories. "Answer like you're explaining to a customer at your kitchen table." If a section could have been written without you, it stops and asks a follow-up. [#73]
4. **Write:** Claude turns your answers into the article in your voice. No invented facts. Keyword in the first 100 words and every heading. Short paragraphs. Answer the question in the first section. End with a 3–5 question FAQ and a soft CTA. Add `[LINK: page]` placeholders.
5. **Internal links:** link every article back to the pages that convert (give Claude your money keywords and sitemap). "That last step is why traffic turns into leads." [#36, #110]
6. **Publish** and submit for indexing in GSC.

**Cadence:** 2–3 posts a week, or 1–2 hours a week. "Consistent execution beats sporadic effort." [#55, #29]

**Pre-publish test for any AI-written page** [#66, #73]:
- [ ] Your real experience is in it.
- [ ] The actual question is answered in the first paragraph.
- [ ] It says at least one thing nobody else ranking has said.

> "AI is the writer. The human is the source." "AI didn't write your page. It helped you get what's already in your head onto it."

**Results he cites:**
- A client ranking for 800+ / 1,000+ keywords in the top 3, holding steady through every spam update. [#27, #36]
- About $60K/month in traffic value from roughly 6,500 visitors on only 3,800 keywords. [#110]

---

## 3.4 Structure content for AI extraction [#109]
- **Authority over backlinks:** get cited, quoted and referenced; show up in industry conversations.
- **Structure for extraction:** clear subheadings, obvious key points, quotable claims. "Write like you're going to be quoted."
- **Stop obsessing over rankings:** half your traffic may come from AI summaries.

---

## 3.5 Outdated tactics to stop [#108]
1. **Exact-match anchor text everywhere:** now a red flag.
2. **Thin location pages** (50 city pages with only the city swapped).
3. **Over-optimised H1s** stuffed with the exact keyword.
4. **Mass AI content with no expertise** (the "double hit").

**Instead:** write for humans, build links that look natural, and create pages that deserve to exist.

---

## 3.6 Schema note [#98, #56]
- Google says structured data isn't required for generative AI search and that it ignores llms.txt.
- His own practice: he still adds **FAQ schema** because "Google doesn't care about FAQ schema anymore, but LLMs do."
- Treat the two as a disagreement between Google's guidance and his practice, and test it on your own site.
