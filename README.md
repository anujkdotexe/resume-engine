# Antigravity 1-Page Resume Engine

An intelligent, zero-hallucination agentic pipeline that generates tailored, ATS-optimized, strictly **1-page LaTeX resumes** and compiles them directly to PDF.

---

## Quickstart (Under 2 Minutes)

### 1. Install Tectonic (One-Time Setup)
To compile `.tex` directly into `.pdf` locally with zero Overleaf dependency, install **Tectonic** (a standalone, self-contained engine ~25 MB):

* **Windows:**
  - Download `tectonic.exe` from [GitHub Releases](https://github.com/tectonic-typesetting/tectonic/releases) and place it in your `PATH` (e.g. `C:\Users\<User>\.local\bin` or inside the workspace folder).
* **macOS:**
  ```bash
  brew install tectonic
  ```
* **Linux:**
  ```bash
  curl --proto '=https' --tlsv1.2 -fsSL https://drop-sh.fullyjustified.net | sh
  ```

*Tectonic automatically downloads and caches all required packages on the fly in seconds.*

---

### 2. Add Your Background (Do This Once)
Open the `profile/` folder and replace the template entries with your real, factual history:
* `profile/personal_info.md`: Name, contact info, GitHub, LinkedIn, degree.
* `profile/experience.md`: Your genuine internships, research, or work experiences.
* `profile/projects.md`: Your technical projects, live links, and repos.
* `profile/certifications.md`: Your verified certificates and skills.

---

### 3. Generate a Tailored Resume
Whenever you want to apply for a role:
1. Open this workspace in **Antigravity**.
2. **Paste the Job Description (JD)** or job posting URL directly into the Antigravity chat.
3. The agent will automatically:
   - Create a dedicated folder: `[company_name]/`
   - Extract and save `[company_name]/jd.md` with application deadlines and requirements.
   - Reverse-engineer the role's unstated engineering priorities.
   - Select your top 3 matching projects and reframe your factual bullets.
   - Write the custom `.tex` file.
   - **Compile the PDF locally** using `tectonic`.
   - Verify that the PDF fits onto **strictly 1 page** using the Progressive Compression Ladder.

You get a ready-to-upload `FirstName_LastName_Role_(Resume).pdf` directly in the folder with zero copy-pasting.
