# Design and build notes

## Concept
A photographic monograph in which the book is the interface. It should feel like a fine-art publication, not a tech product or corporate portfolio.

## Visual system
- Forest-black background, deep forest boards, olive-slate tonal shifts, warm natural paper and a muted sage accent.
- Editorial serif display type with plain sans-serif body copy.
- A softly lit, matte receiving surface; restrained contact shadow and stage lighting.
- No neon, blue cyber gradients, glowing HUDs, decorative icon grids or generic card layouts.

## Opening film
- A distinct 4.8-second title card introduces Gregory Crewdson and the monograph title.
- The book then enters, settles with a controlled impact, opens from the spine and reveals the publication.
- The film is scroll-controlled and reversible. The desktop and mobile versions use their own framing.

## Book construction
- Separate back board, page block, spine and hinged front cover.
- Front cover uses the credited Gregory Crewdson portrait and restrained editorial typography.
- Front cover pivots from the spine rather than its centre.
- Page turns use 32 subdivided strips. Each turn carries current page content and a reverse page surface.
- The reading view re-renders the same spread as larger, selectable HTML rather than enlarging a screenshot.

## Motion and sound
- The camera angle and stage lighting shift subtly by chapter.
- The 3D opening sequence is a locally rendered animation, not a claimed AI-generated video.
- An original instrumental score, book-impact effect and paper-turn effect are included. Sound is opt-in and never autoplayed.
- Voice narration awaits selection of a voice preset.
- Reduced-motion preferences are respected.

## Chapter map — 17 spreads
1. Title page.
2. Contents page with working chapter links.
3. Photographer identity and basic facts.
4. Childhood, family, education and inspiration.
5. Medium, equipment, subjects and settings.
6. Staged methods, purpose and influence.
7. Untitled (Ophelia).
8. Untitled (flower beanstalk).
9. Untitled (house in the road).
10. The Mattress.
11. Starkfield Lane.
12. Influence on society and the selected storyteller quotation.
13. Personal relevance and how the study changed the student's view of photography.
14. Student room photograph, paired with Untitled (Ophelia).
15. Student window photograph, paired with Untitled (flower beanstalk).
16. Student woodland photograph, paired with The Mattress.
17. Research sources and image credits.

## Student-photo layout
- Each original student photo is the largest image on its own spread.
- Its Crewdson reference appears smaller on the facing page.
- A short first-person reflection sits beneath the reference.
- The three student image files are preserved byte-for-byte from the supplied archive.

## Asset policy
- The five artwork files supplied for the project are displayed without cropping or image editing. Their larger inspection view uses `object-fit: contain`.
- The photographer portrait is credited to Christopher Peterson and linked to its Wikimedia Commons source and CC BY-SA 3.0 license.
- Research copy uses Grade 10 language and concise paragraphs.

## Offline operation
Extract the ZIP folder and open `index.html` in a modern desktop or mobile browser. All images, films and audio are stored locally in `assets/`. The bibliography links and portrait-license link open external sources and therefore need an internet connection.
