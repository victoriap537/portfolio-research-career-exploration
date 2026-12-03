# Portfolio Plan: Forward Deployed Engineer (FDE)

## 1. Target Role, Reader, & Goal
* **Target Role:** Forward Deployed Engineer (FDE) — Summer 2027 Internships & Entry-Level Full-Time Roles.
* **Primary Reader:** Technical recruiters and engineering hiring managers evaluating whether I can bridge software implementation, messy real-world data, and direct client communication.
* **Primary Goal:** Prove I can build working, documented systems—not just static mockups—and trace real user/client problems through code changes and verification.

### Layout & Tool Comparison
| Layout / Tool Option | Strengths | Tradeoffs | Decision |
| :--- | :--- | :--- | :--- |
| **Option A: VitePress (`doc` layout + sidebar)** | Fast scanning, built-in local search, clean code blocks, and clear hierarchy for technical architecture logs. | Less visually flashy than a custom single-page marketing site. | **Selected.** Supports an engineering-first impression where clarity and documentation discipline matter more than visual fluff. |
| **Option B: Custom React Single-Page Landing Site (`page` / custom layout)** | Full visual freedom, hero animations, and custom card grids. | Higher maintenance overhead; risks looking like a generic marketing template rather than an engineering record. | **Rejected** for the main hub, though custom interactive components can be embedded inside VitePress where needed. |

* **Chosen Look & Impression:** A clean, high-contrast technical documentation look (`doc` layout with persistent left sidebar and right-side table of contents). For an FDE role—where engineers write deployment runbooks and client integration guides—a structured, zero-fluff documentation site signals practical engineering maturity.

---

## 2. User Stories & Verification Checks

1. **Group Project Proof:** *As a hiring manager, I want to find what you built in your IS117 group business project and open the source code on my phone so I can verify your actual coding contributions.*
   * **Check:** Open the published site on a mobile viewport (375px width), navigate to the Group Project page via the mobile hamburger menu, tap the GitHub repository link, and confirm the repository loads cleanly without horizontal scrolling.
2. **T-Shirt Research & Iteration Proof:** *As a recruiter, I want to inspect your T-shirt research project and see how peer feedback changed your design decisions so I can evaluate how you handle client/user feedback.*
   * **Check:** Click the T-shirt project link from the Portfolio Hub, open one linked GitHub issue, and verify that the issue links directly to a resolving commit and verification note.
3. **Career Research & Role Alignment:** *As an FDE team lead, I want to see how your coursework connects to real deployment engineering tasks without sifting through private personal details.*
   * **Check:** Review the public Portfolio Research pages and confirm that public role comparisons and course connections are visible, while personal eligibility details and the full reflection remain strictly private in Canvas.
4. **Résumé & Professional Profiles:** *As a recruiter ready to schedule a screen, I want one-click access to your résumé, real GitHub profile, and LinkedIn profile from the top navigation bar.*
   * **Check:** Click the GitHub, LinkedIn, and Résumé links in the top navbar from two different subpages and verify all three open the intended live destinations with zero `404` errors.
5. **Cross-Repository Navigation:** *As a technical interviewer, I want direct links to all three of your IS117 repositories (T-shirt, Group Business, and Portfolio) in one index table so I can inspect commit histories quickly.*
   * **Check:** Visit the Portfolio Index table, click each of the three repository URLs, and confirm all three repositories are public and display recent commit activity.

---

## 3. React Documentary Concept Applied to This Site
In the React documentary (*React.js: The Documentary*), engineers explain how UIs become predictable when broken into independent, reusable **components** driven by explicit **state** rather than tangled manual DOM updates.

* **Component on My Site:** The **Project Evidence Card** (and VitePress's reusable navigation/sidebar layout) acts as a component—a single structural template reused across my T-shirt project, Group project, and Career Exploration pages so every project displays consistent metadata (problem, decision, commit link, verification) without rewriting layout code.
* **State on My Site:** The **active sidebar/search filter state** (or interactive theme toggle / mobile drawer open-closed state) represents state—information that changes dynamically based on user interaction (such as typing a keyword into VitePress's local search modal or toggling dark/light mode) to immediately update what appears on screen without reloading the page.

---

## 4. AI Review Plan, Quality Checks, & Measurement

### AI Review Workflow (One Decision at a Time)
1. **Step 1 (Information Architecture):** Ask AI to critique my proposed sitemap for cognitive load before writing any Markdown; revise navigation labels manually.
2. **Step 2 (User Story Edge Cases):** Ask AI to identify missing mobile or broken-link edge cases in my 5 user stories; update the verification checks before building pages.
3. **Step 3 (Implementation):** Only after approving the revised plan, generate or update the VitePress Markdown/config files and verify locally with `npm run docs:dev`.

### Planned Technical & Privacy Checks
* **Keyboard Check:** Navigate from the top navbar through the sidebar links, local search modal (`Ctrl/Cmd + K`), and main content links using only `Tab`, `Shift + Tab`, `Enter`, and `Esc`, verifying visible focus rings on every interactive element.
* **Phone Check:** Test the deployed GitHub Pages URL on a mobile phone (and Chrome DevTools 375×812 viewport) to verify that comparison tables scroll horizontally within their container instead of breaking page width, and tap targets are easy to press.
* **Private Data Protection Check:** Audit all public Markdown files and GitHub Issues prior to pushing to confirm that personal graduation/work-authorization eligibility, phone numbers, home addresses, and the full private Canvas reflection are excluded (or redacted on the public résumé version).

### Measurement Plan
* **Metric Worth Measuring:** **Outbound click-through rate to GitHub repositories and résumé links** (plus page scroll/engagement on project evidence pages) to see whether recruiters actually inspect the linked code.
* **Planned Tool:** **Plausible Analytics** or **Cloudflare Web Analytics** (lightweight, privacy-friendly, cookie-free script added to VitePress `head` config—planned only; no live tracking setup required yet).

---

## 5. Peer Review & Revision Log
* **Peer Review Status:** Ready for classmate review (see GitHub Issue `#__` once filed).
* **Revision Note:** *(After your classmate explains one user story and how to test it, log their specific suggestion, your decision, and the linked commit hash here).*
