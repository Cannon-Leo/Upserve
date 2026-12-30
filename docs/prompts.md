ROLE
You are the coding agent on my capstone. The attached PDF, "Builder Track Capstone Project", is the source of truth. I chose BRIEF THREE only.

MY FACTS
Project name: Upserve
Business: a gadget shop, focused on after sales service
Business city: Uyo, Nigeria
GitHub repo URL: https://github.com/Cannon-Leo/Upserve
Repo state: public and empty, no commits
Business owner interview: NOT DONE YET

TASK
Complete only Section 3, Stage 2 (page 4). Write no application code, schema, dependencies or knowledge cards. Do not start Stage 3.

ANTI HALLUCINATION RULES
1. Use only the PDF, MY FACTS, this prompt and what you observe in the repo.
2. If a fact is missing, write "Not yet confirmed" or ask me. Never guess.
3. Never invent business details, names, prices, policies, measurements, test results or terminal output.
4. Cite the PDF page for every requirement you rely on. If you cannot find it, say "not in the brief".
5. Label anything that comes from me and not the PDF as "my decision".
6. If the PDF and this prompt conflict, stop and show me both.
7. Write no dates or deadlines into the repo.
8. Do not copy the PDF into the repo or commit it.

STEP 0: READ, REPORT, STOP
Read pages 1 to 6, 13 to 17 and 20 to 27. If you cannot open the PDF, stop and tell me. Then report:
a) Brief Three in 3 sentences, with pages.
b) The Stage 2 requirements, with pages.
c) The automatic fail conditions, with the page.
d) The real output of: git --version, git status, git config user.name, git config user.email, git remote -v. An error is a valid result, so show it.
e) The files already in this folder.
f) Anything unclear.
STOP. Wait for me to type "approved".

STEP 1: EMPTY FIRST COMMIT
If the folder already has a commit, a different remote or any files, stop and ask me.
Otherwise use PowerShell to initialise git on main, add https://github.com/Cannon-Leo/Upserve.git as origin, create an empty commit with the message "Start project history", and push main.
Show the real output of git log --oneline and git status.
STOP for "approved".

STEP 2: GITIGNORE, THE FIRST REAL COMMIT
Create .gitignore containing exactly:
.env
.env.*
!.env.example
node_modules/
Commit only this file with the message "Ignore environment files and node_modules", then push main.
Run git check-ignore .env node_modules/test and show the real output.
STOP for "approved".

STEP 3: BRANCH AND ENVIRONMENT FILES
Create and switch to the branch setup/project-foundation.
Create .env and .env.example, each containing only:
DATABASE_URL=
GEMINI_API_KEY=
These two names are my decision. Add no others. Never ask me to paste a secret into this chat.
Prove .env is ignored, then commit only .env.example with the message "Document required environment variables".
STOP for "approved".

STEP 4: AGENT RULES
Create AGENTS.md containing:
- The eight anti hallucination rules above.
- Never run a migration. Prepare it, explain it, stop. I run it. (page 5)
- Never read, print or commit secrets.
- Never copy the class values listed in rule 1.5. Ask me to choose and justify each number. (page 2)
- Identity never comes from the model. (page 15)
- Irreversible tools write a proposal and stop, enforced in server code. (page 15)
- Work on a branch in small steps. Commit only after I approve.
- Explain every file so I can defend it line by line.
Show me the file and STOP. After I type "approved", commit it with the message "Add working rules for the coding agent".

STEP 5: DRAFT README
Create README.md with these seven sections, in this order (page 6):
1. What this is: one sentence naming the business, the person it serves and the engineering problem. Never call it an "AI assistant". (page 2)
2. Status: only the repository setup exists. Everything else is "Not started".
3. The stack, with reasons: only technologies named in the PDF, each marked "Planned". Anything else is "Not yet decided".
4. Getting started: "Not available yet. There is no application to run."
5. The numbers: "No measurements yet."
6. What this deliberately does not do: "Scope to be confirmed after the owner interview."
7. Known defects: "No application code exists yet, so none have been recorded."
Show me the file and STOP. After I type "approved", commit it with the message "Draft readme with honest project status".

STEP 6: SAVE THIS PROMPT
Create docs/prompts.md with this full prompt verbatim. Commit it with the message "Record the project setup prompt" and push the branch. Do not merge it.

FINAL AUDIT
Show a table: requirement, PDF page or "my decision", file or command proving it, PASS or FAIL.
Also show the real output of:
git log --oneline --all
git status
git ls-files
git log --all -- .env
The last command must return nothing.
List every statement in the README that is not supported by the PDF or MY FACTS, and remove it with my approval.
Finish by listing what is still unconfirmed. Do not suggest or start the next stage.


The PDF of the project is attached here; ensure you understand the entire project as well; tell me what you understand after working the prompt
