# CatTracks Elective Planner: Capstone Index

**Final HCI Showcase: Empirical Design Portfolio and Elevator Pitch**
**Course:** CS 3650 (Human-Computer Interaction), Weber State University
**Author:** Caleb Park
**System:** Weber State University CatTracks, degree evaluation and elective lookup

**Helping CS students find and compare open electives in seconds, without leaving keyboard users behind.**

## Submission links

| Deliverable | Link |
|---|---|
| Live interactive prototype | https://cpark340.github.io/cs3650-usability-audit/phase3_prototype/ |
| Slide deck (12 slides, speaker notes in every slide) | [Final_Presentation.pptx](Phase3/showcase/Final_Presentation.pptx) and [https://docs.google.com/presentation/d/1ERkfoO7fBhbh_ymfNZ6yqraIVr-MzRz6/edit?usp=sharing&ouid=101687168546820548889&rtpof=true&sd=true](https://docs.google.com/presentation/d/1ERkfoO7fBhbh_ymfNZ6yqraIVr-MzRz6/edit?usp=sharing&ouid=101687168546820548889&rtpof=true&sd=true) |
| Slides with speaker notes visible (PDF) | [Final_Presentation_With_Notes.pdf](Phase3/showcase/Final_Presentation_With_Notes.pdf) |
| 1-minute elevator pitch (75 seconds or less) | [Elevator_pitch.mp4](Phase3/showcase/Elavator_pitch.mp4) |
| Design brief | [Design_Brief.pdf](Phase3/showcase/Design_Brief.pdf) |
| Phase 1 folder | [Phase1/](Phase1/) |
| Phase 2 folder | [Phase2/](Phase2/) |
| Phase 3 folder | [Phase3/](Phase3/) |

## The story in one table

| Phase | What I did | Key result |
|---|---|---|
| 1. Diagnose | Observed 3 CS students, audited CatTracks with Nielsen's 10 heuristics and WCAG 2.1 AA | 13 problems (4 major, 9 minor), 2 of 3 students left the tool to cope |
| 2. Restructure | Card sort (3 participants, 16 cards), sitemap, 2 user flows, 4 wireframes, semantic HTML plan | 11 of 120 card pairs grouped by all 3, filters, identity and logistics, and actions became the IA |
| 3. Build and verify | Accessible prototype with a purple and gray design system, axe, keyboard, W3C, Lighthouse and screen-reader checks | 0 axe violations, 22/22 keyboard steps, W3C: no errors or warnings, Lighthouse 100/100/100/90, all targets at least 44 x 44 px |
| Validate | Same 3 participants on baseline replica and prototype | SUS 30.0 to 87.5, time 247.7 s to 80.3 s; errors 3.0 to 0.0 |

## Repository layout

```
README.md                      this capstone index
Phase1/                        usability audit report (PDF, Word) and annotated screenshots
Phase2/                        IA blueprint (PDF, Word) and IA_Mapping/ (card sort, sitemaps, wireframes, semantic HTML)
Phase3/                        design system, accessibility audit, verification report
phase3_prototype/              prototype (index.html)
Showcase/                      deck (PPTX), deck with notes (PDF), pitch script, design brief
```

## Phase summaries

**Phase 1** ([report](Phase1/Phase1_Usability_Audit.pdf)): In CatTracks, the CS 3000:5999 link opens one long, unfiltered list that mixes full and past sections with open ones. The four severity-3 problems are mixed availability, no filter or sort, a close button with no visible keyboard focus, and a window not marked as a dialog.

**Phase 2** ([report](Phase2/Phase2_IA_Blueprint.pdf), [artifacts](Phase2/IA_Mapping/)): Card sort evidence led to a Find Electives page with a persistent filter bar, result cards that show identity then logistics, a compare tray, and Back to Degree Audit in the header.

**Phase 3** (verified on the live site: W3C Nu Html Checker no errors or warnings, Lighthouse desktop 100 performance, 100 accessibility, 100 best practices, 90 SEO; screen-reader walkthrough passed) ([report](Phase3/Phase3_Verification_Report.pdf), [prototype](phase3_prototype/index.html)): A single-file HTML, CSS and JavaScript prototype with focus, error, conflict and loading states.

## Post-Mortem Reflection

**1. Looking back across the full semester lifecycle, which HCI research method surprised you the most in how it reshaped your final interface, and why?**

The card sort surprised me most. I assumed seat availability was plain course information, but one of three participants treated it as a filter and two as course information, and all three kept filters in their own group. That small split led me to put an Open seats only toggle in the persistent filter bar and to show seat counts on every card. In Phase 3, P01 used the toggle immediately and no participant made an error or picked a closed section, which had happened in the baseline. Contextual observation told me what hurt, the card sort told me where students expected the fix to live.

**2. What was the hardest trade-off you had to make when distilling 15 weeks of research and engineering into a 60-second pitch and a 12-slide deck?**

The hardest trade-off was between rigor and clarity. Honest reporting includes small samples, a lower-bound baseline time and checks I have not finished, but a 60-second pitch can hold only one or two numbers. I kept the headline numbers in the pitch, moved the caveats onto the data slides and into the speaker notes, and put everything else in the design brief. I also cut methods I am proud of, such as the keyboard walkthrough and the contrast tables, so the story stayed about the user and not about my process.

