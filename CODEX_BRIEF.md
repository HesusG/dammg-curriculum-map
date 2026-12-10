# Brief: curriculum map for my UNAM supervised-learning module

I designed and taught Module VI (Supervised Learning) of the *Diplomado en Aprendizaje de Máquina
y Modelos Generativos* at UNAM's Facultad de Ciencias (Oct-Nov 2026): 4 sessions of 5 hours,
slides built with **Slidev**, 10 interactive math widgets, Colab notebooks (labs, in-class
worksheets, homework, demos, a team project) and open MiBici bike-share data.

The full course site lives at https://hesusg.github.io/dammg-supervisado/ (slides, PDFs,
notebooks). This repo is a lightweight showcase of the **curriculum design** behind it.
`reference/original-index.html` is the original course index (Spanish) with every session,
activity, notebook link and due date. `reference/notebooks-README.md` describes the notebooks.
`widgets/` holds the 10 widgets (keep them working and linked).

## Build

Replace `index.html` with a curriculum map page. Static HTML/CSS/JS only, no build step.

1. **Header:** module title in English and Spanish, institution, dates, my name (Hesus Garcia
   Cobos), and one line: "Slides built with Slidev; materials generated from a single source."
2. **Course design summary:** 3-5 learning outcomes written with observable verbs (derive, fit,
   evaluate, compare, justify), inferred from topics VI.1-VI.5 in the original index. Stay
   faithful to what the course actually covers.
3. **Curriculum map:** rows = sessions S1-S4; columns = topics, outcomes addressed, slides (link
   to the live Slidev deck on the full site), widgets, in-class activities (worksheets, rooms),
   labs/homework with due dates, and demos. Links point to the full course site (absolute URLs
   under https://hesusg.github.io/dammg-supervisado/) except widgets, which are local. Show how
   activities build: worksheet by hand -> notebook -> lab -> homework -> team project.
4. **Assessment overview:** graded work (labs L1-L4, homework T1-T2, final team project) vs.
   formative work (worksheets, quizzes, demos), with due dates and the tolerance window.
5. **Design choices** (short bullets, first person): one real dataset across the whole module
   (MiBici) so students build intuition on the same stations; derive by hand before coding;
   widgets so the math moves; demos that connect losses to maximum likelihood; open data with no
   personal information.
6. **Language toggle EN/ES** for the whole page (default EN). Spanish should read as natural
   Mexican Spanish.
7. **"Built with Codex" badge**: small, fixed bottom-left, inline SVG or text mark, linking to
   https://openai.com/codex/ in a new tab. Footer note: "This curriculum map was generated with
   OpenAI Codex from the course source; the course materials are my own."
8. Keep the original's visual identity (yellow #ffcd42 headings, thick black borders, hard
   shadows, condensed uppercase headings) but clean and readable; responsive; accessible
   (semantic table with headers, focus states, AA contrast).
9. Update `README.md` (English first, Spanish below): what this is, link to the full course
   site, license CC BY-NC-SA 4.0 as in LICENSE.

## Rules

- Edit in place; do not modify the widgets except to fix broken links or paths.
- Do not invent sessions, activities, dates or grades that are not in the reference files.
- No trackers or external scripts besides Google Fonts (optional).
- Git commits are not possible in your sandbox; leave changes in the working tree.
- Report what you built and how you checked it.

## Round 2: "How this course was built" (English)

The full course site and all materials (slides, notebooks, worksheets) are in **Spanish**; the
students were Spanish speakers. The map page must say this clearly and must not imply the
materials themselves are in English. Add a section near the top, English by default (with the
Spanish version under the existing EN/ES toggle):

**How I build a course like this**
- I write the content: session plans, notes, derivations, examples and the MiBici data story.
- An AI coding agent helps me turn my notes into **Slidev** slide decks and **Colab notebooks**
  (labs, in-class worksheets, homework, demos), plus the interactive widgets, all generated from
  one source folder, so a change in my notes updates the slides, PDFs and notebooks together.
- I review every slide and notebook, run the notebooks, and teach from them. The agent speeds up
  the production; the pedagogical decisions (sequence, examples, what is graded) are mine.
- A short pipeline diagram in HTML/CSS (no images): My notes & content -> AI coding agent ->
  Slidev slides / Colab notebooks / widgets -> course site (GitHub Pages) -> students.
- A line: "Course materials are in Spanish. This page is an English overview."

Label each link column in the map as "(Spanish)" where the target is Spanish material.
Keep everything else as it is. Edit in place. Report what you changed.
