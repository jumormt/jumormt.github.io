# Plan: Add Anthropic Claude Team Research Support

- **Date:** 2026-12-01
- **Epic:** E0: Site Maintenance Baseline
- **Status:** Done

## Tasks

- [x] Check related grant history, the Anthropic email, and the official program page.
- [x] Add Claude Team research support to News and Grants & Awards.
- [x] Verify both entries and the official link, then update progress.
- [x] Prepare the Claude and OpenAI homepage updates for the requested commit and push to `main`.

## Evidence and wording

- Anthropic's October 15, 2026 email confirms the organization was enrolled in the [Claude Team plan for scientists](https://claude.com/programs/team-plan-for-scientists) by that date. Use October 2026 for the News item.
- The user supplied the allocation of 20 Claude Team seats. Anthropic's official program page describes seats within a research group's workspace and lists a range of 1–25. Describe the benefit as research access under the Team plan. The sources do not establish an individual seat mix, start or end date, or monetary value.

## Verification

Parsed both sections and checked the dates, chronology, 20-seat wording, and News GIF. The official program link returned HTTP 200. Removing the four research-access items reproduces the baseline HTML. `git diff --check` passed, and a fresh fetch confirmed `main` matched `origin/main` before committing.
