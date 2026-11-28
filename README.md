# Antigravity 1-Page Resume Engine

An intelligent, zero-hallucination agentic pipeline that generates tailored, ATS-optimized, strictly **1-page LaTeX resumes** and compiles them directly to PDF.

---

## Quickstart (Under 2 Minutes)

### 1. Install Tectonic (One-Time Setup)
To compile `.tex` files directly into `.pdf` locally with zero Overleaf dependency, install **Tectonic** (a modern, standalone TeX engine ~25 MB):

#### macOS
* **Via Homebrew (Recommended):**
  ```bash
  brew install tectonic
  ```
* **Without Homebrew (Official Installer Script):**
  ```bash
  curl --proto '=https' --tlsv1.2 -fsSL https://drop-sh.fullyjustified.net | sh
  ```
* **Manual Download:**
  1. Download the archive for your architecture from [GitHub Releases](https://github.com/tectonic-typesetting/tectonic/releases/latest):
     - Apple Silicon (M1/M2/M3/M4): `tectonic-*-aarch64-apple-darwin.tar.gz`
     - Intel Macs: `tectonic-*-x86_64-apple-darwin.tar.gz`
  2. Extract and move to `/usr/local/bin/`:
     ```bash
     sudo mv tectonic /usr/local/bin/
     ```
  *(If macOS Gatekeeper flags it, run: `xattr -d com.apple.quarantine /usr/local/bin/tectonic`)*

#### Windows
* **Direct Download:** Download `tectonic.exe` from [GitHub Releases](https://github.com/tectonic-typesetting/tectonic/releases/latest) and place it in your `PATH` (e.g. `C:\Users\<YourUsername>\.local\bin` or directly in this workspace folder).
* **Via PowerShell (One-Liner):**
  ```powershell
  Invoke-WebRequest -Uri "https://github.com/tectonic-typesetting/tectonic/releases/download/tectonic%400.17.0/tectonic-0.17.0-x86_64-pc-windows-msvc.zip" -OutFile "$env:TEMP\tectonic.zip"; Expand-Archive -Path "$env:TEMP\tectonic.zip" -DestinationPath "$env:LOCALAPPDATA\Microsoft\WindowsApps" -Force
  ```

#### Linux
```bash
curl --proto '=https' --tlsv1.2 -fsSL https://drop-sh.fullyjustified.net | sh
# Or on Arch Linux:
sudo pacman -S tectonic
# Or on Ubuntu / Debian (via snap):
sudo snap install tectonic
```

*Note: On its very first run, Tectonic will automatically fetch and cache standard LaTeX packages. All subsequent compilations run offline in ~1–2 seconds.*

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
