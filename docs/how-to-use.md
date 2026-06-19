# How to Use This Prompt System for Any Business

A step-by-step guide for web agencies, freelancers, and interns using these prompts to generate copy for real clients.

---

## Step 1: Gather the 5 Inputs

Before opening Claude, collect these from your client (or look them up):

| Input | What to Ask / Find |
|---|---|
| Business name | Exact trading name including location tag if they use one |
| Business type | Salon, cafe, clinic, coaching, gym, agency, etc. |
| Location | City + neighbourhood if possible (e.g. "Kankarbagh, Patna") |
| Tone | Match to business type using the Tone Guide in `prompt-system.md` |
| USPs | Ask: "What do you do that others nearby don't?" or check their WhatsApp bio |

---

## Step 2: Pick Your Section

Start with the **homepage** — it's the most valuable and easiest to show a client.

Order of priority:
1. Homepage copy (headline, sub-headline, intro, CTA)
2. Services page (most content, most questions answered)
3. CTA sections (these go everywhere on the site)
4. About Us (personal, builds trust)

---

## Step 3: Run the Prompt

Open [claude.ai](https://claude.ai) or your API tool of choice.

Paste the relevant prompt from `/prompts/`, fill in the 5 variables, and run.

If the output feels generic, add this line to your prompt:
```
Be hyper-specific to {LOCATION}. Mention local context where relevant. 
Avoid any phrase that could appear on a competitor's site.
```

---

## Step 4: Review the Output

Check for:
- [ ] Does the headline say something specific, or is it vague?
- [ ] Are the service names real (not "Service 1", "Our Solutions")?
- [ ] Does any sentence contain a forbidden cliché? (see `prompt-system.md`)
- [ ] Are price ranges included? (trust-builders for local audiences)
- [ ] Does it read like a human wrote it, or does it feel mechanical?

If output quality is low, adjust the `USP` field with more detail and regenerate.

---

## Step 5: Deliver to the Client

Format the output as:
- A Google Doc (easy for clients to comment on)
- A PDF with the business's logo on the cover
- Directly pasted into Framer AI / Lovable / Webflow if you're building the site

When presenting:
- Show the headline first — it's the most visually striking change
- Compare their current website (or lack of one) to the new copy
- Explain the CTA logic: why one clear button beats five confusing links

---

## Pricing Reference (India Market, 2026)

| Deliverable | Suggested Price |
|---|---|
| Homepage copy only | ₹1,500 – ₹3,000 |
| Full copy set (all sections) | ₹4,000 – ₹8,000 |
| Copy + basic Framer/Webflow site | ₹8,000 – ₹20,000 |
| Monthly content updates | ₹1,500 – ₹3,000/month |

These are starting rates for local businesses. Adjust based on city, business size, and your experience.

---

## Common Issues & Fixes

| Problem | Fix |
|---|---|
| Copy feels generic | Add more to the USP field; mention specific services by name |
| Too formal for a salon/cafe | Change tone to "casual and warm"; add a line: "Write like you're texting a friend who happens to be a copywriter" |
| Too casual for a clinic | Change tone to "professional and reassuring"; remove "you deserve" type phrases |
| Output too long | Add: "Keep each section under 50 words unless specified" |
| Prices feel off | Specify in prompt: "Use realistic pricing for a mid-range {TYPE} in {CITY}" |

---

*This guide is part of the AI Website Copy Generator project — Future Interns Prompt Engineering Task 2026*
