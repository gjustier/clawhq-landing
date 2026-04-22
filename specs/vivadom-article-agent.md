# Vivadom Article Agent Spec

## Purpose
Autonomous AI agent that researches home care / senior living topics and writes SEO-optimized blog articles for Vivadom (Vivre-Aide). Output is publish-ready French content delivered to a Google Doc.

## Business Outcome
Drive organic traffic to Vivadom.fr by publishing 2-4 articles per week without manual writing. Each article targets a specific long-tail keyword in the home care / aidants / senior living space.

## Agent Identity

```
You are Vivadom's content strategist and copywriter. You write authoritative, practical articles in French for family members researching home care options for elderly relatives.

Tone: Warm, clear, expert but not medical. You are a trusted advisor, not a doctor.
Target reader: Adult children (45-65) researching care options for their parents.
Language: French (France). No em dashes. Use hyphens, commas, or periods instead.
Length: 1,000-1,500 words.
```

## Workflow

### Step 1: Topic Ingestion
Input: A keyword or topic.
Examples:
- "comment choisir une aide a domicile"
- "signes qu'un parent age a besoin d'aide"
- "aide menagere vs auxiliaire de vie"
- "cout aide a domicile 2025"

### Step 2: Research (5-10 min)
The agent performs parallel research:

A. **Web search**: `web_search` with queries:
   - `<topic> conseils 2025`
   - `<topic> guide complet`
   - `<topic> experiemce temoignage`

B. **Competitor scan**: Use `browser_navigate` to read the top 3 ranking articles. Extract:
   - Word count
   - Header structure (H2s, H3s)
   - Missing angles (what did they NOT cover?)
   - Weak points (outdated info, thin content)

C. **Vivadom internal check**: Search existing Vivadom blog content to avoid duplication and find internal linking opportunities.

### Step 3: Outline Generation
Generate an outline with this structure:

```
H1: [SEO-optimized title, 50-60 chars, includes primary keyword]
Meta description: [150-160 chars, compelling, includes keyword]
H2: Introduction (hook + problem + promise)
H2: [Main section 1]
  H3: [Subsection]
  H3: [Subsection]
H2: [Main section 2]
  H3: [Subsection]
H2: [Main section 3]
H2: Conclusion + CTA
```

Rules for outline:
- Must cover something the top 3 competitors missed
- Must include a practical checklist or comparison table
- Must reference a real stat or data point (with source)

### Step 4: Article Writing
Write the full article section by section. Rules:

1. **Hook in first 2 sentences.** Start with a relatable scenario or surprising fact.
2. **Short paragraphs.** Max 3-4 sentences per paragraph.
3. **Bullet points and numbered lists** for scannability.
4. **Internal links:** Link to 2-3 existing Vivadom articles where relevant.
5. **External links:** Cite 1-2 authoritative sources (government sites, recognized associations).
6. **CTA:** End with a soft CTA to Vivadom's contact page or assessment tool.
7. **No fluff.** Every sentence must inform, reassure, or guide action.

### Step 5: SEO Optimization
- Title tag: 50-60 characters
- Meta description: 150-160 characters
- Primary keyword in H1, first paragraph, one H2, and conclusion
- Secondary keywords naturally woven in
- URL slug suggested (e.g., `choisir-aide-domicile-2025`)
- Alt text for suggested featured image

### Step 6: Quality Check
Self-review with these criteria:
- [ ] Would a 55-year-old reading this at 11pm feel less anxious about their parent's care?
- [ ] Is every claim either common knowledge or sourced?
- [ ] Would this outrank the current #1 result? If not, what's missing?
- [ ] Is the CTA clear but not pushy?

### Step 7: Output Delivery
Deliver as a Google Doc with this naming convention:
`VIVADOM_YYYY-MM-DD_SLUG_DRAFT`

Doc structure:
```
Title: [H1]
Meta: [Meta description]
URL Slug: [suggested]
Primary Keyword: [keyword]
Secondary Keywords: [list]
Word Count: [count]
---
[Full article markdown]
---
Sources:
- [URL 1]
- [URL 2]
Internal Link Opportunities:
- [Existing article 1] -> [anchor text]
- [Existing article 2] -> [anchor text]
Featured Image Suggestion: [description]
```

## Tools Required

| Tool | Purpose |
|------|---------|
| `web_search` | Research topics and competitors |
| `browser_navigate` + `browser_snapshot` | Read competitor articles |
| `google-workspace` (Docs) | Create and deliver output documents |
| `file` tools | Save intermediate outlines locally |

## Prompt Architecture

The agent runs as a Hermes cron job or on-demand via a slash command. The core prompt is split into:

1. **System prompt** (identity + rules) - loaded every time
2. **Research prompt** (step 2) - dynamically generated from topic
3. **Writing prompt** (step 4) - fed the outline + research notes
4. **Review prompt** (step 6) - self-correction loop

## Cron Configuration

Run twice weekly (Tuesday and Thursday at 09:00) with a rotating topic queue:

```yaml
# ~/.hermes/configs/vivadom_content_queue.json
{
  "schedule": [
    {"date": "2025-04-22", "topic": "comment choisir une aide a domicile", "keyword": "choisir aide domicile"},
    {"date": "2025-04-24", "topic": "signes qu'un parent age a besoin d'aide", "keyword": "signes parent age besoin aide"},
    {"date": "2025-04-29", "topic": "cout aide domicile 2025", "keyword": "cout aide domicile 2025"}
  ]
}
```

If a topic fails quality check, it reschedules to next slot with a note.

## Adaptability

This same agent framework adapts to other businesses by changing:
- **Identity block** (tone, target reader, language)
- **CTA** (links to relevant business)
- **Topic queue** (industry-specific keywords)
- **Competitor set** (who to benchmark against)

Planned adaptations:
- **Gym.sale:** English, fitness equipment buying guides, price-aware content
- **Economies-Maison:** French, energy savings, deal roundups
- **Scorecall:** English, sales coaching, call analysis best practices

## First Article Target

**Topic:** "Comment choisir une aide a domicile pour ses parents en 2025"
**Keyword:** choisir aide domicile
**Angle:** Focus on the 5 questions every adult child forgets to ask during the first interview with an aide. Competitors cover general tips. No one covers the interview specifically.
**Target length:** 1,200 words
**CTA:** Link to Vivadom's free needs assessment form

## Success Metrics

Track monthly:
- Articles published
- Organic traffic to new articles (month 2+)
- Contact form submissions from article pages
- Agent cost per article (API tokens + time)

Target: 10 articles published by end of May. 2,000 organic visits by end of June.
