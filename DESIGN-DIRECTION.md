# BlackCodex — Visual Direction & Portfolio Architecture

Status: proposed direction, not a live-site redesign  
Prepared from the current `main` branch and the portfolio information currently available.

## 1. Strategic direction

**BlackCodex should feel like a filmmaker's personal moving-image archive, not a multi-service creative agency.**

The first impression should be made by a strong frame from real work. Typography, navigation and motion should help the viewer enter the work; they should not compete with it.

Primary positioning:
- Lau Msaya — filmmaker and photographer based in Mzuzu, Malawi.
- Film and moving image are the lead discipline.
- Photography is a closely related second discipline.
- Creative direction and digital experiences remain available, but sit behind the core visual practice.
- BlackCodex is an independent, solo-led practice. Collaboration is project-dependent; do not imply a permanent team.

## 2. Art direction: “The Moving Image Index”

A visual language drawn from film contact sheets, edit timelines, production slates, frame edges and printed photography books.

This is not a literal retro film-camera theme. Use the references as design grammar:
- Large, cinematic image fields interrupted by small, precise editorial labels.
- Asymmetric layouts with deliberate changes in scale and aspect ratio.
- Project titles treated as captions and chapter headings, not giant decorative posters.
- Frame numbers, dates, formats and role labels used sparingly as useful metadata.
- Occasional image crops that bleed to the viewport edge, balanced by quiet text areas.
- A clear visual rhythm: full-bleed film moment → compact index → project detail → pause.

Avoid:
- Abstract CSS gradients pretending to be portfolio images.
- Oversized condensed display type as the main event on every section.
- Decorative circles, orbit graphics, floating badges and repeated section-number motifs.
- Scroll-jacking, constant ticker text, gratuitous cursor effects and heavy 3D.
- A template-like agency grid with four identical service cards.

## 3. Visual system

### Colour
Use a restrained, image-friendly base:
- Deep ink: `#141513`
- Warm paper: `#E9E6DC`
- Soft neutral: `#AAA79D`
- Oxide red: `#C74738`
- Logo green: sample from the existing logo and reserve for small accents.

The work itself supplies most of the colour. Red and green should be accents, not competing page backgrounds. Keep the existing BlackCodex logo recognisable; any variation must preserve its circular mark and distinctive sunburst/stripe identity.

### Typography
- Stop using Big Shoulders Display as the dominant typeface throughout the site. It is currently responsible for much of the loud, repetitive visual character.
- Keep Instrument Sans for functional text and metadata if it remains legible at small sizes.
- Introduce one contrasting editorial face for selected titles or pull quotes only after testing actual font files and loading performance.
- Use a disciplined type scale; project titles should not all be enormous.

### Layout
- Desktop: asymmetric 12-column logic, with a strong image occupying 7–9 columns and project information using the remaining space or a separate caption rail.
- Tablet: preserve asymmetry where possible, then simplify deliberately.
- Mobile: one-column sequence, no tiny side-by-side project cards, no autoplaying background video, and no essential information hidden behind hover.
- Use generous but controlled spacing. Avoid large empty hero areas that exist only to accommodate decoration.

## 4. Site architecture

### Home
1. Compact header: logo, Work, About, Contact.
2. Hero: one powerful real film still or short muted loop, plus a concise positioning line: **“Filmmaker & photographer based in Malawi.”**
3. Featured work: three or four selected projects, each with distinct image proportions and real preview imagery.
4. Short practice statement: Lau's approach and what kind of work he takes on.
5. Secondary capabilities: photography, creative direction, digital work — clearly subordinate to film.
6. Direct contact close.

The hero should communicate the discipline and quality of the work within a few seconds. No 3D lens is needed.

### Work archive
A visual index, not a wall of synthetic title cards.

Each entry should include:
- A real still, thumbnail or approved poster/frame.
- Project title.
- Year, once verified.
- Category (film, event, music, commercial, photography, identity/design).
- Lau's actual role, stated accurately.

Use a varied but intentional grid: one large feature, one narrow portrait, a wide cinematic frame, then smaller supporting entries. Do not force every project into the same card size.

### Project detail pages
Each featured project gets a dedicated page when enough material and verified information are available:
- Hero still or video embed.
- Title, client/artist/organisation (only where public and approved), year and role.
- Short context paragraph.
- Film or selected stills.
- Production credits only where confirmed.
- Previous/next project navigation.

Do not invent credits, outcomes, clients, dates or deliverables. A project with limited material can remain a concise archive entry until more assets are available.

### About
A personal page about Lau, not a fictional studio team. Explain the combination of filmmaking, photography and technical curiosity without making the ICT background the headline.

### Services
Lead with Film & Video, then Photography. Creative direction and digital experiences can appear as supporting capabilities. Continue quoting projects individually rather than inventing fixed packages.

### Contact
Keep the current direct WhatsApp/email approach. Make the enquiry path short and clear.

## 5. Portfolio content audit — verify before publishing

The current archive lists these projects. The descriptions below are the current site's claims, not independently verified credits:

| Project | Current description | Verification needed |
|---|---|---|
| MATAMA | Title card and asset suite for Trapizo and Grandson / VØ Records | Confirm whether the export is a complete film, a visualiser, or supporting assets; confirm exact role and public credits. |
| Ndalama | Title card and overlay for Stag C / VØ Records | Confirm the relationship to the final video export and whether this belongs in the film-led selection. |
| Chimanyano ceremony | Highlight film | Confirm event naming, year, role and permission to publish. |
| Finale Dinner | Mzuzu University event coverage | Confirm year, deliverables and whether footage/stills can be shown publicly. |
| Benjamin Button Cypher | Title card for a seven-artist cypher | Confirm whether there is a finished video and what work Lau personally did. |
| Cerêt Fashions | Logo refinement and fashion shoot | Confirm spelling, approved identity assets and photo permissions. |
| Dreamweaver Original Furniture | TV advertisement voiceover script | This is primarily a writing credit unless there is visual production work to show. |
| Orientation welcome | Welcome video for first-year students | Confirm year, exact event name and publishing permission. |

The four Google Drive links previously shared were described by Lau as **final video exports for different projects**. They have not yet been retrieved or watched in this environment. Do not map them to project titles, extract stills, or claim to have reviewed them until the files are actually accessible.

## 6. Media and performance rules

- Prefer a carefully selected poster frame and click-to-play video over autoplay.
- If using a loop on desktop, it must be muted, short, lightweight, and replaced by a static image on mobile or reduced-data settings.
- Compress stills to modern formats and provide responsive sizes.
- Lazy-load below-the-fold media; do not lazy-load the main hero image.
- Use native video or a privacy-conscious embed only after reviewing hosting, bandwidth, privacy and Content Security Policy implications.
- Never use AI-generated imagery to represent real client work.
- Only publish material Lau has permission to show. Confirm client/participant consent where applicable.

## 7. Implementation sequence

1. Resolve access to the real project exports and create a media inventory.
2. Select the strongest 3–4 film projects for the homepage.
3. Create the design system and a single representative homepage prototype.
4. Test the prototype at desktop, tablet and mobile widths before extending it.
5. Build reusable project-detail templates and migrate the archive.
6. Correct outdated business/legal copy and metadata.
7. Run accessibility, performance, link, mobile and browser checks.
8. Open a pull request for review. Do not merge or publish until the visual direction has been reviewed.

## 8. Existing repository issues to address during implementation

- `terms.html` still describes photography packages as run by a named photography partner.
- `privacy.html` still says a photography partner may receive client information.
- Older legal pages use a different header/footer structure and labels ("Packages") from the current site.
- `main.js` still contains unused lens/WebGL and project-dialog code paths; remove only after confirming no page depends on them.
- The current homepage and archive use CSS-generated artwork in place of actual project imagery. Replace those compositions with approved real media rather than polishing the placeholders.
- The current CSP permits only same-origin media and YouTube's privacy-enhanced frame. Any proposed media host must be explicitly reviewed and allowed; do not broadly weaken the policy.

## 9. Definition of done

The redesign is ready for review when:
- The homepage is recognisably Lau's filmmaker/photographer portfolio within the first screen.
- Every featured project is represented by authentic, approved work.
- Project roles, dates, credits and descriptions are accurate.
- Desktop and mobile layouts have been visually checked in a real browser.
- Video loading does not punish mobile visitors or data-limited connections.
- No placeholder artwork, false team claims or obsolete partner references remain.
- The design feels distinct because of its composition, imagery and editing — not because it contains more effects.
