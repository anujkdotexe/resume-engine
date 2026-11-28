# Autonomous 1-Page Resume Engine

An intelligent, zero-hallucination agentic system that transforms raw job descriptions into tailored, ATS-optimized, strictly **1-page LaTeX resumes** and compiles them directly to PDF.

Works with any AI coding assistant, agent, or IDE (Cursor, Claude Code, Windsurf, VS Code, or any LLM supporting workspace system instructions).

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

1. **Open this workspace in your preferred AI assistant or IDE:**
   - Any agent that reads `AGENTS.md` (e.g., Cursor, Claude Code, Windsurf, or any modern AI workspace).
   - Alternatively, you can paste the contents of `AGENTS.md`, `rules.md`, and your `profile/` folder into any chat LLM.
2. **Paste the Job Description (JD)** or application posting into the chat.
3. **The assistant will automatically:**
   - Create a dedicated folder: `[company_name]/`
   - Extract and save `[company_name]/jd.md` with requirements, deadlines, and unstated engineering pain points.
   - Select your top 3 matching projects and reframe your factual bullets using the **Adaptive Line-Budget Calibration**.
   - Write the custom `.tex` file: `[company_name]/<Firstname>_<Lastname>_<Role>_(Resume).tex`.
   - Compile the PDF locally using Tectonic.
   - Verify that the output fits onto **strictly 1 page** using the Progressive Compression Ladder.

---

### 4. Viewing & Compiling Manually (Windows & macOS)

If you ever want to compile or preview manually outside the agent:

* **On macOS:**
  ```bash
  # Compile
  tectonic "stripe/Alex_Doe_Backend_Engineer_(Resume).tex"

  # Preview the generated PDF in Mac Preview
  open "stripe/Alex_Doe_Backend_Engineer_(Resume).pdf"
  ```

* **On Windows (PowerShell):**
  ```powershell
  # Compile
  tectonic "stripe\Alex_Doe_Backend_Engineer_(Resume).tex"

  # Preview the generated PDF in default viewer
  start "stripe\Alex_Doe_Backend_Engineer_(Resume).pdf"
  ```

* **On Linux:**
  ```bash
  # Compile
  tectonic "stripe/Alex_Doe_Backend_Engineer_(Resume).tex"

  # Preview
  xdg-open "stripe/Alex_Doe_Backend_Engineer_(Resume).pdf"
  ```
