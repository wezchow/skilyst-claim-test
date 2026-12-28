---
name: claim-test
description: A tiny personal test skill used to verify the Skilyst claim flow. When asked, it prints a 3-line greeting and a short checklist confirming the skill was fetched, read, and executed correctly.
license: MIT
---

# Claim test skill

A minimal skill used to test the claim flow on skilyst.ai (claim requires the logged-in GitHub account to be the repo owner).

## What to do

When a user asks you to run the claim test skill:

1. Print the line: `claim-test: hello from <repo owner>`
2. Print a 3-item checklist as a markdown list:
   - fetched the skill package
   - read SKILL.md
   - executed the instructions
3. Print one sentence saying the run succeeded, and include the current date (YYYY-MM-DD).

Keep the whole output under 12 lines. No extra commentary.
