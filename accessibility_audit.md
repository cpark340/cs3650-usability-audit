# Accessibility and Validation Audit

CS 3650 Phase 3: CatTracks Elective Planner

## 3. Semantic Markup & W3C Code Validation

### 3.1 Semantic Architecture

| Element                                    | How it is used                                                                                           |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `header`                                   | Site header with the CatTracks link and Back to Degree Audit.                                            |
| `nav aria-label="Primary"`                 | My Degree, Find Electives, My Schedule. The current page has `aria-current="page"`.                      |
| `nav aria-label="Breadcrumb"`              | An ordered list showing the path, with the last item marked as the current page.                         |
| `main`                                     | One h1 per screen. It receives focus when the screen changes, and the page title updates.                |
| `section` / `article`                      | Sections are labelled by their headings. Each course in the results is an article labelled by its title. |
| `aside`                                    | The compare tray and the degree progress panel.                                                          |
| `form role="search"`, `fieldset`, `legend` | The filters, and the section choice for each course.                                                     |
| `table`                                    | Caption, `th scope="col"` for courses and `th scope="row"` for attributes.                               |
| `footer`                                   | Prototype notice.                                                                                        |

### 3.2 Validation Results

Because the screens are built by JavaScript, I serialized the rendered page for each of the four screens and checked each with the W3C Markup Validation Service/Nu HTML Checker, with outline, image report, errors & warnings only boxes checked.

| Screen         | Errors | Warnings reviewed |
|----------------|--------|-------------------|
| My Degree      | 0      | None              |
| Find Electives | 0      | None              |
| Compare        | 0      | None              |
| My Schedule    | 0      | None              |


## 4. WCAG 2.1 AA Verification Audit

**Method.** I ran the audit in headless Chromium using a script (Playwright) that loads every screen at desktop and 375 px widths, injects axe-core 4.14.1 with the wcag2a, wcag2aa, wcag21a, wcag21aa and best-practice rule sets, measures every interactive element, records every Tab stop and its focus ring, and completes both flows with the keyboard alone. The audit results are in phase3_prototype_audit/Audit results

### 4.1 Automated Scan (axe-core)

| Screen or state                         | axe violations | Rules passed |
|-----------------------------------------|----------------|--------------|
| My Degree                               | 0              | 38           |
| My Degree (core courses expanded)       | 0              | 38           |
| Find Electives                          | 0              | 41           |
| Find Electives (validation error shown) | 0              | 41           |
| Find Electives (conflict message shown) | 0              | 41           |
| Find Electives (course added)           | 0              | 42           |
| Compare                                 | 0              | 42           |
| My Schedule                             | 0              | 36           |
| degree (375 px)                         | 0              | 38           |
| find (375 px)                           | 0              | 41           |

No violations were reported in any of the 10 states, including the states with an error message, a conflict message, an expanded section and a successful add. The scan also covers color contrast (SC 1.4.3) because it ran in a real browser.

### 4.2 Touch Target Size (SC 2.5.5 / Fitts' Law)

I measured the rendered size of every link, button, select and field. For checkboxes and radios, the measured target is the whole label, because the label is clickable.

| Screen          | Interactive elements measured | Smallest target (width x height) | Under 44x44 px |
|-----------------|-------------------------------|----------------------------------|----------------|
| My Degree       | 8                             | 79 x 44 px                       | 0              |
| Find Electives  | 49                            | 73 x 44 px                       | 0              |
| Compare         | 10                            | 73 x 44 px                       | 0              |
| My Schedule     | 8                             | 73 x 44 px                       | 0              |
| degree (375 px) | 8                             | 79 x 44 px                       | 0              |
| find (375 px)   | 49                            | 73 x 44 px                       | 0              |

### 4.3 Keyboard Operability (SC 2.1.1 and 2.4.7)

Both flows were completed using only Tab, Shift+Tab, Enter, Space and the arrow keys. The step list below was run by the script. It includes radio-group arrow navigation, error recovery and focus management.

| Step                                                          | Result |
|---------------------------------------------------------------|--------|
| A1 Tab to 'Find electives' link for Elective \#2              | Pass   |
| A2 Enter opens Find Electives (h1 focused)                    | Pass   |
| A3 Tab to 'Open seats only' and Space toggles it              | Pass   |
| A4 Results update after toggle                                | Pass   |
| A5 Space selects Compare on CS 3750                           | Pass   |
| A6 Space selects Compare on CS 4310                           | Pass   |
| A7 Tray shows 2 of 3                                          | Pass   |
| A8 Tab to Compare and Enter opens compare view                | Pass   |
| A9 Compare table shown                                        | Pass   |
| A10 Tab to Add CS 3750 and Enter adds it                      | Pass   |
| A11 Confirmation shown                                        | Pass   |
| B1 Tab to Find electives \#1, Enter                           | Pass   |
| B2 Tab to Add CS 4100 (disabled with reason, still focusable) | Pass   |
| B3 CS 4100 reason is announced via aria-describedby           | Pass   |
| B4 Tab to Add CS 3705, Enter with no section shows error      | Pass   |
| B5 Error appears and focus moves to first radio               | Pass   |
| B6 Arrow Down selects 2nd section (radio arrow keys)          | Pass   |
| B7 Arrow Up selects 1st section                               | Pass   |
| B8 Conflict message names CS 3230                             | Pass   |
| B9 Shift+Tab back to radios and choose 2nd section            | Pass   |
| B10 Course added with confirmation                            | Pass   |
| B11 Degree page shows Elective \#1 planned                    | Pass   |

| Screen         | Tab stops | Visible focus ring on every stop | Lowest ring contrast | Order matches reading order |
|----------------|-----------|----------------------------------|----------------------|-----------------------------|
| My Degree      | 9         | Yes                              | 5.8:1                | Yes (reviewed)              |
| Find Electives | 49        | Yes                              | 5.8:1                | Yes (reviewed)              |
| Compare        | 4         | Yes                              | 5.8:1                | Yes (reviewed)              |
| My Schedule    | 9         | Yes                              | 5.8:1                | Yes (reviewed)              |

Every Tab stop has a visible outline of at least 2 px. Focus order follows the DOM, which matches the visual reading order. My script flagged a few pairs where the next stop sits a few pixels higher, which I reviewed. They are elements in the same row (a checkbox next to a button) or the side panel after the main column, not order problems.

### 4.4 Screen Reader Support and Labels

- Every field has an explicit label: `label for` matches the input id for the term select, the open-seats checkbox, every section radio and every Compare checkbox (with a visually hidden course name). axe's label rules passed on every screen.
- Dynamic messages use live regions: a polite `role="status"` for result counts, loading and confirmations, and `role="alert"` for errors and conflicts. The containers exist empty at load, so inserted text is announced.
- Disabled buttons use `aria-disabled` with `aria-describedby` pointing at the visible reason, so keyboard and screen reader users can reach them and hear why they are unavailable.
- Each screen change moves focus to the new h1 and announces the page.

### 4.5 Defects Found and Fixed

| \#  | Defect                                                                                                                                                               | How it was found                                                           | Fix                                                                                                                                                                                                                                                 |
|-----|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| D1  | The blue focus ring (`#0B57D0`) on the purple header links measured only 1.93:1 against the purple, below the 3:1 needed for focus indicators (SC 1.4.11 and 2.4.7). | Contrast computation for every ring and background pair during the build.  | Header links use a white ring (12.33:1 against the purple).                                                                                                                                                                                         |
| D2  | The Compare table overflowed the screen at 320 px wide, which breaks reflow (SC 1.4.10).                                                                             | The audit script's horizontal overflow check at 320 px.                    | The table is wrapped in a scrollable region with `role="region"`, an `aria-label` and `tabindex="0"` so keyboard users can scroll it, and cell padding is reduced on small screens. After the fix there is no overflow at 1280, 768, 375 or 320 px. |
| D3  | The current-page item in the breadcrumb sat a few pixels higher than the links.                                                                                      | Visual review of the screenshots (cosmetic, not an accessibility failure). | Breadcrumb items are aligned as 44 px flex items.                                                                                                                                                                                                   |

### 4.6 Other testings using automated browser inspection tools

| Tools                                                         | Result                                                                                                                                    |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Official W3C validator                                        | Pass with no errors                                                                                                                       |
| Google Lighthouse                                             | Pass with scores-> Performance: 100, Accessibility: 100, Best Practices: 100, SEO: 90                                                     |
| Screen reader                                                 | Pass with confirmations, page change , section error, conflict message, Compare table announces row and column headers, are all announced |
| Real keyboard pass                                            | Pass and focus is always visible                                                                                                          |
