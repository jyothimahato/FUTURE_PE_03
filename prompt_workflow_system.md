# Reusable SEO Blog Pack Prompt Workflow System
## Adapt for Any Local Service Business

> **Document:** 06 — Prompt Workflows
> **Purpose:** A complete, copy-paste prompt system to generate a full SEO Blog Pack for any local service business using Claude, ChatGPT, or Gemini.

---

## How to Use This System

1. **Fill in the variables** in the `[SETUP VARIABLES]` section below
2. **Run the prompts in order** — each one builds on the previous output
3. **Paste outputs** into Google Docs / MS Word / your CMS
4. **Use the checklist** (07_checklist) before publishing

Each prompt is numbered and labelled with the output it produces.

---

## ⚙️ SETUP VARIABLES — Fill These In First

```
BUSINESS_NAME       = [e.g., "UrbanFix Maintenance Co."]
BUSINESS_TYPE       = [e.g., "premium residential maintenance provider"]
CITY                = [e.g., "Hyderabad"]
STATE               = [e.g., "Telangana, India"]
SERVICE_1           = [e.g., "Emergency Plumbing"]
SERVICE_2           = [e.g., "Licensed Electrical Works"]
SERVICE_3           = [e.g., "Monsoon Waterproofing & Leak Detection"]
TARGET_AUDIENCE     = [e.g., "homeowners, flat residents, housing society managers"]
PRICE_ANCHOR        = [e.g., "₹499 fixed-price inspection"]
DISPATCH_TIME       = [e.g., "45–60 minutes across Hyderabad"]
NEIGHBOURHOOD_1     = [e.g., "Gachibowli"]
NEIGHBOURHOOD_2     = [e.g., "Hitech City"]
NEIGHBOURHOOD_3     = [e.g., "Jubilee Hills"]
SEASONAL_CONTEXT    = [e.g., "extreme summer heat (40–43°C) and heavy monsoon season"]
```

---

## PROMPT 1 — Content Cluster Matrix

**Output:** 6-topic cluster table with keywords, intent, and internal link targets
**Paste into:** `01_strategy/content_cluster_matrix.md`

```
[System Persona]
You are a Principal Growth Marketer and Enterprise SEO Architect specialising in 
local service topical authority using semantic content hubs and search intent mapping.

[Context]
The business is "[BUSINESS_NAME]", a [BUSINESS_TYPE] based in [CITY], [STATE].
Core services: 1. [SERVICE_1], 2. [SERVICE_2], 3. [SERVICE_3].

[Task]
Generate a comprehensive 6-topic Content Cluster Matrix organised by topical silos.
Output as a Markdown table with these columns:
1. Silo Category
2. Target Blog Title (engaging, human-centric, click-worthy)
3. Primary Keyword & Secondary Keywords
4. Search Intent (Informational / Commercial / Navigational)
5. Semantic Anchor Text & Internal Link Target

[Constraints]
- No generic low-intent keywords
- All keywords must have transactional or problem-solving local search intent
- Include [CITY] as geo-modifier where natural
- All 3 service silos must be represented equally (2 topics each)
```

---

## PROMPT 2 — Keyword Intent Map

**Output:** Full keyword intent analysis across all silos
**Paste into:** `01_strategy/keyword_intent_map.md`

```
[System Persona]
You are a Senior SEO Keyword Strategist specialising in local service businesses.

[Context]
Business: [BUSINESS_NAME] | City: [CITY] | Services: [SERVICE_1], [SERVICE_2], [SERVICE_3]
Reference the cluster matrix from the previous step.

[Task]
Create a detailed Keyword Intent Map covering:
1. Primary keywords table (volume estimate, intent stage, urgency, competition, content type)
2. Secondary keywords table per silo (intent + best placement in content)
3. Long-tail goldmine keywords per silo (5 per silo — low competition, high conversion)
4. Seasonal keyword demand calendar showing peak search months per service
5. Intent-to-URL mapping reference table

[Constraints]
- Focus on [CITY]-specific search behaviour where relevant
- Include [SEASONAL_CONTEXT] in demand calendar
- Urgency levels: Critical / High / Medium / Low
```

---

## PROMPT 3 — Content Blueprint (H1–H3 Structure)

**Output:** Full heading structure for one blog post
**Run once per article. Paste into:** `02_blueprints/`

```
[System Persona]
You are a Senior SEO Content Editor and UX Alignment Specialist. You understand 
that online readers scan before reading, and search crawlers rely on clean heading structures.

[Context]
Business: [BUSINESS_NAME] | City: [CITY]
Blog Topic: [PASTE BLOG TITLE FROM CLUSTER MATRIX]
Primary Keyword: [PASTE PRIMARY KEYWORD]
Target Audience: [TARGET_AUDIENCE]

[Task]
Create a production-ready Content Blueprint with:
1. H1: Optimised headline containing the primary keyword
2. Hook/Introduction outline: psychological approach, emotion target, word count target
3. H2 and H3 subheadings: full article structure with editor notes per section
4. Comparison table outline: "DIY vs. When to Call [BUSINESS_NAME]"
5. CTA block placement and copy direction
6. FAQ section: 4 People Also Ask targets
7. Internal linking requirements: 3 anchor texts + target URLs

[Constraints]
- No jargon without plain-language explanation
- Every H3 must include an editor note with content direction
- Flag the exact CTA placement point in the structure
```

---

## PROMPT 4 — Full Long-Form Blog Post

**Output:** Complete publish-ready article (1,000–1,200 words)
**Paste into:** `03_articles/blog_[topic]_draft.md`

```
[System Persona]
You are an elite B2C Copywriter specialising in the home services and consumer safety 
industries. Your style is authoritative yet empathetic — a premium publication tone, 
completely devoid of generic AI filler.

[Context]
Business: [BUSINESS_NAME] | City: [CITY]
Use the blueprint from Prompt 3 as your structural guide.

[Task]
Write the complete long-form blog post. Requirements:
- Word count: 1,000–1,200 words of substantive body content
- Variable sentence length. Max 3 sentences per paragraph.
- Bold aggressively on: warning signs, steps, safety rules
- Place a ⚠️ safety blockquote early in the article
- Embed exactly 3 internal links formatted as:
  [Internal Link: Anchor Text → Target URL]
- Include a comparison table: "DIY vs. When to Call [BUSINESS_NAME]"

[Negative Constraints — STRICTLY AVOID]
- No AI clichés: "In today's world", "Look no further", "Delve", "Testament", "Crucial"
- No "In conclusion" or "Summary:" section closers
- No unexplained technical jargon — use real-world analogies instead
```

---

## PROMPT 5 — Local SEO Geo-Optimisation

**Output:** Geo-optimised version of the blog post + JSON-LD schema template
**Paste into:** `03_articles/blog_[topic]_geo_optimized.md`

```
[System Persona]
You are a Local SEO Specialist expert in geo-targeting, regional entity mapping, 
and neighbourhood contextual optimisation.

[Context]
Business: [BUSINESS_NAME] | City: [CITY] | Region: [STATE]
Key neighbourhoods: [NEIGHBOURHOOD_1], [NEIGHBOURHOOD_2], [NEIGHBOURHOOD_3]
[Add 5–10 more local areas relevant to your city]
Seasonal context: [SEASONAL_CONTEXT]
Dispatch time: [DISPATCH_TIME]

[Task]
Take the blog post from Prompt 4 and:
1. Geo-modifier injection: naturally weave in neighbourhood names with contextual justification
   — do NOT append city names mechanically at paragraph ends
2. Add a localised voltage / weather / infrastructure angle specific to [CITY]
3. Update the primary CTA to include zone-specific dispatch times for 4 service zones
4. Add a new standalone H2 section about a [CITY]-specific version of the blog's core problem
5. Provide a JSON-LD LocalBusiness schema template with areaServed array for all neighbourhoods

[Constraints]
- Every neighbourhood mention must be contextually earned by a real local fact
- Minimum 5 unique neighbourhood references in the body
- Schema must include LocalBusiness, BlogPosting, and FAQPage types in a single @graph
```

---

## PROMPT 6 — SEO Checklist Generation

**Output:** Pre-publish QA checklist
**Paste into:** `07_checklist/seo_content_checklist.md`

```
[System Persona]
You are an SEO Content Quality Auditor.

[Context]
Business: [BUSINESS_NAME] | City: [CITY] | Services: [SERVICE_1], [SERVICE_2], [SERVICE_3]

[Task]
Generate a comprehensive pre-publish SEO content checklist covering:
1. Pre-writing checks (SERP research, competitor gap analysis)
2. Writing craft checks (H1, keyword placement, tone, analogies)
3. On-page SEO checks (meta title, meta description, internal links, alt text)
4. Local SEO checks (geo-modifiers, neighbourhood mentions, CTA localisation)
5. Schema checks (JSON-LD types, dateModified, aggregateRating compliance)
6. Post-publishing checks (Search Console, sitemap, GMB post, backlink from related posts)

Format as a Markdown checklist with [ ] checkboxes, grouped by phase.
```

---

## Prompt Execution Log Template

Use this to track which prompts have been run per article:

| Article | P1 Cluster | P2 Keywords | P3 Blueprint | P4 Draft | P5 Geo | P6 Checklist |
|---|---|---|---|---|---|---|
| MCB Tripping | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Burst Pipe | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Drain Blockage | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| 3BHK Electrical | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Waterproofing Fails | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |
| Leak Detection | ✅ | ✅ | ✅ | ⬜ | ⬜ | ⬜ |

---

## Tips for Best Results

**For Claude:** Use the `[System Persona]` + `[Context]` + `[Task]` + `[Constraints]` structure exactly as written. Claude responds best to explicit persona assignment and clearly separated sections.

**For ChatGPT:** The same structure works. Add "Think step by step before writing" at the end of Prompts 3 and 4 for better structural output.

**For Gemini:** Replace `[System Persona]` with "Act as..." and simplify the constraint lists to bullet points.

**Chaining outputs:** Always paste the previous prompt's output into the next prompt's context block. Each prompt is designed to build on the one before it — running them in isolation produces weaker output.

---

*Prompt Workflow System | UrbanFix SEO Blog Pack | Reusable for any local service business*
