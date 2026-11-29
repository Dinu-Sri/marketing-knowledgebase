# 04: AI SEARCH VISIBILITY (ChatGPT, AI Overviews, Gemini)
*[#N] = post caption, C# = carousel, R# = reel*

---

## 4.1 Claim your ChatGPT business profile [#11, #12, C11, C10, R4]
1. Go to **chatgpt.com/business-hub**.
2. Type your business name. Select it, or click **Create** if it isn't listed.
3. Verify via a code sent to the **business phone**, or by adding a **TXT record to your DNS** (takes about 30 seconds).
4. Once it's processed, verify your identity with a **government ID** (a driver's licence is the most common).
5. Add and verify your email. Add **all** business information: category, description, what people should know. "Make it descriptive!"
6. Track the **Brand insights** (mentions, profile views, website clicks from ChatGPT) and the **Agent insights**. Check them every 28 days.
7. Optional features: review your business agent's guidelines before publishing it, and promote the agent across ChatGPT.

> "Be one of the first, before your competitors."

---

## 4.2 AI-footprint audit prompt: run this after claiming [R4, R7, #4, #7]
Paste into a new ChatGPT session (agent or "Work" mode works best):
> "Look at my business's AI footprint. Business name: […] Website: […] Town / service area: […] Main services: […]. Tell me: 1) what ChatGPT and other AI tools currently say about my business; 2) which websites, directories and review sites mention me; 3) which competitors show up instead of me and why; 4) a prioritised list of what I should do to increase my AI visibility (quick wins first)."

**Typical output** [R7, R0]:
- "Public discovery signals" (e.g. a Semrush agency rating, a Clutch profile found).
- A quick-win checklist, such as:
  - Correct your Clutch profile's service breakdown.
  - Standardise the business identity everywhere (address, founding date, contacts).
  - Fix your ProvenExpert and similar profiles.
  - Publish case studies that demonstrate each service.
- A "Who you're competing against" table showing where you overlap and why they get recommended.

Then screenshot your Business Hub numbers monthly to track progress.

---

## 4.3 Reverse-engineer the sources AI trusts [#9, C15, R9, R16, #0, #15]
1. Ask ChatGPT your money query, e.g. "best roofing contractor in [town]".
2. Open **Sources** to see the exact pages it pulled from. In his roofer example these were Angi "10 Best Roofers in Danbury", Expertise.com "17 Best…", a Thumbtack list, a GAF certified-contractor profile, BBB, and Birdeye reviews.
3. Follow-up prompt: turn the sources into a table (source name | URL | type | **priority High/Medium/Low** | action).
   - Rules: use only sources actually used. Directories and review sites that list businesses are **High** priority. Competitor websites → analyse.
   - Action options: Claim listing / Update listing (name, address, phone) / Request reviews / Pitch for inclusion.
4. ChatGPT can export this as a spreadsheet plus an **AI Visibility To-Do List**:
   - This week: review manufacturer listings (e.g. GAF); analyse the top competitor's local page; audit your GBP; request reviews; improve your city landing page with project details, warranty and FAQs.
   - This month: directory and review-site work.
   - Outreach: contact the publishers of "best-of" lists.

> "That's where you need to be in order to be the next one recommended."

---

## 4.4 Be present where AI already looks [#8, R8, #57, #77]
- ChatGPT and other AIs trust a set of high-authority sites. Spend an hour a week getting listed on at least 5 of them.
- Citation research he shows [R8]:
  - A June 2025 Profound study had G2 among ChatGPT's top-10 cited websites.
  - LinkedIn and G2 appear in the top-10 most-cited sources by AI tools.
  - Product Hunt launch pages are part of public web data.
- **Bing Places is critical:** ChatGPT's real-time web search uses Bing.
- **BBB, Yelp, Apple, Nextdoor:** trust signals for AI. Yelp also feeds Apple Maps.

---

## 4.5 What Google says about AI Overviews (his summary of the developers.google.com guide) [#56]
**Do:**
- Have a unique point of view.
- Follow foundational SEO best practices. Google's AI features are rooted in its core ranking and quality systems.

**Ignore:**
- llms.txt files.
- Special "AI schema". Structured data isn't required.
- Chunking content for AI.
- Inauthentic mentions.
- Rewriting content specifically for AI.

> Takeaway: "Effective SEO IS your AI Overview strategy." Many paid "AEO/GEO hacks" are the very tactics Google said to ignore.

⚠ This conflicts with his own advice to seek mentions and listings. Reconcile it this way: *authentic* listings and reviews are fine; *manufactured* mentions are not.

---

## 4.6 Measure AI referrals [#76, #81]
In Google Analytics 4, check referral traffic from AI sources to see which pages AI is recommending: chatgpt.com, perplexity.ai, gemini.google.com, copilot.microsoft.com and similar.

The usual setup is a GA4 exploration or report filtered by session source matching those domains. The reel shows the walkthrough; the exact steps weren't captioned.

---

## 4.7 AI Mode reality check [#109, #22]
- AI Mode is now the default for many queries. The goal shifts from ranking to **being the source AI pulls from**.
- Because of query fan-out, a page should answer the cluster of related questions, not just one keyword.
