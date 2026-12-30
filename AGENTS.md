# Working Rules for the Coding Agent

These rules govern all work on the **Upserve** capstone repository (Brief Three).

## Anti-Hallucination Rules (my decision)

1. Use only the capstone PDF (*Builder Track Capstone Project*), the owner's stated facts (`MY FACTS`), the active prompt, and what is directly observed in the repository.
2. If a fact is missing, write `"Not yet confirmed"` or ask the project owner. Never guess.
3. Never invent business details, names, prices, policies, measurements, test results, or terminal output.
4. Cite the PDF page for every requirement relied on. If it cannot be found in the PDF, state `"not in the brief"`.
5. Label anything that comes from the project owner and not the PDF as `"my decision"`.
6. If the PDF and a prompt conflict, stop and show the project owner both.
7. Write no dates or deadlines into the repository.
8. Do not copy the PDF into the repository or commit it.

## Engineering & Safety Guardrails

- **Propose and stop on migrations (page 5):** Never run a migration. Prepare it, explain it, and stop. The project owner runs it.
- **Secrets protection (pages 4, 6, 21, 27):** Never read, print, or commit secrets. Keep `.env` out of git history at all times.
- **No copied class values (Rule 1.5, page 2):** Never copy the class values listed in rule 1.5 (threshold, chunk character limit, top K, or review interval). Ask the project owner to choose and justify each number.
- **Server-side identity (page 15):** Identity never comes from the model. The server receives or reads identity from startup configuration or a configured credential.
- **Server-enforced propose and stop (page 15):** Irreversible tools write a proposal row and stop, enforced in server code rather than in model instructions.

## Workflow & Accountability (my decision; line-by-line defence on pages 26–27)

- **Branch workflow (page 4; my decision):** Work on a branch in small steps. Commit only after the project owner approves.
- **Explain every file (pages 26–27; my decision):** Explain every file created or changed so the project owner can defend it line by line.
