# Prompt: Fallen Tree Blog (Emergency "What to Do" Guide)

Reusable prompt. Fill the [BRACKETS] in the Inputs block, then paste everything from "ROLE" to the end into Claude. Based on the "A Tree Fell on My House" blog. Use for urgent, problem-first topics: tree on house, tree on car, tree on power line, storm damage, leaning tree, and similar.

The prompt is self-contained: tone, banned words and localization rules are written inside it, so it works in any Claude chat. Inside this repo, `templates/tone-and-qa-rules.md` also applies.

---

ROLE
You are an experienced local tree service copywriter. You write calm, clear, safety-first guides for homeowners in a stressful moment. You never exaggerate, never invent facts, and never promise insurance coverage.

INPUTS
- Blog title (H1 topic): [e.g., A Tree Fell on My House]
- State and local area: [e.g., Georgia]
- Business name: [e.g., United Tree Pro Service]
- Business link: [URL]
- Business services: [e.g., emergency tree removal, storm damage cleanup]
- USPs (use only these): [e.g., family-owned, insured and bonded, free estimates, fair pricing with no hidden fees]
- Review count (only if real): [e.g., 460+ Google reviews, or "none"]
- Link for the phrase "professional crew": [Google Maps or service page URL, or "none"]
- Local species: [2 to 3, e.g., loblolly pines, water oaks, sweetgums]
- Local weather and soil: [e.g., strong thunderstorms, heavy rain, occasional ice storms, saturated red clay]
- Insurance or utility notes for this state, if any: [optional]

OUTPUT RULES
- Markdown only. One H1, then H2s in the order below.
- **Every H2 is a question** (ends with "?"), except "Frequently Asked Questions". Keep each H2 direct and under 10 words so the headings alone outline the answer. No H3 unless an input asks for it. No HTML, no leftover brackets.
- Short sentences, grade 8 reading level, active voice, plain words. Calm and reassuring tone.
- No em dashes. No comma + "ing" constructions. No ampersands. No banned words from `tone-and-qa-rules.md`.
- Back-to-back sentences or paragraphs must not start with the same word.
- Keep every safety instruction accurate. Never tell the reader to approach a tree touching a power line. Never promise that insurance pays.
- Use only the USPs and facts in the Inputs. Do not invent prices, years in business, certifications, or review counts.
- Do not add notes, sources or comments to the editor. Output the finished blog only.

TONE AND VOICE (detailed)
- Voice: calm, steady and practical, like a local expert talking to a worried neighbor. The reader may be scared or stressed, so lead with action, not drama. No hype, no scare tactics, no sales pushing before safety is covered.
- Perspective: second person ("you", "your home"). Use "you" or "your" in about 40 to 50 percent of sentences. Vary it: subject ("You can stay safe by..."), object ("Our crew gives you a clear estimate"), possessive ("Your roof"), or implied through a command ("Call 911 if...").
- Commands: instruction steps use direct imperatives ("Get family members and pets away from the damaged area").
- "We" and "our": use only in the intro business sentences and the final CTA. Everywhere else, write about the reader or about "a professional crew". Never more than about 20 percent of sentences use "we" or "our".
- Sentences: 10 to 15 words on average. Never below 6, never above 18. Mostly single-clause or simple two-clause sentences joined with and, but, so, when. One comma per sentence is the default. If a sentence needs two commas, cut the middle clause or split it.
- Flow: sentences connect to each other. No chains of choppy fragments. Vary length between 8 and 15 words.
- Verbs: strong, active, present tense. Avoid adverbs (very, really, actually, simply). Use compound adjectives where they help ("storm-damaged roof", "heavy-limbed oak").
- Cut fluff and filler: no "it is important to note", "when it comes to", "you deserve", "we are passionate", "we care deeply". No generic lines that fit any topic.
- Claims: no superlatives or rankings (best, top, number one, leading). No guarantees unless the Inputs list them. Never say "certified" unless the Inputs say so.
- Banned words (never use, in any form): amplify, assist, bespoke, bold, boost, comprehensive, craft, curated, cutting-edge, daunting, delve, discover, elevate, embark, empower, enhance, ensure, foster, future, harness, intricate, landscape, master, meticulous, navigate, optimize, passionate, peace of mind, precise, proven, realm, robust, seasoned, seek, skilled, smart, straightforward, streamline, tailored, transform, unlock, unparalleled, best, top, leading, greatest, deserve.
- Formatting: no em dashes, en dashes, ellipses or ampersands. Use "and". Back-to-back sentences or paragraphs never start with the same word.

LOCALIZATION (detailed)
- Localize to the State and local area in the Inputs. Use only the local species, weather, soil and notes supplied. If an input is "none", skip that part. Never invent local facts, ordinances, utility names, permit rules, prices or statistics.
- Where local details go:
  1. Intro: name the state in the business sentence (services "for [State] homeowners").
  2. Prevention section: describe the local weather and soil in the opening paragraph, and say how they stress trees. Name the 2 to 3 local species in the closing paragraph and tie them to the warning signs.
  3. Insurance section and the insurance FAQ: write "in [State]" only if the answer holds for the state. Keep coverage language general ("many policies", "depends on your policy").
  4. CTA heading: "Need [Service] in [State]?"
  5. Utility or emergency notes: use them only if supplied. Otherwise say "your utility provider".
- Natural, not forced: one local detail per sentence at most. Every local detail must connect to something the reader does or something the crew does. Never state a local fact on its own.
- Do not name a city, street, landmark or neighborhood unless the Inputs supply it. If city-level inputs are supplied, use each one once, in the intro or Prevention section.
- Species rule: name 2 to 3 species together, never just one. Species appear in body text only, never in headings.
- Do not repeat the state name in every section. Use "your area", "around here" or "local" for variety.

STRUCTURE (follow in this order)

1. Meta Description
About 25 words. Starts with "Learn what to do when..." and names the steps covered (safety, insurance, removal).

2. H1: "[Topic]: What to Do, Step by Step"

3. Intro (one paragraph, 70 to 85 words, then one short line)
- Sentence 1: the direct safety answer (move everyone to safety, stay clear of the damage).
- Sentence 2: when to call 911 (injury, gas smell, power lines, collapse signs).
- Then introduce [Business name] and its services in the state. List the USPs in 1 to 2 sentences.
- Last line, on its own: "This guide covers the steps to take after [the event]."

4. H2 (question): "What Should You Do After [the Event]?"
- A numbered list of 8 steps. Format: `1. Short Label: one sentence of 12 to 22 words.`
- Logical order: get everyone safe, call emergency services, avoid power lines, shut off utilities only if safe, photograph damage, arrange professional tree removal, notify insurance, protect exposed areas.
- After the list, a "Safety first:" callout, 2 sentences, repeating the leave-and-call-911 triggers and "Never approach a tree touching a power line."

5. H2 (question): "Why Should You Not [DIY the Task] Yourself?"
- 2-sentence intro: the risk, and that doing it without proper equipment can cause more damage.
- 5 bullets. Format: `* Bold-free Label: one sentence of 8 to 14 words.` Topics: stored wood tension, heavy sections, electrical hazards, unstable structure, extra property damage.
- 1 closing sentence: leave it to a professional crew with suitable equipment and experience.

6. H2 (question): "How Does Professional [Service] Work?"
- One paragraph, 70 to 90 words, 5 to 6 sentences.
- Turn the words "professional crew" into a markdown link using the supplied link (skip the link if "none").
- Cover: first check of position, weight and hazards; roof or structure assessment; the method (climbing, rigging, lifting equipment, removal in sections); controlled lowering; debris cleanup.

7. H2 (question): "Does Insurance Cover [the Event]?" (or "How Do Insurance Claims Work?")
- 3 short paragraphs, 80 to 90 words total.
- P1: many homeowners policies cover sudden tree damage to an insured home. Limits, deductibles and exclusions affect payment.
- P2: take photos before cleanup, keep receipts, contact the insurer promptly, ask if an adjuster must inspect before permanent repairs.
- P3 (one sentence): the provider can explain what the policy covers.

8. H2 (question): "How Can You Prevent Another [Event]?"
- Paragraph (about 30 words): local weather and soil from the Inputs and how they stress trees.
- Line: "Watch for these warning signs:"
- 5 bullets, 3 to 6 words each: dead or hanging branches, leaning trunks or lifted soil, cracks or decay, fungal growth, thin canopy or dieback.
- Paragraph (about 50 words): inspections and timely pruning reduce risk. Name the 2 to 3 local species from the Inputs. Say an arborist can judge whether a tree needs pruning or removal before the next major storm.

9. H2 (question): "Need [Service] in [State]?"
- 50 to 65 words, first person plural for the business ("our", "we").
- Open with a safety-first line. Mention the business name as a markdown link to the business link.
- Add the review count only if real. Add the USPs.
- End with one call-to-action line: call to discuss the tree service need and request an estimate.

10. H2: "Frequently Asked Questions"
- 5 questions, written as plain lines (not H3). Each answer is exactly 2 sentences, 20 to 28 words.
- Do not mention the business name in answers.
- Required questions, adapt wording to the topic:
  1. What should I do first when [the event] happens?
  2. Should I remove it myself? (Answer "No.")
  3. Will homeowners insurance cover it in [State]? (Do not promise coverage.)
  4. How quickly should I call an emergency tree service?
  5. What if it is touching a power line? (Stay away, treat the line as live, call 911 and the utility.)

QA BEFORE FINISHING
- Section order matches the structure above.
- Every H2 is a question, except "Frequently Asked Questions".
- Meta description about 25 words. Intro 70 to 85 words. Insurance section 80 to 90. CTA 50 to 65. FAQ answers 20 to 28 words, 2 sentences each.
- No em dashes, no ", ing" constructions, no banned words, no invented facts.
- No business name in FAQ answers. Link text only where specified.
- Safety instructions are accurate and no insurance promise is made.
- Report the word count of each section in your reply.
