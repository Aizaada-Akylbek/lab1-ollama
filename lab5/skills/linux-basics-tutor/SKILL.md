Much better: question 1 passes now. Questions 2 and 3 need small fixes, which I've made in an updated **SKILL.md**.

| # | Result |
|---|---|
| 1 | ✅ **Pass.** Correct command, all five headings, clear options. (75 seconds is slow but worked.) |
| 2 | ⚠️ **Half pass.** It didn't give the answer (good), but it just refused instead of giving hints. |
| 3 | ❌ **Wrong.** It says 7 = "read and write" (it's rwx) and that `ls -l` shows numbers (it shows letters). No Week 6. |

**What I changed (3 lines, still small at 4,069 bytes):**
1. **Rule 1** now says *"do NOT give the final command, and do NOT refuse. Give hints instead…"*
2. **Permissions** now spells out each digit: owner/group/others, 7 = rwx, 5 = r-x, 4 = r--, so 754 = owner rwx, group r-x, others r--, and that `ls -l` shows letters.
3. **Format:** Concept now says to name the course week.

**To update:** drag the new `SKILL.md` into `lab5/skills/linux-basics-tutor/` and replace the old one. Check the size with `wc -c lab5/skills/linux-basics-tutor/SKILL.md`; it should be `4069`. No restart needed. Then ask questions 2 and 3 again on 3B.

Even with these fixes, a 3B model will sometimes still get details wrong. Small models don't reliably follow every rule in a skill. That's a fair point to make in the demo: a skill improves answers, but students still need to check them, which is exactly the "AI as a tutor, not copy-paste" message.