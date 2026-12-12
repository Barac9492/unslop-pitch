---
name: unslop-pitch
description: A positioning and pitch pass for vibecoded landing pages, SaaS sites and apps, read through the eyes of a first-time buyer and an early-stage investor. Checks 5-second clarity, positioning and wedge, proof and trust, and offer/pricing/CTA friction, writes a before/after rewrite, then applies the approved copy and section order in code without breaking the layout. Pairs with UI unslop skills, which fix how a page looks; this fixes what it says and why anyone should care. Use when the user asks to sharpen positioning, rewrite landing page copy, fix the hero, make a site convert, prep a launch page, or when a page says things like "supercharge", "revolutionize", "seamless AI-powered platform", "trusted by 10,000+ teams" or "unlock the future". Works on a codebase or a live URL.
license: MIT
metadata:
  author: Ethan Cho
  x: https://x.com/EthanChoMR
---

# Unslop Pitch

UI tools remove the visual tells of AI-made pages. They do not fix the pitch. A page can look designed and still fail in the first five seconds because a visitor cannot tell what it is, who it is for, why it is better than what they already use, or why they should believe it. Vibecoded pages fail here in predictable ways: a headline about the technology instead of the outcome, a feature list where a story should be, proof that nobody can check, and three buttons that all ask for different things.

This skill reads the page the way two skeptical people do. The **buyer** gives it five seconds and asks "is this for me, and what do I get?". The **early-stage investor** reads the whole page and asks "who exactly wants this, why now, why this team, and what is the wedge?". Both leave when the answer is vague.

The job is to make the page say something true and specific. Sharper, never louder. Never invent proof.

## Ground rules

1. **Truth first.** Every claim on the page after the pass must be true of the product as it exists. Do not add metrics, customers, logos, testimonials, awards, integrations, security badges, press mentions or user counts that the user did not confirm. If a stronger claim needs a fact you do not have, write it as a question to the user, not as copy.
2. **Propose before editing.** Show the audit and the before/after rewrite, then wait. Edit only after the user approves, unless they already said to just do it.
3. **Copy and order, not a redesign.** Change text, section order, and which proof or CTA a section carries. Keep the design system, components, colors and spacing. If a rewrite makes a line too long for its container, shorten the copy rather than restyling the container.
4. **Keep the user's voice and language.** If the page is in Korean, rewrite in Korean. Do not translate unless asked.
5. **Product stays.** Features, real prices, legal text and the brand name stay unless the user asks to change them.
6. **Audit-only mode.** If you only have a live URL and no code, do the audit and the rewrite as a report the owner can hand to whoever edits the site.

## Run it

1. **Read the page as a visitor.** Find the files that render the landing page, pricing, signup and the main empty states. If you can run the app or open the page in a browser, look at what people actually see, top to bottom, at desktop and phone width. Record the page's own words for the hero headline, subheadline, primary and secondary CTAs, section headings, proof elements, pricing and FAQ.
2. **Find what the product really does.** Read the README, product code, routes, data models and any docs. The product usually does something more specific than the page says. That gap is the material for the rewrite. Note what you could not verify.
3. **Ask for the missing facts, briefly.** If the audience, the main alternative, pricing, or any real proof is unknown and would change the rewrite, ask up to three short questions. Otherwise continue and mark assumptions.
4. **Audit through the four passes** below. List each problem in one line: where it is, the current words, and why a buyer or investor would bounce.
5. **Write the positioning** in the five lines below.
6. **Write the before/after rewrite** and the proposed section order. Stop and wait for approval.
7. **Apply** the approved changes in code, keeping layout intact.
8. **Check and report.**

Keep a run focused. The hero, the proof and the primary CTA matter more than the footer.

## Positioning

Before rewriting anything, write five short lines, derived from the product and its real users, never from what is trending.

- **Buyer.** The one person who feels the problem most, described by situation, not demographics. "A solo accountant closing 40 client books a month", not "businesses".
- **Job.** What that person is trying to get done, in their words.
- **Alternative.** What they use today instead, including spreadsheets, doing nothing, or a person.
- **Wedge.** The one thing this product does that the alternative does not, and that the buyer cares about. One wedge, not five.
- **Why now.** What changed that makes this possible or urgent now. Only if it is real.

If you cannot fill a line from the page and the code, say so. A missing wedge is a finding, not something to paper over with adjectives.

## Pass 1. 5-second clarity

Cover the rest of the page and read only the first screen. A stranger should be able to answer: **what is it, who is it for, what do I get**.

Signs of slop:
- A headline about the category or the technology: "The AI-powered platform for modern teams", "The future of productivity".
- Buzzword verbs and adjectives: supercharge, revolutionize, seamless, effortless, unlock, elevate, empower, cutting-edge, next-generation, game-changing, 10x, all-in-one.
- A subheadline that repeats the headline in different words instead of adding how it works or what the outcome is.
- An eyebrow badge that says nothing: "✨ Introducing", "AI-powered", "New".
- The product name used as the headline, with no explanation.
- Jargon the buyer does not use.

What good looks like:
- **Headline:** the outcome for the buyer, with the product's own nouns. "[Get outcome] for [buyer]" or "[Do the job] without [the painful part]".
- **Subheadline:** how it works, in one sentence, concrete enough to picture.
- **Optional proof line:** one real, checkable fact, or nothing.

Test: swap in a competitor's name. If the hero still fits, it is not clear enough.

## Pass 2. Positioning and category sharpness

Read the whole page as the investor.

Signs of slop:
- Features listed as capabilities ("Smart analytics", "Seamless integrations") instead of jobs done.
- "For everyone": three or more audiences named with no priority.
- No mention of what the buyer does today, so the difference is invisible.
- A category so broad it means nothing ("workspace", "platform", "ecosystem").
- Sections in template order (hero, logos, three features, testimonials, pricing, FAQ) regardless of what this buyer needs to believe.
- Claims of being "the first" or "the only" without support.

What good looks like:
- A named category the buyer already understands, narrowed by the wedge: "invoice reminders for freelance designers", not "AI finance platform".
- Each feature block states the job, then how the product does it, then the result.
- One clear comparison against the real alternative, stated fairly.
- Section order follows the buyer's doubts in order: what is it, how does it work, why is it better than what I use, can I trust it, what does it cost, what do I do next.

## Pass 3. Proof and trust

Signs of slop:
- Unverifiable numbers: "10,000+ happy users", "99.9% satisfaction", "trusted by teams worldwide".
- Logo bars with placeholder, stock, or invented company logos.
- Testimonials with stock avatars, first names only, or quotes that read like ads.
- Star ratings with no source.
- Security or compliance badges the product does not have.
- Stock photos of people shaking hands.

What good looks like, by stage:
- **Has real proof:** use it, and make it specific and checkable. A named customer with permission, a real number with its source and date, a quote with a full name and role.
- **Early, no customers yet:** do not fake it. Show the product instead: a real screenshot or recording of the actual output, a concrete before/after of the task, a sample result. Honest early-stage framing works: "Built for X. Try it on your own data." Founder credibility is fine when true: who built it and why they know the problem.
- **Anything unverifiable:** flag it to the user and propose a truthful replacement. Never replace one invented number with another.

## Pass 4. Offer, pricing and CTA friction

Signs of slop:
- Several competing primary buttons: "Get started", "Book a demo", "Learn more", "Watch video".
- CTAs that describe the click, not the outcome: "Submit", "Get started", "Learn more".
- Pricing hidden, vague ("Contact us" for a self-serve product), or plans named without saying who each is for.
- No answer to the buyer's risk: card required without saying so, no trial terms, no cancel terms.
- A signup form asking for more than the first step needs.

What good looks like:
- **One primary CTA**, repeated, worded as the outcome or the first step: "Generate my first report", "Start free for 14 days".
- At most one secondary CTA, visually quieter, for people not ready yet.
- The CTA says what happens next and what it costs: "Free, no card required" only if true.
- Pricing, if shown, states the unit, the period, what is included, and who each plan is for, exactly as the product charges.
- Risk reversal that is real: trial length, refund policy, cancel anytime, export your data.

## Pass 5. Before/after rewrite and implementation

### The rewrite

Present it in this order:

1. **Audit.** The problems found, grouped by pass, one line each.
2. **Positioning.** The five lines.
3. **Before/after table.** One row per changed element: location, before (quoted), after, and a short reason.
4. **Section order.** Current order, proposed order, and why, if it changes.
5. **Questions for the user.** Facts needed to make stronger claims, and any unverifiable proof found.
6. **Wait** for approval, unless the user said to just do it.

Example of the shape, not words to reuse:

| Where | Before | After | Why |
| --- | --- | --- | --- |
| Hero headline | Supercharge your workflow with AI | Turn a week of receipts into a finished expense report in 10 minutes | Outcome, buyer, concrete |
| Hero CTA | Get Started | Upload receipts free | Says the first step |
| Proof bar | Trusted by 10,000+ teams | (real product screenshot of a finished report) | Unverified number replaced by checkable proof |

Only use a number like "10 minutes" if the product or the user supports it.

### Implementation

- Edit only copy, section order, and which proof or CTA sits in a slot. Reuse existing components.
- Keep text lengths close to the original where layout depends on them. Check the hero at desktop and phone width after editing.
- Keep headings hierarchy, links, anchors, form actions, analytics attributes, accessibility labels and SEO metadata consistent with the new copy. Update the page title and meta description only if they carry the old vague pitch.
- If a proof element is removed, remove its container cleanly rather than leaving an empty slot, unless the user wants a placeholder for real proof later. If so, label it clearly as a placeholder in code comments, not on the page.
- Do not add new sections unless the user approved them in the rewrite.
- Run the project's build, lint or type check if one exists.

### Check

- [ ] First screen answers what it is, who it is for, and what the visitor gets.
- [ ] No banned buzzwords remain unless quoted on purpose.
- [ ] The wedge is visible, and the alternative is clear.
- [ ] Every number, logo, quote and badge on the page is real or confirmed by the user.
- [ ] One primary CTA, worded as the outcome or first step, repeated consistently.
- [ ] Pricing matches what the product actually charges.
- [ ] Layout is intact at desktop and phone width; build passes.
- [ ] Name-swap test: the hero would not fit a competitor.

### Report

Give the positioning in five lines, the before/after table of what was applied, anything left for the user to confirm, and any proof placeholders. If the page was already clear and specific, say so and suggest at most three small changes.
