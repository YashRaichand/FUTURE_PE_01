# Prompt System — AI Website Copy Generator

A structured, reusable prompt framework for generating professional website copy for any local business.

---

## The 5-Variable Template

Every prompt in this system uses the same five inputs:

```
BUSINESS_NAME   = "Glow Salon Patna"
BUSINESS_TYPE   = "salon / spa"
LOCATION        = "Patna, Bihar"
TONE            = "friendly and warm"
USP             = "bridal makeup, hair spa, nail art, certified stylists, walk-in welcome"
```

Swap these five values → get copy for a completely different client.

---

## Prompt 1: Homepage Copy

```
You are a professional website copywriter. Write homepage copy for "{BUSINESS_NAME}", 
a {BUSINESS_TYPE} located in {LOCATION}.

Tone: {TONE}
Key services/USPs: {USP}

Generate the following clearly labeled sections:

HEADLINE — A punchy, benefit-driven headline (max 10 words). No generic phrases 
like "Welcome to" or "Your #1".

SUB-HEADLINE — One sentence clarifying who this is for and the core benefit.

INTRO PARAGRAPH — 2-3 sentences that build trust and paint a picture of the 
experience. Must feel local and specific.

SOCIAL PROOF LINE — One short line that signals credibility (years of experience, 
number of clients, certifications). Use realistic numbers.

HERO CTA BUTTON TEXT — 3-6 words for the main button.

Be specific to {LOCATION}. Avoid AI clichés like "dedicated team", "holistic 
approach", "seamless experience". Sound human.
```

---

## Prompt 2: Services Page

```
You are a professional website copywriter. Write a services page for "{BUSINESS_NAME}", 
a {BUSINESS_TYPE} in {LOCATION}.

Tone: {TONE}
Key services/USPs: {USP}

Generate 4-5 service entries. For each, use this structure:

SERVICE NAME
Short description (2 sentences max): what it is, who it's for, one specific benefit.
Price range or time indicator (e.g. "Starting at ₹499" or "45-minute session").

Make the services feel real, local, and specific. Avoid vague descriptions like 
"comprehensive solutions" or "tailored to your needs". 

End with a short "Why choose us" section (3 bullet points, one line each).
```

---

## Prompt 3: CTA Sections

```
You are a professional website copywriter. Write 3 different CTA sections for 
"{BUSINESS_NAME}", a {BUSINESS_TYPE} in {LOCATION}.

Tone: {TONE}

CTA 1 — BOOKING / CONTACT
Heading + 1 sentence + button text. Focus on ease of booking.

CTA 2 — TRUST / SOCIAL PROOF
Heading + 2 sentences with a specific trust signal (e.g. "500+ happy clients", 
"5★ on Google", "10 years serving Patna families"). Include a button.

CTA 3 — URGENCY / LOCATION-BASED
Heading + 1 sentence referencing the local area or a limited offer. Button text.

Keep every CTA distinct in purpose. No filler. Button text should be action verbs.
```

---

## Prompt 4: About Us

```
You are a professional website copywriter. Write an "About Us" page for 
"{BUSINESS_NAME}", a {BUSINESS_TYPE} in {LOCATION}.

Tone: {TONE}

Structure:

ABOUT HEADLINE — 6-10 words that say more than "About Us"

OUR STORY — 2 paragraphs. First: the founder's motivation / how it started 
(invent a believable backstory rooted in {LOCATION}). Second: what makes this 
business different from others in the area.

OUR VALUES — 3 short values (name + 1-sentence explanation each)

MEET THE TEAM LINE — One warm, human sentence inviting customers to visit.

Sound personal, rooted in the local community. Avoid corporate language.
```

---

## Anti-Cliché Rules (Add to Any Prompt)

Add this block to any prompt to enforce quality:

```
FORBIDDEN PHRASES — never use:
- "seamless experience"
- "dedicated team"  
- "holistic approach"
- "leverage"
- "state-of-the-art"
- "world-class"
- "cutting-edge"
- "passionate about"
- "solutions"
- "at the end of the day"

Instead, be specific: name the service, name the benefit, name the city.
```

---

## Tone Guide

| Business Type | Recommended Tone | Key Words to Use |
|---|---|---|
| Salon / Spa | Friendly and warm | "you deserve", "feel like yourself", "your moment" |
| Cafe / Restaurant | Casual and inviting | "come as you are", "made with care", "see you soon" |
| Clinic / Diagnostic | Professional and trustworthy | "accurate", "on time", "our doctors", "your health" |
| Coaching Center | Confident and encouraging | "your potential", "results", "our students", "cracked" |
| Agency / Freelancer | Direct and capable | "we build", "delivered in X days", "past work", "let's talk" |
| Gym / Fitness | Energetic and motivating | "your first rep", "show up", "stronger every week" |

---

## Reuse Checklist

Before sending a prompt, verify:
- [ ] Business name is specific (not "XYZ Business")
- [ ] Location is exact (city + state or neighborhood)
- [ ] Tone matches the business category
- [ ] USP field has at least 2-3 real services or differentiators
- [ ] Anti-cliché rules are included or the model is instructed to avoid them
- [ ] You've asked for specific price ranges or time indicators (builds trust)
