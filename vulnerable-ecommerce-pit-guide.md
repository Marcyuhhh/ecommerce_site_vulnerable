# Vulnerable Ecommerce Bug Hunting PIT — Complete Execution Guide

This guide consolidates all requirements, setup instructions, tool commands, test credentials, checklists, screenshot checkpoints, and grading criteria for the **Vulnerable Ecommerce Bug Hunting PIT** (Cybersecurity, Data Governance, and Regulatory Compliance). It is structured as a self-contained operational playbook so a team—or an AI assistant working alongside the team—can execute all four phases from start to finish without missing a deliverable or rubric requirement.

---

## 1. Activity Overview and Core Rules

The project spans the full application security lifecycle against an intentionally vulnerable, AI-generated e-commerce application containing roughly 20 unique and distinct security vulnerabilities (some of which overlap or appear across different parts of the codebase). All four parts are cumulative and operate against the same target application and team repository.

Teams must adhere to the following foundational rules throughout the activity:

* **Target Repository:** The instructor's `ecommerce_site_vulnerable` repository (`ecommerce_vul` directory, as listed in the PIT activity PDF)
* **Target Database SQL Folder:** `db-init`
* **Single Consolidated Report:** Submit **one** consolidated team document covering Parts 1 through 4, along with the remediated code in the team's GitHub repository.
* **Mandatory Evidence:** Every finding documented in every part must include verifiable evidence (screenshot, terminal output, or request/response capture). Claims without evidence will not receive credit.
* **Consistent Headings:** Structure the final report using clear, consistent headings matching the guide so it can be reviewed and graded efficiently.

---

## 2. Phase 0: Environment, Database, and Application Setup

Before running any security scans or manual tests, the target repository must be forked, secured, and launched alongside its PostgreSQL database.

### 2.1 Prerequisites and Infrastructure

Each participant or team requires the following accounts and tools before beginning:

* **Personal GitHub Account:** Required for forking the target repository, connecting Semgrep, and managing remediation branches and Pull Requests.
* **Semgrep Account:** A free-tier account at `semgrep.dev` for Part 1 static analysis.
* **Scanning Environment:** A Kali Linux environment (or equivalent OS) with `nmap` and `nuclei` installed for Part 2 dynamic and network scanning.
* **IDE or Code Editor:** Eclipse, VS Code, or another editor connected to GitHub to inspect code and implement Part 4 fixes.
* **Running Target Application:** A local instance running via Eclipse, VS Code, or Docker with PostgreSQL, or a shared lab URL provided by the instructor.

> **Performance Note:** Running the vulnerable web server, PostgreSQL database, and dynamic scanners (Nmap/Nuclei) simultaneously on a single machine can cause noticeable lag. Teams may optionally run the application on one machine and the scanner on another, or run both locally and target `localhost`.

### 2.2 Forking and Securing the Repository

Preserving commit history is essential because both Semgrep and the Part 4 remediation workflow rely on Git history and Pull Requests.

1. **Fork** the target repository (`ecommerce_site_vulnerable`) into a personal or team GitHub account rather than downloading and re-uploading files.
2. **Set Visibility to Private:** Immediately change the forked repository's visibility to **Private**, as the codebase contains intentionally vulnerable code and should not be publicly indexed.
3. **Verify Project Structure:** Confirm that the forked repository contains `pom.xml`, `src/`, `db-init/`, and `templates` before proceeding.

### 2.3 Database Restoration and Application Launch

The database schema and user records must be initialized in a specific order so the application authenticates and functions properly.

1. Create a new PostgreSQL database. If a custom database name is used, update `application.properties` under the resources folder to match.
2. Open the PostgreSQL query tool and execute the scripts inside `db-init` in the following order: run `migrate.sql` **first** (to alter and add required tables and columns), and then execute the **user constraints** script.
3. Launch the vulnerable e-commerce application and confirm it is reachable on port `8080`.
4. **Ignore Non-Security Bugs:** Because the application was AI-generated for testing, it contains minor UI and navigation quirks (such as landing on an unexpected page). Ignore general functional bugs unless they represent security vulnerabilities.

### 2.4 Reference Test Credentials

Use the following pre-configured accounts when testing authentication, privilege boundaries, and business logic flows across Parts 2 and 3.

| Role | Username | Password |
| :--- | :--- | :--- |
| Admin (`role: admin`) | `admin` | `admin123` |
| Admin (`role: admin`) | `manager` | `manager123` |
| Test User (`role: user`) | `testuser` | `password 1` |

---

## 3. Part 1: Static Application Security Testing (SAST) with Semgrep (15%)

Part 1 evaluates the application's source code using automated pattern-matching rules combined with AI-assisted triage.

### 3.1 Connecting the Repository to Semgrep

Connecting Semgrep directly to the private GitHub fork enables automated scanning on commits and Pull Requests.

1. Navigate to `semgrep.dev` and sign in with GitHub.
2. Create a new **Project** and select the forked repository.
3. Authorize the Semgrep GitHub App for **that repository only**—do not grant access to all repositories.
4. Wait for the initial scan to trigger automatically, or push a small commit to trigger it manually.

### 3.2 Rule-Based Scan and Triage

Once the initial scan completes, review the raw static analysis findings before applying AI filtering.

1. Open the **Findings** tab in the Semgrep AppSec Platform.
2. Confirm which default rulesets executed (such as `p/default`, `p/java`, `p/spring`, and `p/owasp-top-ten`).
3. Review every reported result, triage each as a **True Positive** or **False Positive**, and record its **CWE classification** and **severity rating**.

> **Screenshot Checkpoint 1A:** Before modifying or dismissing findings, capture screenshots of each confirmed finding's **rule-based result** in Semgrep, clearly showing the finding name, CWE ID, severity, file path, and line number.

### 3.3 AI-Based Scan with Semgrep Assistant

To achieve full rubric credit in Part 1, the rule-based scan must be paired with and explicitly compared against Semgrep's AI-assisted analysis.

1. Enable **Semgrep Assistant** for the project (if available on the account tier).
2. Review Assistant's output, which typically provides plain-language explanations, suggested autofix diffs, and false-positive filtering.
3. **Document the Comparison:** Explicitly compare the rule-based output against the AI-assisted output in the report, detailing which findings Assistant clarified or re-prioritized that the raw rules alone did not make obvious. A missing or shallow comparison reduces the Part 1 score.

> **Screenshot Checkpoint 1B:** Capture screenshots of **Semgrep Assistant's explanation** for each selected finding to pair alongside the rule-based screenshot.

### 3.4 Part 1 Deliverable Requirements

Document **at least 5 distinct confirmed findings** (True Positives). Every documented finding must include:

* Finding name and **CWE ID**
* File path and line number
* Severity (as rated by Semgrep)
* Relevant code snippet
* Explanation of why the code is vulnerable, written in your own words (**minimum 3 sentences**)
* Recommended fix (**minimum 3 sentences**)
* Screenshots of both the rule-based result and Assistant's explanation (where applicable)

---

## 4. Part 2: Dynamic and Network Bug Hunting with Nmap and Nuclei (15%)

Part 2 tests the running application and its host network surface using port scanning, vulnerability scripts, template-based scanning, and DAST fuzzing.

### 4.1 Network Reconnaissance with Nmap

Begin by mapping all open ports, service banners, and host-level exposures.

1. Run a full port and service-version scan against the target:

```bash
nmap -sV -p- <target-ip-or-localhost>
```

2. Verify whether the web application port (`8080`) and the PostgreSQL database port (`5432`) are reachable from outside the host. An externally reachable database port is itself a reportable finding.
3. Run Nmap's vulnerability script scan for additional context:

```bash
nmap -sV --script=vuln <target>
```

4. Document every open port and service discovered, explaining its relevance to the application's attack surface.

> **Screenshot Checkpoint 2A:** Immediately after each Nmap command completes, capture the full terminal output showing open ports, service banners, and any vulnerability script findings.

### 4.2 Nuclei Installation and Scan Passes

Install or update Nuclei and execute three distinct scanning passes, including DAST mode against parameterized endpoints.

1. Install Nuclei and update its template repository (on Kali/Debian Linux, or use the equivalent Windows/OS binary):

```bash
sudo apt install -y nuclei
nuclei -update-templates
```

2. Run the broad exposure and misconfiguration pass:

```bash
nuclei -u http://<target>:8080 -tags exposure,misconfig,config,cors,default-login
```

3. Run the injection, XSS, and SSRF template pass:

```bash
nuclei -u http://<target>:8080 -tags sqli,xss,ssrf -severity low,medium,high,critical
```

4. Prepare `urls.txt` with parameterized endpoints so Nuclei can fuzz inputs effectively, and execute **DAST mode** (explicitly required by the rubric):

```bash
cat > urls.txt <<EOF
http://<target>:8080/login
http://<target>:8080/catalog?q=test
http://<target>:8080/catalog/product?id=1
http://<target>:8080/checkout
http://<target>:8080/image-proxy?url=http://example.com
EOF
nuclei -l urls.txt -dast
```

> **Screenshot Checkpoint 2B:** Capture the terminal output after each Nuclei pass finishes, showing the exact command executed, template IDs, target URLs, and severities.

### 4.3 Target Vulnerability Categories and Coverage Analysis

Automated scanning is likely to surface signals across eight primary categories, though not every category is guaranteed to trigger a template match:

* Information disclosure through exposed endpoints (e.g., configuration, debug, or management endpoints)
* Missing security headers (`Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, `X-Content-Type-Options`)
* CORS misconfiguration
* Default or weak credentials
* Reflected cross-site scripting (XSS) via DAST fuzzing of query parameters
* SQL injection via error-based signals surfaced during DAST fuzzing
* Server-Side Request Forgery (SSRF) through the image-fetching endpoint
* Exposed database port (`5432`) or identifiable service banner via Nmap

Document both what **did** trigger and what **did not** trigger, and reason about why—distinguishing between a template coverage gap and the genuine absence of a vulnerability.

### 4.4 Manual Verification and Part 2 Deliverable Requirements

Automated tool output must not be accepted at face value; every finding must be manually re-confirmed using `curl` or a web browser.

> **Screenshot Checkpoint 2C:** During manual verification, capture the `curl` command and HTTP response (or browser proof) confirming each reported vulnerability.

Document **at least 6 distinct confirmed findings** across Nmap and Nuclei combined (note: while the rubric lists 5+ for Excellent, Section 2.5 of the guide sets the minimum at 6). Each finding must include:

* Specific tool used (exact Nuclei template ID, or exact Nmap script/flag)
* Target URL or port
* Severity rating
* Raw tool output (screenshot or terminal capture)
* Manual verification step (`curl` or browser confirmation)
* Recommended fix

---

## 5. Part 3: Business Logic and Manual Vulnerability Hunting (25%)

Automated scanners pattern-match against known signatures and cannot reason about whether a checkout total should be trusted or whether one user should be able to view another user's order. Part 3 requires testing the application manually as an attacker or curious user to find flaws between what *should* be true and what *actually is* true.

### 5.1 The 16-Item Business Logic Checklist

Work systematically through the 16 items below. If external resources or an AI assistant are used to research unfamiliar concepts (such as IDOR or mass assignment), cite that usage in the report.

1. **Broken access control on underlying data APIs:** Check whether the data endpoints backing login-gated pages can be called directly with no authentication at all.
2. **Forgeable role or privilege in browser-controlled state:** After logging in, inspect everything stored in the browser (cookies, storage) regarding identity and role to see if it can be edited directly.
3. **Insecure Direct Object Reference (IDOR) on order records:** Place an order, note its reference ID, and test whether another user's order can be viewed by guessing or changing the ID (while logged in as another account or logged out).
4. **Price or total manipulation during checkout:** Inspect hidden fields and any "advanced" options in the checkout form to determine what price or total values the server trusts from the client.
5. **Order status or fulfillment manipulation:** Test whether an order can be submitted already marked as fulfilled or delivered, bypassing real processing steps.
6. **Mass assignment placing an order as another user:** Check whether the checkout endpoint verifies that the account being charged or credited matches the currently logged-in user.
7. **Mass assignment enabling privilege escalation at registration:** Inspect all fields submitted by the registration form—not just visible inputs—to see if a hidden privilege or role field is accepted.
8. **SQL injection authentication bypass:** Test classic character sequences in the login username field to determine whether the underlying query can be forced to evaluate to true regardless of the password.
9. **User enumeration via login error messages:** Compare the exact error message returned for a non-existent username against the message returned for a valid username with an incorrect password.
10. **Session fixation:** Check whether the application issues a brand-new session identifier upon login or reuses the pre-authentication session ID.
11. **Open redirect following login:** Test whether a post-login redirect parameter can be modified to send the user to an external domain.
12. **Stored XSS via a user-supplied text field:** Enter payloads into free-text checkout fields (such as order notes) that are later rendered back to customers or staff, checking whether output is sanitized.
13. **Unrestricted file upload, including path traversal:** Where file or image uploads exist, test uploading non-image file types and filenames containing path traversal sequences.
14. **Server-Side Request Forgery (SSRF):** Where the server fetches a user-supplied URL, test pointing it to internal addresses rather than public ones.
15. **Missing CSRF protection on state-changing actions:** Inspect forms that place orders, register accounts, or alter state for per-session anti-forgery tokens to see if an external page could auto-submit them.
16. **No rate limiting or lockout on login:** Test how many consecutive failed login attempts can be sent before throttling or account lockout occurs.

> **Screenshot Checkpoint 3:** Capture proof at the exact moment each exploit succeeds—showing the modified request, DevTools/form manipulation, unauthorized data returned, manipulated checkout screen, or XSS execution—before refreshing or moving on.

### 5.2 Part 3 Deliverable Requirements

Confirm and document **at least 10 of the 16 checklist items**. Every documented item must include:

* Checklist item name
* Numbered, specific steps to reproduce (exact URLs, form fields, and values used)
* Evidence that the exploit worked (screenshot or captured request/response)
* Real-world business impact (who is harmed and how if shipped to production as-is)
* Recommended fix

---

## 6. Part 4: Vulnerability Remediation and Verification (25%)

Part 4 transitions from offense to defense by patching at least **3 distinct and unique vulnerabilities** drawn from any combination of Parts 1, 2, or 3.

### 6.1 Remediation Rules and Git Workflow

Fixes must address the **root cause** in the source code—merely hiding symptoms (such as suppressing an error message while leaving an unsafe SQL query intact) does not count as a valid fix. Follow this six-step workflow for each vulnerability:

1. **Create a Dedicated Branch:** Open a new branch per fix (for example, `fix/sqli-login`, `fix/idor-orders`, or `fix/price-tampering`).
2. **Implement the Code Fix:** Modify the source code to eliminate the root cause.
3. **Re-Test and Verify:** Restart the application and run the exact same Semgrep rule, Nuclei template, or manual Part 3 exploit to prove the vulnerability no longer succeeds.
4. **Commit:** Commit the verified change with a clear, descriptive message.
5. **Open a Pull Request:** Create a Pull Request into `main` (even if reviewing individually) to generate a clean, reviewable diff.
6. **Merge:** Merge the Pull Request into `main` once verification is complete.

> **Screenshot Checkpoint 4A:** Immediately after testing the patched code, capture the passing re-scan output or failed exploit attempt proving the fix works.
>
> **Screenshot Checkpoint 4B:** On GitHub, capture the clean before-and-after code diff in the Pull Request and record the commit or PR URL.

### 6.2 Part 4 Deliverable Requirements

For each of the 3 or more fixes, document:

* Vulnerability name, cross-referenced to its original finding in Part 1, 2, or 3
* File(s) changed
* Before-and-after code snippet (diff)
* Verification evidence (re-scan result or proof that the previous exploit now fails)
* Link to the GitHub commit or Pull Request

> **Face-to-Face Submission Note:** During face-to-face submission, team members must be prepared to explain their code fixes and reasoning directly.

---

## 7. Final Submission Package, Grading Rubric, and Peer Evaluation

Completing the technical work is only part of the grade; packaging the final deliverables properly ensures full credit across the remaining 20% for Report Quality and Team Reflection.

### 7.1 Consolidated Team Report Checklist

Submit **one** consolidated team document containing the following six sections, alongside the final state of the team's GitHub repository showing all remediation commits and merged Pull Requests:

1. **Team Member Names and Roles**
2. **Part 1 Report:** Semgrep SAST (5+ findings, rule-based vs. Assistant comparison, screenshots)
3. **Part 2 Report:** Nuclei and Nmap (6+ findings, Nmap recon, DAST mode, manual verification, coverage reasoning)
4. **Part 3 Report:** Business Logic Checklist (10+ confirmed items, exact reproduction steps, evidence, business impact, fixes)
5. **Part 4 Report:** Remediation (3+ distinct fixes, cross-references, diffs, re-test verification, GitHub PR/commit links)
6. **Team Reflection (~half a page):** Address what was hardest to find, what surprised the team, and what the team would check first when auditing a real application in the future.

### 7.2 Official Grading Rubric (100% Total)

The consolidated submission is graded against the following six criteria:

| Criteria | Excellent (90–100%) | Good (75–89%) | Fair (60–74%) | Poor (Below 60%) | Weight |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Part 1: Semgrep SAST** | 5+ findings with clear evidence; both rule-based and AI-assisted scans used and meaningfully compared | 5+ findings, but comparison between rule-based and AI-assisted scans is shallow | Fewer than 5 findings, or AI-assisted scan component is missing entirely | Scan not completed, or no genuine findings documented | **15%** |
| **Part 2: Nuclei / Nmap** | 5+ findings documented; Nmap recon included; DAST mode attempted; manual verification clearly shown | 5+ findings, but manual verification is weak or missing | Fewer than 5 findings, or Nmap/DAST component is missing | Scan not completed, or no genuine findings documented | **15%** |
| **Part 3: Business Logic** | 10+ checklist items confirmed, each with clear reproduction steps and real impact analysis | 7 to 9 items confirmed; reproduction steps present but impact analysis is thin | 4 to 6 items confirmed | Fewer than 4 items confirmed, or no real reproduction evidence provided | **25%** |
| **Part 4: Remediation** | 3+ vulnerabilities fully fixed and re-verified, with clean Pull Requests and clear before/after diffs | 3 fixes present, but verification or documentation is incomplete | Fewer than 3 fixes, or fixes are incomplete or non-functional | No real code changes made, or fixes do not address root cause | **25%** |
| **Report Quality & Clarity** | Professional and well-organized; correct CWE/OWASP terminology; clear, labeled screenshots | Organized and clear, with minor gaps in terminology or evidence | Understandable but disorganized, or missing evidence in places | Difficult to follow, or missing major required sections | **10%** |
| **Team Reflection** | Thoughtful and specific; demonstrates genuine understanding of root causes, not just symptoms | Present but generic | Minimal effort evident | Missing entirely | **10%** |

### 7.3 Separate Individual Contribution Evaluation

**Do not include the Individual Contribution Evaluation inside the main consolidated team report.** For transparency and privacy, each team member must submit this evaluation **individually** (via Google Classroom) for every **other** member of their team—never for themselves.

The instructor averages these scores and may adjust individual grades up or down from the team grade using this evaluation combined with direct evidence such as GitHub commit history and participation in scans. Each teammate is rated on a **1–5 scale** (5 = Exceptional, 4 = Strong/reliable, 3 = Adequate, 2 = Below expectations, 1 = Minimal/no meaningful contribution) across five criteria:

* **Attendance and participation** in team work sessions
* **Technical contribution** (actual scanning, testing, or coding performed)
* **Quality of documented findings** attributed to the member
* **Communication and responsiveness** to teammates
* **Reliability** (delivering assigned parts on time)
