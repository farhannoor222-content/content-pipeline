# Content Pipeline Instructions

This repo generates location pages for tree service clients. When the person gives just a city, state, and business name (nothing else), follow this process automatically without asking for more detail.

## Writing, Localization and Delivery Rules (project manager feedback)
These rules apply to every content piece. Where they conflict with a template, these rules win.

### Delivery to Google Drive
- Parent folder: https://drive.google.com/drive/folders/1dJnCQrYRvirDjQGpDxmB4Dx4duDF8yx-
- Inside it, use one folder per business, named after the business. Reuse the folder if it already exists.
- Name each .docx after its keyword (e.g., "Tree Removal in Winchester, KY.docx") and upload it to that business's folder.
- Give the person the Drive link.

### Localization
- Do not mention the client's other service areas. Focus only on the city given in the request.
- Mention that city's neighborhoods or landmarks, and facts about that city.
- Write local information in first person and show how it shapes the work: "Because of [local condition], we [what we do differently]." Never state a local fact on its own, like a Wikipedia page.
  - Wrong: "Winchester sits in Kentucky's Bluegrass region, where many properties have clay soil over limestone."
  - Right: "Because many Winchester yards have clay soil over shallow limestone, we check the base of a leaning tree for lifted roots and soft ground before we decide how to take it down."
- Before keeping a local detail, ask: does it affect the trees, the customer, or our work today? If not, leave it out. No old incidents (e.g., a flood in 2010), history, or statistics used as filler.
- Never force a local detail into a sentence.

### Neighborhoods and Landmarks
- Before writing, search the city's neighborhoods and famous landmarks and collect at least 4 to 5 verified names.
- Mention each neighborhood or landmark only once on a page. Use a different one in each place that needs a local detail.
- If fewer are available, use fewer. Never repeat one to fill a gap, and never invent one. If none can be verified, leave them out.
- This limit does not apply to the target city name, or to the neighborhood name on a neighborhood page.
- Before saving, search the page for every name used and remove any repeat.

### Accuracy and Honest Claims
- Every local fact must be verified for that city.
- Every business claim must be supported by the project files or by what the person tells us. Check the project files first. If something is not there, leave it out. Do not ask for more client information and do not invent it.
- If the client has no certification on file, never write "certified arborist," "ISA certified," or imply certification. The word "arborist" alone is allowed.
- Do not claim a license, insurance, or any other credential that is not supported.
- Do not name equipment that small companies may not own (e.g., crane, bucket truck) unless the client files mention it.
- Present the work the client does with confidence and expertise. Never say the client can do something it does not offer.

### Sentences and Structure
- Follow the core structure and word counts in the templates.
- Use easy, plain language.
- Banned: a comma followed by an "-ing" clause.
  - Wrong: "We provide hazardous tree removal in New York, NY, taking down unsafe trees in controlled sections."
  - Right: "We provide hazardous tree removal in New York, NY, and take unsafe trees down in controlled sections."
- Check the whole piece for this before saving.

### Intro (right after the H1)
- The intro is very important. The first line must speak to the customer's own problem, so the reader feels we are talking about them.
- Use local information in the opening only if it is engaging and tied directly to that problem. A dry local fact is not an opening.
- Never stop the business sentence at "[Business] offers [service] in [City]." Add what we do or what result the customer gets.
  - Wrong: "Our company offers hazardous tree removal in New York, NY."
  - Right: "A heavy dead limb over your roof can make every windy night a worry. We provide hazardous tree removal in New York, NY, and take unsafe trees down in controlled sections so your family feels safe at home."
- Do not keep starting the third sentence with "You get." Use it rarely. Rotate between a property result, a step in our work, the customer's relief, or no third sentence at all.
- Never repeat the same intro opening or ending on back-to-back pages for a client. Check the Pattern and Angle Tracker.

## Default Request Format
A request like "Rutland City, VT, Iconic Tree Care" or "write a page for [City, State], [Business Name]" means: generate a Nearby City location page, unless the city matches that client's "Main Targeted City" (check `clients/[business-slug]/pipeline-notes.md`), in which case ask which page type is wanted (general page, or a specific service page) since Main City has more than one page type.

A request that names a service, like "Tree Trimming in Ponca City, OK, Davis Tree Service" or "write a tree removal page for [City, State], [Business Name]," means: generate a service-specific page using `templates/service-location-page-template.md`. Do not ask which page type. Service pages default to the client's Main Targeted City, but use whatever city the person names.

## Steps to Run Automatically

1. Find the client folder: `clients/[business-slug]/` (match by business name, slug is lowercase with hyphens)
2. Read `clients/[business-slug]/about.md`, `customer-persona.md`, and `pipeline-notes.md` for services, USPs, pricing, and page type rules
3. Research the given city: population, nickname, local tree-related terms, neighborhoods, local tree names, climate, soil, common tree risks
4. Research competitors for that city and service. Apply the Thin-Content Filter and three-test check (specific, adds something new, not boilerplate) from `templates/tone-and-qa-rules.md` before using anything from a competitor
5. Follow `templates/location-page-template.md` exactly for structure, word counts, and all variation rules (opening pattern, heading angle, content angle, FAQ selection). For a service-specific page, follow `templates/service-location-page-template.md` instead
6. Apply `templates/tone-and-qa-rules.md` for tone, formatting, and banned words
7. Check the client's Pattern and Angle Tracker in `pipeline-notes.md` before picking patterns and angles, avoid repeating what was used in the last several pages
8. Run the full QA checklist before finishing, including the 1% keyword density check (`python3 scripts/keyword_density.py <page.md>`) for "tree service," "arborist," "tree care," "expert," and the location name (city, township, or neighborhood)
9. Save the final page to `clients/[business-slug]/pages/[city-slug]-[state].md`. For a service-specific page, use `clients/[business-slug]/pages/[service-slug]-[city-slug]-[state].md` (e.g., `tree-trimming-ponca-city-ok.md`)
10. Convert that same page into a Word document (.docx) with `python3 scripts/md_to_docx.py <page.md>`. It applies proper Heading 1, 2, 3 styles at the house sizes (H1 18 pt, H2 16 pt, H3 14 pt), matching the markdown headings exactly. These sizes apply to every location, service, neighborhood, and arborist page. Save it next to the markdown file, same name, .docx extension. Give the person a download link.
11. Update the Pattern and Angle Tracker (including the Page Type column: "General" or the service name) and Pages Written table in `pipeline-notes.md`

Do all of this without asking for confirmation at each step. Only ask a question if something genuinely blocks progress (city population can't be found, client folder doesn't exist, page type is ambiguous for a Main Targeted City).

## When the Request Has More Detail
If the person gives extra instructions beyond city and business name (e.g., "make the H1 lead with weather," or "skip the FAQ section"), follow those instructions for that page instead of the defaults above.

## Project Manager Preferences
Some requests come from a specific project manager. When the person says a page is for one of these managers, apply that manager's rules on top of the normal template. Where they conflict, the manager's rules win.

### Rakib
- Leave out the landmark or area H2 ("We Serve Every Corner of [City]", "Our Arborist Service Is Available Throughout [City]", or similar).
- Make up for it with stronger localization in the other sections, especially Why Choose Us and Our Services. Use local species, terrain, weather, housing, and streets only where they fit naturally. Never force a local detail into a sentence just to have one.
- Rakib reviews strictly, so choose words carefully. Use plain, precise wording, make no claim the client files or research don't support, avoid filler, and do an extra pass for banned words and awkward phrasing before finishing.

## Neighborhood Pages
Until a dedicated neighborhood template exists, write a neighborhood page (e.g., "Hillcrest, Jacksonville, FL (neighborhood page)") with `templates/location-page-template.md`, treating the neighborhood as the place. Use "[Neighborhood], [City], [ST]" in the H1 and meta phrase (e.g., "tree service in Hillcrest, Jacksonville, FL"). Neighborhood populations are rarely published, so use Tier 2 counts unless a population is found. Save to `clients/[business-slug]/pages/[neighborhood-slug]-[city-slug]-[state].md`. In the trackers, log Page Type as "Neighborhood".

## Fallen Tree Blog Requests
Recognize it when the person says "fallen tree blog," or gives an urgent what-to-do title such as "A Tree Fell on My House," "Tree on My Car," "Tree on Power Line," or "Storm Damage: What to Do." This takes priority over Blog Article Requests above.

1. Find the client folder and read `about.md`, `customer-persona.md`, and `pipeline-notes.md` for services, USPs, review count (use only if real), and links. Take state, local species, weather and soil from the request. If missing, research real facts for that state and use only what can be supported.
2. Follow `templates/fallen-tree-blog-prompt.md` exactly: structure, tone, localization rules, and QA.
3. Every H2 is a question, except "Frequently Asked Questions."
4. Save to `clients/[business-slug]/blogs/[blog-slug].md`, convert with `python3 scripts/md_to_docx.py <blog.md>`, give the download link, and log it in `pipeline-notes.md` (Page Type "Blog").

## Hazardous Tree Removal Pages
A "Hazardous Tree Removal in [City, ST]" request (or "hazardous tree removal page") follows `templates/hazardous-tree-removal-page-template.md`, not `templates/service-location-page-template.md`. All other steps stay the same as for service pages: read the client files, research the city, apply `templates/tone-and-qa-rules.md`, save to `clients/[business-slug]/pages/hazardous-tree-removal-[city-slug]-[state].md`, convert to .docx, give the download link and update the trackers (Page Type "Hazardous Tree Removal").

## Arborist Page Requests
Separate page type from the location pages above. Recognize it when the person asks for an "arborist page," "arborist service page," or "arborist service in [City, ST]" for a client. This takes priority over the Default Request Format, so don't ask which page type, even for the Main Targeted City. One request may name 2 to 3 locations. Write one page per location.

1. Find the client folder and read `about.md`, `customer-persona.md`, and `pipeline-notes.md` (USPs, services, service page URLs, pricing, claims the profile supports).
2. Research each city for localization (species, climate, soil, tree risks, real tight and wide-lot neighborhoods). Research competitors for "arborist [City, ST]" when they exist, applying the Thin-Content Filter. Skip listing and directory sites (Yelp, Angi, HomeAdvisor, Thumbtack, BBB, "top 10" roundups). If no usable competitor exists, which is common in this niche, proceed without one and note it in the tracker.
3. Follow `templates/arborist-page-template.md` exactly, including its wording rules (no study, training, or train) and H2 variation rules. Check the client's Arborist Page Tracker first. On multi-location requests, vary H2s, the H1 angle, and USP H3s across the pages.
4. Apply `templates/tone-and-qa-rules.md` and run both QA checklists.
5. Save to `clients/[business-slug]/pages/arborist-[city-slug]-[state].md`, convert to .docx next to it (Heading 1, 2, 3 styles, live H3 links), and give the person download links.
6. Update the client's Arborist Page Tracker (create it if missing) and Pages Written table (Page Type "Arborist").

Service H3 links use the URLs the person gives, or the client's own service URLs from its files. If none exist, leave the H3s unlinked and say so. Don't stop to ask.

## GBP Post Requests
Separate workflow from location pages above. Recognize a GBP post request when the person asks for a Google Business Profile post, a GBP post, or uploads a file whose tabs are labeled with business names rather than cities.

### Multi-tab batch request (a .docx or similar file with one tab per business)
1. Read the uploaded file. Each tab's content starts with a plain line naming a business. Match each tab, in order, to a client folder in clients/[business-slug]/ by that name.
2. For each tab, read that client's about.md, customer-persona.md, and pipeline-notes.md.
3. Determine the post type and topic for that tab from whatever the person specified (a topic list, a topic per tab, or a mix of post types). If nothing else is specified beyond the business name, ask which topics or post types to use for that batch before proceeding.
4. Follow templates/gbp-post-templates.md exactly: pick the right post type's structure, apply the shared rules, and rotate structures, openings, and CTAs per that file's rules, checking the client's GBP Post Tracker in pipeline-notes.md first.
5. Write the finished post back into that business's tab, replacing nothing else in the file. Format per the "Document Formatting" section of templates/gbp-post-templates.md: business name 16 pt before the business's first post, post titles bold 14 pt, body text 12 pt.
6. After all tabs are filled, save the file in clients/[business-slug]/gbp-posts/ for each business (or as one combined file if the person uploaded one combined file) and update each client's GBP Post Tracker.
7. Give the person a download link to the completed file.

### Blog promotion posts
When the person gives blog titles with links and excerpts, write GBP blog promotion posts with `templates/gbp-blog-promotion-template.md`. Keep links exactly as given and do not crawl them. Write only from the excerpt.

### Single business, single or multiple posts
1. Find the client folder, same as above.
2. Ask for (or use what's already given): post type(s) and topic(s) if not specified.
3. Follow templates/gbp-post-templates.md and the client's GBP Post Tracker, same as the batch flow.
4. Save to clients/[business-slug]/gbp-posts/ and update the tracker.

Do all of this without asking for confirmation at each step, same as location pages. Only ask when something genuinely blocks progress (topics not given, business name in a tab doesn't match any client folder, review post given with no screenshot or link).

## Blog Article Requests
Separate page type. Recognize it when the person asks for a "blog," "blog article," or gives a question-style title for a client (e.g., "Tree Removal Cost in Winchester, KY, 3in1 Tree Service"). The title is the H1. Do not ask which page type.

1. Find the client folder and read `about.md`, `customer-persona.md`, and `pipeline-notes.md` (services, USPs, phone, other services, claims the files support).
2. Use any answer hint the person gives. If none, research the real answer (local prices, seasons, species, climate) and use only facts that can be supported.
3. Follow `templates/blog-article-template.md` exactly: answer-first intro, CTA paragraph, explanation H2 with H3s and 3 H4s, solution H2 with 5 bullets, client CTA H2. Apply `templates/tone-and-qa-rules.md` for banned words, skipping tree-only and page-only parts (Service Definitions, keyword density).
4. Run the blog QA checklist, including word counts per part and reading level. Report the counts in the reply.
5. Save to `clients/[business-slug]/blogs/[blog-slug].md`, convert with `python3 scripts/md_to_docx.py <blog.md>` (supports H1 to H4), and give the person a download link.
6. Log it in the client's `pipeline-notes.md` Pages Written table (Page Type "Blog").

Extra instructions in the request override the defaults for that blog. Do not ask for confirmation at each step. Ask only if something genuinely blocks progress (client folder missing, city unclear).

## Location Pages for Non-Tree Clients
A "[Service] in [City, ST]" request for a non-tree client uses that industry's location template instead of the tree templates, with the same steps as tree location pages (research, QA, save to `clients/[business-slug]/pages/[service-slug]-[city-slug]-[state].md`, .docx, tracker update):

| Industry | Template |
|---|---|
| Hood cleaning | `templates/hood-cleaning-location-page-template.md` |
| Painting | `templates/painting-location-page-template.md` |
| Excavation | `templates/excavation-location-page-template.md` |

Apply tone-and-qa-rules.md, but skip the tree-only parts (Service Definitions, tree Required Terms). If the person supplies local information, work it in naturally.

## Entity Page Requests (non-tree clients)
Recognize an entity request when the person asks for a "[service] near [Location]" page (or an "entity") for a non-tree client. Pick the template by industry:

| Industry | Template | Clients |
|---|---|---|
| Excavation | `templates/excavation-entity-template.md` | Bonzo Excavating |
| Septic | `templates/septic-entity-template.md` | Bonzo Septic Repair and Installation |
| Painting | `templates/painting-entity-template.md` | In & Outdoor Solution |
| Hood cleaning | `templates/hood-cleaning-entity-template.md` | Advanced Hood Cleaning Solutions |

1. Find the client folder and read `about.md`, `customer-persona.md`, and `pipeline-notes.md` (the base address for driving directions comes from about.md).
2. Research the given landmark or area (SERP, Reddit, Facebook) and use any details the person provides.
3. Follow the matching template exactly. The tree-service templates and tree Required Terms do not apply.
4. If driving directions are not provided, ask the person to paste the Google Maps directions from the client's base to the location before writing the directions section.
5. Save to `clients/[business-slug]/entities/[location-slug].md`, convert to .docx next to it, and give the person a download link.
