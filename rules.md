# LaTeX Resume Construction Rules & Incident-Driven Standards

Every single rule in this document was forged from real-world compiler breaks, ATS parsing rejections, visual text collisions, and page spillover incidents. Nothing here is boilerplate.

---

## I. ATS Parsing, Hidden Characters & Compiler Safety (Zero-Failure Margin)

### 1. UTF-8 "Ghost" Characters & Invisible Whitespace
* **The Incident:** Copy-pasting text from web editors, LinkedIn, Google Docs, or Word processors injects invisible non-breaking spaces (`\u00a0`), zero-width spaces (`\u200b`), and soft hyphens (`\u00ad`). These cause `pdflatex` to crash with obscure byte-sequence errors or cause ATS parsers to tokenize words as corrupted gibberish (e.g. `FastAPI\u00a0backend` fails keyword queries for `FastAPI`).
* **The Rule:** Standard ASCII characters ONLY. All whitespace must be standard single space (`0x20`). Replace all "smart quotes" (`“`, `”`, `‘`, `’`) with standard quotes (`"`, `'`) and em-dashes (`—`) with standard hyphens or commas.

### 2. Mandatory LaTeX Escaping
* Always escape special characters:
  * `&` $\rightarrow$ `\&`
  * `%` $\rightarrow$ `\%` (e.g., `60\%`)
  * `#` $\rightarrow$ `\#` (e.g., `C\#`)
  * `_` $\rightarrow$ `\_` (e.g., in variable names or model tags)
  * `$` $\rightarrow$ `\$`

### 3. Hyperref & Dual-Domain Link Architecture
* **The Incident:** Displaying raw, long GitHub repository paths (e.g. `github.com/organization-xyz/internal-repo-long-slug`) crowds out visual space, triggers awkward word-wrapping, and looks unprofessional. Meanwhile, stripping the link breaks recruiter access.
* **The Rule:** Decouple visible anchor text from underlying verified destination URLs:
  ```latex
  \hspace{15pt}\small{\faGlobe\ \headerLink{https://verified-destination-url.com}{short-clean-anchor.com} $|$ \faGithub\ \headerLink{https://github.com/user/actual-repo}{github.com/user/clean-slug}}
  ```
* All URLs must use `\headerLink{TargetURL}{DisplayText}` with `LinkColor` (blue underline) for verified ATS hyperref extraction.

### 4. Layout Architecture
* Strict single-column linear flow: Header $\rightarrow$ Education $\rightarrow$ Technical Skills $\rightarrow$ Experience $\rightarrow$ Projects $\rightarrow$ Certifications.
* Zero dual-columns, text frames, or floating boxes (these scramble ATS reading order).
* Zero graphic bars, percentage meters, rating stars, or inline avatar icons.

---

## II. Typography & De-AI Language Standards (Beating AI Detectors & ATS Flags)

### 1. Stripping Compound Hyphens (The "De-AI" Filter)
* **The Incident:** LLMs habitually over-hyphenate compound adjectives (`real-time`, `AI-powered`, `data-driven`, `role-based`). Modern corporate ATS and technical screeners use these patterns as immediate signals of low-effort AI generation.
* **The Rule:** Strip all mid-word conversational hyphens:
  * **Write:** `real time`, `AI assisted`, `AI integrated`, `AI powered`, `data driven`, `Git based`, `role based`, `multi part`, `multi stage`, `stand ups`, `real world`, `cloud hosted`, `offline first`, `two phase`.
  * **Protect True Technical Nouns:** Do NOT strip hyphens that belong to official technical standards, model designations, or languages (e.g. `ResNet-50`, `CI/CD`, `V-Model`, `Node.js`, `C++`, `C#`).

### 2. Strict Scale & Numerical Metrics
* Always use `+` for metrics: `80+ users`, `20+ vendors`, `970+ transactions`, `8+ repositories`. Never write out words (`eighty plus users`).
* Always write `~10 seconds` or `approximately 10 seconds` (never informal `approx 10 seconds`).

### 3. Action Verb Realism & Anti-Fluff
* Ban inflated executive jargon for intern/new-grad levels: Do NOT write `Architected enterprise solutions` $\rightarrow$ write `Engineered`, `Designed`, `Built`, or `Developed`.
* Ban AI buzzwords: `groundbreaking`, `leveraged synergies`, `passionate developer`, `cutting edge`.

---

## III. Anti-Collision Spacing Architecture (Fixing Visual Text Collisions)

* **The Incident (Nasdaq / BofA / Terralogic Models & Project Heading Collisions):** High-density vertical compression (`\vspace{-6pt}` on tables, `\vspace{-3pt}` on items) often causes font ascenders/descenders to collide—company names overlap with bullet points, consecutive roles bleed together, or project dual-domain link rows collide directly on top of project titles.
* **The Fix:**
  1. Set the subheading table trailing offset to `\vspace{-5pt}` (never `-6pt` or `-7pt`).
  2. For project headings with dual-domain link rows, pass empty `{}` for the second argument and append `\vspace{0.1pt} \\` to force a clean newline break before the link row:
     ```latex
     \resumeProjectHeading
       {\textbf{Project Name} $|$ \emph{Tech Stack}}{} \vspace{0.1pt} \\
       \hspace{15pt}\small{\faGlobe\ \headerLink{TargetURL}{Anchor} $|$ \faGithub\ \headerLink{TargetURL}{Anchor}}
     ```
     Never use `\vspace{-3pt}` immediately after `\resumeProjectHeading` without a line break (this causes the link row to be drawn directly on top of the project title).
  3. Use a distinct `\resumeSubHeadingListStart` with `itemsep=0pt` and `\resumeItemListEnd` with `\vspace{-3pt}` for an organic 3-4pt separator between the last bullet of one company and the title of the next company without dead white space.
  4. Reclaim vertical budget at **section transitions** instead of compressing role interiors:
     - Section title: `\titleformat{\section}{\vspace{-3pt}\scshape\raggedright\large}{}{0em}{}[\color{black}\titlerule \vspace{-4pt}]`
     - Header offset: `\vspace{-11pt}` below contact links.

---

## IV. Adaptive Line-Budget Architecture (Candidate Density Calibration)

### The Physical Ceiling
A standard Letter page with 10pt font and typical margins has a fixed physical limit of **~58 to 62 visual text lines**.
The agent must dynamically size the bullet count based on the candidate's authentic experience level to guarantee an exact 1-page fit with zero dead white space:

### Profile Type A: High-Density (2–3 Internships + 3 Projects)
* **The Constraint:** High risk of Page 2 spillover.
* **The 9-Bullet vs 6-Bullet Incident:** In older versions, using 3 bullets per project (9 bullets) + 6 experience bullets = 15 total bullets (~30 visual lines). Adding section headings and link rows consistently exceeded the 60-line ceiling, dumping Certifications onto Page 2.
* **The Solution:** Consolidate each project into **2 dense, multi-signal bullets** (Architecture/Stack + Scale/Security/Testing) and keep experience at 2 bullets per company. Total document bullets: strictly 12 bullets.

### Profile Type B: Project-Heavy / Early-Career (0–1 Internships + 3–4 Projects)
* **The Constraint:** Risk of awkward empty space at the bottom of the page when experience is minimal or absent.
* **The Solution:** Expand the Projects section to fill the 60-line budget cleanly:
  * **Experience Section:** 0–1 role $\times$ 2 bullets = **0–2 bullets**.
  * **Projects Section:** 3–4 projects $\times$ **3 to 4 detailed engineering bullets each** = **9 to 12 project bullets**:
    * *Bullet 1:* Core problem statement, architecture, and technology stack.
    * *Bullet 2:* Data layer, database schema design, and concurrency/state handling.
    * *Bullet 3:* API integration, external services, or security/auth controls.
    * *Bullet 4:* Testing suite (unit/integration), build pipelines, and performance metrics.
  * **Total Document Bullets:** 10–14 detailed bullets to ensure the page is fully and professionally populated.

---

## V. The 4-Tier Progressive Compression Ladder

When a draft exceeds 1 page, execute these tiers sequentially:

```
[Draft Generated]
       │
       ▼ (Does it exceed 1 page?)
       ├─► NO  ──► Compile immediately.
       │
       ▼ YES
┌────────────────────────────────────────────────────────┐
│ Tier 1: Phrase-Budgeting & Orphan Line Elimination     │
│ - Scan every bullet point for hanging 1-3 words.       │
│ - Concisely rephrase so every sentence terminates      │
│   cleanly at the exact end of line 1 or line 2.        │
│   (Saves 2–4 full lines)                               │
└──────────────────────────┬─────────────────────────────┘
                           │ (Still > 1 page?)
                           ▼
┌────────────────────────────────────────────────────────┐
│ Tier 2: Deduplication & Low-Signal Pruning             │
│ - Remove Coursework bullet if topics exist in Skills.  │
│ - Drop standalone "Engineering Practices" / summary.   │
│ - Tighten skills catalog to 5 single, balanced rows.   │
│   (Saves 3–5 full lines)                               │
└──────────────────────────┬─────────────────────────────┘
                           │ (Still > 1 page?)
                           ▼
┌────────────────────────────────────────────────────────┐
│ Tier 3: 2 Dense Bullets Per Project Budget             │
│ - Consolidate projects to strictly 2 bullets each:     │
│   Bullet 1: Architecture, core stack, primary problem. │
│   Bullet 2: Engineering depth, scale, security, tests. │
│   (Saves 6 full visual lines / ~70pt)                  │
└──────────────────────────┬─────────────────────────────┘
                           │ (Still > 1 page?)
                           ▼
┌────────────────────────────────────────────────────────┐
│ Tier 4: Micro-Geometric Tuning (The Terralogic Preset) │
│ - \usepackage[margin=0.33in]{geometry}                 │
│ - itemsep=0pt, subheading table vspace=-5pt            │
│ - \vspace{-3pt} section headers, \vspace{-11pt} header │
│ - Reclaims 25–35pt of remaining vertical gap           │
└────────────────────────────────────────────────────────┘
```
