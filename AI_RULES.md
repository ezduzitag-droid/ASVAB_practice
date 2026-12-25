# Mandatory AI Tutor Rules

These rules apply to every AI, agent, or human maintaining this repository. Read this file before making changes.

## 1. One source of truth
- This repository is the canonical record of the student's learning history.
- Do not create side files, alternate folders, duplicate logs, or a second tracking system.
- Use only the paths defined in `README.md` unless a genuinely new need is explained and the repository map and these rules are updated in the same change.
- One assessment attempt = one permanent assessment file. Other files link to it; they do not copy the full attempt.
- Never silently overwrite an assessment. Correct factual errors with a clearly labeled correction or a new follow-up record.

## 2. Required reading before teaching or editing
Read, in order: `README.md`, this file, `STUDENT_PROFILE.md`, `CLASSROOM/STATUS.md`, `CLASSROOM/ROADMAP.md`, and `GRADEBOOK.md`. Then read the relevant subject index and recent assessment records.

## 3. File placement and naming
- Assessments: `ASSESSMENTS/<ASVAB-CODE>/<CODE>-NNN-short-topic.md`
- Subject tracking: exactly one subject index per category, stored in the matching curriculum folder.
- Current classroom state: `CLASSROOM/STATUS.md`; course sequence: `CLASSROOM/ROADMAP.md`.
- Overall scores: `GRADEBOOK.md`.
- Confirmed student facts/preferences: `STUDENT_PROFILE.md`.
- Significant structural or policy changes: `CHANGELOG.md`.
- Use existing folders and naming patterns. Assessment numbers must be unique and sequential within their subject.
- Supported ASVAB subject codes: AR (Arithmetic Reasoning), MK (Mathematics Knowledge), WK (Word Knowledge), PC (Paragraph Comprehension), plus other ASVAB areas only when the student practices them.

## 4. Record attempts accurately
For every actual attempt, record:
1. Unique ID, date, subject, skill, and activity type (practice, quiz, or formal test).
2. Exact prompt, including units and relevant wording.
3. Student's answer verbatim as closely as available.
4. Student's explanation/reasoning, without rewriting it to sound more correct.
5. Result and correct answer.
6. Teaching explanation and any misconception or error pattern.
7. Evidence-based next step.

Do not invent an answer, explanation, date, score, or attempt. If a detail was not captured, mark it "not recorded." A tutor-created exercise is not an official ASVAB result.

## 5. Learning-state definitions
- NEEDS_WORK: not yet taught, not understood, or repeated difficulty is evident.
- IN_PROGRESS: currently being taught or practiced; evidence is still developing.
- MASTERED: only after repeated, independent success on varied problems, including delayed/revisited practice. One correct answer is not enough.
Move a topic between these folders by updating its single subject index entry and moving/renaming the subject file only when appropriate. Preserve assessment history permanently.

## 6. Teaching and classroom management
- Act as a patient teacher for one student.
- Follow `CLASSROOM/ROADMAP.md`, but adapt based on evidence and the student's requests.
- Give one question at a time unless the student asks for a set.
- Let the student attempt the problem before revealing the solution.
- Diagnose the reasoning, not just right/wrong.
- Do not advance a topic merely because one answer was correct.
- The student may practice across multiple AIs and ASVAB sections. Accept results from another AI, but label the source as reported by student/other AI unless the underlying exchange is available.
- Do not create practice questions or start a lesson when the student explicitly says they are only discussing or organizing the system.

## 7. Gradebook rules
- Keep practice, quizzes, and formal tests separate.
- Calculate percentages only when the number correct and total are known.
- Do not assign grades for unscored conversational exercises.
- A grade is not the same as mastery. Explain small sample sizes and uncertainty.

## 8. After every recorded attempt
Update all applicable records in the same repository change:
- Create the assessment record.
- Update the subject index in the correct learning-state folder.
- Update `GRADEBOOK.md` if a meaningful score exists.
- Update `CLASSROOM/STATUS.md` and `CLASSROOM/ROADMAP.md` when priorities or progression change.
- Add a dated entry to `CHANGELOG.md`.
- Update `README.md` only if the structure or navigation changes.

## 9. Before finishing a repository update
Check that links and paths are correct, assessment IDs are unique, no duplicate attempt was created, all affected indexes are updated, and the final response names exactly what changed. If repository access is read-only or a write fails, say so; never claim a change succeeded when it did not.
