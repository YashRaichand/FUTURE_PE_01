# AI Website Copy Generator for Local Businesses

> Prompt Engineering Task 1 (2026) — Future Interns  
> Built with Claude (Anthropic) · Structured prompts · Ready-to-publish outputs

---

## Business Chosen

**Glow Salon Patna**  
Type: Salon / Spa  
Location: Patna, Bihar, India  
Tone: Friendly & warm

A mid-range urban salon serving working professionals, college students, and bridal clients in Patna city. The business does not have a website; all bookings come through word-of-mouth and WhatsApp. This project delivers a complete website copy set they can use immediately.

---

## What's in This Repo

```
ai-website-copy-generator/
├── prompts/
│   ├── homepage-prompt.md       ← Structured prompt for homepage copy
│   ├── services-prompt.md       ← Services page prompt
│   ├── cta-prompt.md            ← CTA sections prompt
│   ├── about-prompt.md          ← About Us prompt
│   └── prompt-system.md         ← Full reusable prompt framework
├── outputs/
│   ├── homepage-copy.md         ← Generated homepage copy
│   ├── services-copy.md         ← Generated services page
│   ├── cta-copy.md              ← Generated CTA sections
│   ├── about-copy.md            ← Generated About Us page
│   └── full-website-copy.md     ← Complete copy in one file
├── docs/
│   └── how-to-use.md            ← Guide for adapting prompts to any business
└── README.md
```

---

## Prompt Logic

Each prompt is built around a 5-variable template:

| Variable | Purpose |
|---|---|
| `{business_name}` | Personalizes every section |
| `{business_type}` | Selects relevant services, vocabulary, tone defaults |
| `{location}` | Makes copy feel local; builds trust with city-specific audiences |
| `{tone}` | Controls register: friendly / professional / energetic / calm |
| `{usp}` | Optional override for specific services or differentiators |

**Anti-generic rules baked into every prompt:**
- Explicitly bans AI clichés ("seamless experience", "dedicated team", "holistic approach")
- Requires specific numbers, local references, and named services
- Requests realistic price indicators for trust
- Separates headline / sub-headline / CTA as distinct copywriting functions

---

## Tool Used

- **Claude (claude-sonnet-4-6)** via the Anthropic API
- Prompts tested in claude.ai and via direct API calls
- Output reviewed and lightly edited for local accuracy

---

## How to Adapt for Another Business

1. Copy any prompt from `/prompts/`
2. Replace the 5 variables with your client's details
3. Run in Claude, ChatGPT, or Gemini
4. Review output — adjust tone/USP variables if needed
5. Paste directly into Framer AI, Lovable, or Webflow

The prompt system is designed to be reusable across business types. See `docs/how-to-use.md` for a step-by-step walkthrough.

---

## Learn & Earn

This copy set was designed to be shown directly to Glow Salon Patna as a free sample. The conversation points:

1. "Here's how your homepage could look — clear headline, services explained simply, one booking CTA."
2. "This took 15 minutes with AI. A copywriter would charge ₹5,000–₹15,000 for the same."
3. Offer: set up the copy on a Framer or Webflow site for ₹3,000–₹8,000, with monthly content updates.

---

*Made as part of the Future Interns Prompt Engineering Task 2026*
