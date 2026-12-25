# AGENTS.md
This file guides AI agents working on this skill repository.

## Project overview
This repository contains a skill project.
The goal: provide guides, FAQ, task tests and verified answers for users.

## Agent roles
1. **Reader Agent**
   - Read existing files: README, quick-start, user-guide, FAQ, sources, images.
   - Summarize and extract evidence.
   - Do not change original content unless requested.
2. **Review Agent**
   - Check completeness, evidence, links, limits, consistency.
   - Output review comments for review-report.md.
   - Accept / revise / reject with reasons.
3. **Task Agent**
   - Run the defined task tests, verify answers.
   - Follow the instructions in SKILL.md.

## Rules & boundaries
- Keep the original evidence and sources.
- If adding new content, attach real evidence and links.
- Do not create a separate skill or new repository.
- Preserve the earlier GitHub tutorial and existing materials.
- Check: decisions, evidence, limits, useful images, links.

## Workflow
1. Read → gather evidence
2. Run task test
3. Review and decide: accept / revise / reject
4. Write review result into review-report.md
