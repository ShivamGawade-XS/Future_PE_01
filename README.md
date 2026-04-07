# Future_PE_01 — AI Website Copy Generator for Local Businesses

**Internship:** Future Interns | Prompt Engineering Track  
**Task:** 01  
**Intern:** Shivam Gawade

---

## What This Task Is About

For this task I had to generate complete website copy for a local business using AI tools and prompt engineering. I chose a salon business because it's a common local business type and I could easily think about what a real client would want.

The business I created copy for is **GlowHaus Salon & Spa** — a mid-range salon in Mumbai targeting working professionals.

The copy covers three main sections:
- Homepage (hero, about, why us, testimonials, CTA)
- Services page (hair, skin, nails & spa)
- Contact / CTA section (booking, FAQ, WhatsApp CTA)

---

## Tools Used

- Claude (claude.ai) — main AI tool for generating copy
- GitHub — documentation and submission
- Google Docs — drafting and reviewing before finalising

---

## How I Approached It

Before writing any prompts I spent some time thinking about what the business actually needs. A lot of AI-generated copy sounds the same — so I tried to make the prompts specific enough that the output would sound like it was written for this particular salon, not just any salon.

I also wrote a tone guide first (see `docs/tone_and_voice_guide.md`) so all my prompts had a consistent voice to work from. That helped a lot with keeping the copy consistent across sections.

For each section I ran 2-3 versions of the prompt before settling on the final output. The prompt files show the earlier attempts too, not just the final ones.

---

## Folder Structure

```
Future_PE_01/
├── README.md
├── docs/
│   └── tone_and_voice_guide.md
├── prompts/
│   ├── 01_homepage_prompts.md
│   ├── 02_services_prompts.md
│   └── 03_cta_contact_prompts.md
└── outputs/
    ├── homepage_copy.md
    ├── services_copy.md
    └── cta_contact_copy.md
```

---

## Business Details

| | |
|---|---|
| Business Name | GlowHaus Salon & Spa |
| Location | Mumbai |
| Target Audience | Working professionals, 22–40 |
| Services | Hair, Skin, Nails, Spa |
| Tone | Friendly, modern, approachable |

---

## What I Learned

- Being specific in prompts makes a big difference. Vague prompts give vague output.
- Telling the AI what NOT to write (avoid clichés, avoid certain words) actually works well.
- Writing a tone guide before prompting saved a lot of back-and-forth later.
- Breaking the copy into small sections worked better than asking for everything at once.

---

## Output Summary

| Section | Approx. Words |
|---|---|
| Homepage | ~420 |
| Services | ~380 |
| CTA & Contact | ~180 |
| Total | ~980 |
