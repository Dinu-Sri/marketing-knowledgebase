# 02: GOOGLE SEARCH CONSOLE WORKFLOWS & QUICK WINS
*Ranked roughly by speed-to-result. [#N] = post caption, C# = carousel, R# = reel.*

---

## 2.1 Striking-distance keywords: page 2 → page 1 via internal links
**Steps** [#26, #43, C13, R14]:
1. GSC → Performance → Search results → tick **Average position**.
2. Date range: 28 days (or 3 months).
3. Sort queries by position, low → high.
4. Find queries at **positions 8–20** (some posts say 10–20) that have real impressions and that you *need* in the top 10.
5. Click the query → see which URL ranks.
6. Give the query, the URL and your **sitemap** to Claude with an internal-linking prompt.
7. Claude returns a table: source page | where to place the link (the exact sentence) | anchor text.
8. Add the links. This sends "piggyback authority" to the page. "Google just needs more signals."

Also have Claude check whether **cannibalisation** is the real problem first [#43]. Repeat weekly.

**Sweet-spot variant** [#63]: positions **3–5** are close to the top 3, "where 70%+ of clicks live." Compare against the competitor above you (see file 05).

---

## 2.2 The `site:` internal-link move (2 minutes, free) [#45, #53, #60, #70, #72, #95, #96]
1. Google: `site:yourwebsite.com "your keyword"`. This lists every page on your site that Google associates with the keyword.
2. The money page usually shows first; ignore it. Open 2–3 of the *other* pages.
3. Find the keyword on each and link it to the money page, using the keyword (or a descriptive phrase) as anchor text.
4. Do it on your top 5 money pages.

Result he claims: "Pages moved from position 12 to position 3 from this move alone."
- Google's documentation says anchor text helps people and Google understand what a page is about.
- If a **blog post outranks your service page**, Google is confused (cannibalisation). Point supporting pages at the service page. [#95]
- Redirect authority from non-converting pages to the pages built to convert on high-intent keywords. [#96]
- Anchor text should describe the page, never "click here". [#95]
- ⚠ Don't use the *same exact-match* anchor everywhere. In 2026 that's a manipulation red flag. [#108]

---

## 2.3 Under-linked pages (GSC Links report) [R23, C79]
1. GSC → **Links** → Internal links → sort low → high.
2. Copy the URL with the **fewest internal links**.
3. Performance → last 6 months → Add filter → Page → paste the URL.
4. Sort by impressions; take the query with the **highest impressions and lowest clicks**.
5. Give Claude the query, the URL and your sitemap. It lists the other pages that should link to this one.
6. Wait a couple of weeks and watch positions.

---

## 2.4 High impressions, low CTR → fix the title, not the ranking [#78, #19, C19]
1. GSC → Performance → last 3 months → tick **CTR** and **Average position**.
2. Filter Position < 10 (first-page results only).
3. Sort by impressions and scan CTR. Look for many impressions with **CTR < 2%**.
4. That's a **title tag problem**, "the fastest fix in SEO."
5. Give the page and keyword to Claude: ask for 5 title options and 3 meta descriptions built around what makes people click (**price, timeframe, city served**).

> "Same position. Double the clicks."

**Deeper version (Gemini + Claude)** [C19]: copy the query and URL into **Gemini**, which compares your page live against what ranks on Google. Paste Gemini's output into **Claude** with the second prompt, and Claude interviews you to rewrite the page.

**Title tag audit** [#86, #101]: View Source → Ctrl+F `<title>`, or use the Chrome extensions "Detailed SEO Extension" / "SEO Meta in 1 Click".
- Check each title: primary keyword included; **under 60 characters**; unique site-wide; matches search intent.
- Common errors: homepage titled "Home"; service pages titled "Our Services" (should be like "Emergency Drain Cleaning in Danbury, CT | Company"); location pages without the city; 92-character titles that get cut off; one identical default title site-wide.

---

## 2.5 Question queries you never answered (regex) [#31, #94]
1. GSC → Performance.
2. Ask Claude/ChatGPT for a **regex that filters queries to questions only** (e.g. `^(who|what|why|when|where|how|is|are|can|does|do|should|which)\b`).
3. Add filter → Query → **Custom (regex)** → paste.
4. Sort by impressions. High impressions with almost no clicks means people searching that question aren't finding the answer on your page.
5. Grab the ranking URL. Give Claude the question and URL: it reads your page and the top 3 competitors, finds the gaps, then **interviews you** to rewrite the page.

> "You didn't invent demand. You captured demand that was already yours."

---

## 2.6 GSC's natural-language Performance filters [#49]
Type a prompt and Google builds the filters for you. Three to run:
1. "Show me queries with local intent": local keywords you didn't know you rank for.
2. "Show me comparison and evaluation queries": buyers actively comparing.
3. "Show me queries with how, what, why, or where": questions to turn into blog posts or FAQ sections.

Then filter each by average position:
- **5–20** → optimise the existing page (put the queries in H2s, the FAQ and body copy).
- **20+** → the query probably needs its own dedicated page.

---

## 2.7 "Pages not indexed": don't panic [#61, #67, C67]
- Google ignores tag pages, filter URLs, pagination, empty archives and duplicates. That's Google doing its job.
- What matters is GSC → Pages → "Why pages aren't indexed" → **"Crawled – currently not indexed"**.
- Set rows to max → copy the URLs → Claude prompt sorts them into **KEEP & FIX / IGNORE / REVIEW** and prioritises.
- Typically about 1 in 10 is worth fixing (one example site had 16 fixes out of 1,000+).

---

## 2.8 Recovering from a spam or core update [#47]
1. GSC → Performance → custom range from the update start date to today → compare to the previous period.
2. Export CSV → upload to Claude → find the pages that were hit.
3. For each, take the title and target keyword and **rewrite it with your actual experience**.

"Mass AI content is what got hit. Quality over quantity."

---

## 2.9 Track social profiles in GSC [#85, #87]
1. Add Property → **URL prefix** → paste your Instagram (or other social) profile URL.
2. Verify via the HTML tag or Google Analytics. Data takes 2–3 days.

Use the data:
- Captions earning impressions are your winning topics.
- Queries at positions 8–20 → improve those captions, alt text and hashtags.
- Impressions with zero clicks → rewrite the caption's hook.
- Topics where Instagram outranks your site → write a blog post on them.

---

## 2.10 Submit for indexing
After publishing or updating a page, use GSC URL Inspection → Request indexing [#112].
