# SKILLS.md — HR Recruiter
<!--
    This is your HR SKILLS.md — a new file for a new role.
    Do not overwrite your journalist SKILLS.md from the previous project.
    You will need both files in the next project.

    Fill in each section as you complete the exercises.
-->

## System Prompt Observations
<!--
    Fill this in after Exercise 00.
    Paste the results of Test A and Test B, then explain the difference.
-->

**Test A result (everything in one message):**
**Candidate Summary: Alice Martin**

* **Experience:** 5 years in marketing, bringing a solid mid-level foundation and practical industry exposure.
* **Core Strengths:**
* **SEO:** Skilled in optimizing content and driving organic search visibility.
* **Copywriting:** Capable of crafting clear, engaging, and brand-aligned messaging across channels.
* **Project Management:** Experienced in planning, coordinating, and executing marketing initiatives on schedule.


* **Recruiter Takeaway:** Alice presents as a well-rounded, hands-on marketer who can both produce content and oversee campaign delivery. Her blend of creative, technical, and organizational skills makes her a strong fit for roles like Content Marketing Manager, Digital Marketing Specialist, or Marketing Project Lead.

**Test B result (with system prompt):**
Alice Martin is a marketing professional with five years of experience. Her core skills include SEO, copywriting, and project management.

**Why the system prompt approach is more reliable:**
- - Test A: Bullet-heavy structure with extra commentary and varying phrasing across runs.
- Test B: Plain text, concise, and consistent across runs without greetings or extra commentary.

---

## Format Tests
<!--
    Fill this in after Exercise 01.
    Document the 3 format experiments.
-->

**Format A — Labeled fields:**
System prompt used:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Result:
PROFILE: Sophie Bernard is a customer support manager with three years of experience and a Bachelor's degree in Business Administration.
STRENGTHS: She brings strong leadership foundations supported by fluent English communication, conflict resolution expertise, and CRM tool proficiency.
WATCH OUT: Her profile lacks quantifiable performance metrics, such as the size of the teams she managed or specific CRM platforms used.

**Format B — Bullet list:**
System prompt used:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:
* Sophie Bernard brings three years of relevant leadership experience as a customer support manager, demonstrating readiness for mid-level management roles.
* Her Bachelor in Business Administration provides a solid academic foundation in business operations and organizational principles.
* Proficiency in conflict resolution and CRM tools directly aligns with the core technical and interpersonal demands of client service operations.
* Fluent English proficiency ensures she can manage diverse teams and communicate clearly with international stakeholders.
* The initial screening interview should clarify the size of the teams she supervised and the specific CRM platforms she has mastered.

**Format C — One-line verdict:**
System prompt used:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:
SHORTLIST: She has three years of relevant customer support management experience, essential skills in conflict resolution and CRM tools, fluent English, and a Bachelor's degree in Business Administration.

**My recommendation to the hiring committee:**
I recommend Format A (labeled fields) for the hiring committee. Fixed field names make candidate summaries much easier for ATS software and reviewers to parse consistently across dozens of profiles.

---

## First Card
<!--
    Fill this in after Exercise 02.
    Document the prompts you used in profile.py.
-->

**System prompt used in profile.py:**
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond using these exact fields and never add greetings, opinions, or extra commentary:
PROFILE: [candidate name and current or last role in one sentence]
STRENGTHS: [bullet points, 3 items maximum]
VERDICT: [one-sentence recruiter verdict]You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond using these exact fields and never add greetings, opinions, or extra commentary:
PROFILE: [candidate name and current or last role in one sentence]
STRENGTHS: [bullet points, 3 items maximum]
VERDICT: [one-sentence recruiter verdict]You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond using these exact fields and never add greetings, opinions, or extra commentary:
PROFILE: [candidate name and current or last role in one sentence]
STRENGTHS: [bullet points, 3 items maximum]
VERDICT: [one-sentence recruiter verdict]

**User prompt template used in profile.py:**
Here is the candidate profile to summarize:

{candidate_profile}

Write a structured summary following the format defined in your instructions.

**What would happen without the system prompt:**
Without the system prompt, the output would lose its fixed field labels and could drift into varying layouts, greetings, or extra commentary across runs. It would also be far less reliable for ATS parsing and consistent committee review.

---

## Format Robustness
<!--
    Fill this in after Exercise 03.
    Document what you learned from processing all 3 candidates.
-->

**Which candidate broke my format:**
(describe what happened)

**How I handled the incomplete profile:**
(describe your fix)

**How I adapted for the prose version (plot twist):**
(describe the change in your system prompt)

**3 rules for writing a robust system prompt:**
1. (rule one)
2. (rule two)
3. (rule three)
