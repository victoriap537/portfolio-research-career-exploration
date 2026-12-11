# Build A/B: Dual-Layout Portfolio & Verification Log

## 1. Live Layouts & Repository Links
* **Layout A (Documentation / Engineering View):** [Open Layout A (`/layout-a`)](/layout-a) — Structured `doc` layout with persistent sidebar and rapid technical scanning.
* **Layout B (Visual Card Showcase View):** [Open Layout B (`/layout-b`)](/layout-b) — Full-width `layout: page` showcase with visual project cards and scannable badges.
* **Portfolio Repository:** (https://github.com/victoriap537/portfolio-research-career-exploration)
* **T-Shirt Research Repository:** (https://github.com/victoriap537/is117-brand-project)
* **Group Business Project Repository:** 
* **Profiles & Résumé:** [GitHub Profile](https://github.com/victoriap537) · [LinkedIn Profile](https://www.linkedin.com/in/victoria-pereyra-54b2a7385/) · [Résumé Draft](/resume)

---

## 2. Project Case Studies & Work Status

| Project | Status | My Specific Contribution | Live / Repo Link |
| :--- | :--- | :--- | :--- |
| **Forward Deployed Engineer Portfolio** | **Finished** (Core site & Plan) / **In Progress** (Peer review revisions) | Designed information architecture, verified real OpenAI & Google job descriptions, configured VitePress navigation, and ran A/B layout tests. | [Portfolio Repo](https://github.com/victoriap537/portfolio-research-career-exploration) |
| **T-Shirt Research Project** | **Finished** | Analyzed product requirements, logged peer-review issues, and linked documentation/code fixes to commits. | [T-Shirt Repo](https://github.com/victoriap537/is117-brand-project/blob/main/README.md) | [T-Shirt Website] (https://victoriap537.github.io/is117-brand-project/public/) |
| **Group Business Project** | **In Progress** | `[Link to Group Repo & Current Version]` |

### What I Built Myself vs. How AI Helped
* **Built & Verified Myself:** Selected the Forward Deployed Engineer target role, audited original employer postings (OpenAI and Google) for dates and deadlines, configured the GitHub repository and `config.ts` routes, wrote the peer-review responses, and manually tested both layouts on desktop and mobile.
* **How AI (Gemini) Helped:** Generated initial Markdown boilerplate for both VitePress layouts (`doc` vs. `page`), suggested structured comparison tables, and helped draft user-story test checklists—all of which I reviewed, edited for accuracy, and verified against live URLs before committing.

---

## 3. Uncoached Classmate A/B Check Results

**Test Protocol:** A classmate opened both Layout A and Layout B without coaching to find both projects, my specific role in the group project, my résumé draft, my GitHub/LinkedIn profiles, and the underlying source code.

| Check Item | Layout A (`doc` layout) Result | Layout B (`page` layout) Result | Notes / Friction Observed |
| :--- | :--- | :--- | :--- |
| **Find T-Shirt & Group Projects** | **Pass** (Found via left sidebar in 1 click) | **Pass** (Found in top card grid) | Layout A made sub-sections easier to scan; Layout B looked cleaner at first glance. |
| **Identify My Specific Contribution** | **Pass** (Clear table breakdown) | **Pass** (Highlighted in project card) | Both layouts clearly separated finished vs. in-progress work. |
| **Open Résumé Draft** | **Pass** (Top navbar + sidebar link) | **Pass** (Hero action button + navbar) | Layout B's hero button was slightly faster to spot on desktop. |
| **Open GitHub, LinkedIn & Repos** | **Pass** (All links valid, zero `404`s) | **Pass** (All links valid, zero `404`s) | Tested on mobile (375px) and desktop; all external links opened cleanly. |

---

## 4. Final Choice of Version
* **Chosen Layout:** **Layout A (`doc` layout with persistent sidebar)** for the primary engineering portfolio, paired with a card-style landing overview on the home page.
* **Why:** For a Forward Deployed Engineer (FDE) role, hiring managers care most about structured documentation, clear traceability from problem to commit, and fast navigation across multi-page technical notes. Layout A lets a reviewer jump directly between case studies, verification logs, and repository links without extra scrolling, while keeping mobile navigation predictable via VitePress's built-in drawer.

---

## 5. Peer Review & Revision Log
* **Review Request:** Asked classmate to test both layouts uncoached and file feedback in [GitHub Issues](https://github.com/victoriap537/portfolio-research-career-exploration/issues).
* **Feedback & Decision Log:** *(Record incoming issue `#__`, your decision to fix/investigate/defer/decline, linked commit hash, and verification result before closing).*
