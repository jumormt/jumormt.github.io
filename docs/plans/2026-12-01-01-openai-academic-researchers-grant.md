# Plan: Add the OpenAI ChatGPT for Academic Researchers Grant

- **Date:** 2026-12-01
- **Epic:** E0: Site Maintenance Baseline
- **Status:** Done

## Tasks

- [x] Review project progress and earlier grant updates.
- [x] Check the available mail and official program terms for the workspace, seats, term, and any official award valuation.
- [x] Add the confirmed grant to News and Grants & Awards in `index.html`.
- [x] Verify the HTML, asset, and official link, then record the outcome in `docs/PROGRESS.md`.

## Evidence and wording

- The user reported receiving the grant. A December 1 OpenAI workspace invitation in the connected Gmail account confirms the official program name and the existence of the research workspace. The invitation gives no award-specific seat count, tier, term, or valuation. The approval email was not available in the connected mailbox.
- The [official program announcement](https://openai.com/index/chatgpt-for-academic-researchers/) describes the initial pilot, and the [Help Center](https://help.openai.com/en/articles/20001406-chatgpt-for-academic-researchers) distinguishes earlier terms from the new offer of three Plus seats for up to 12 months. Individual award terms determine the seat allocation and promotional dates.
- List the grant as in-kind research access. Use December 2026 for the News announcement, based on the workspace invitation. Add award-specific terms only when confirmed by the approval notice or workspace details.

## Verification

Parsed the HTML and confirmed one entry in each section, December News placement below the pinned items, the 2026 Grants & Awards placement, and a valid `images/new.gif`. The official program URL returned HTTP 200. Removing the two entries reproduces the prior HTML byte for byte. `git diff --check` passed. Browser inspection was unavailable. The changes are local.

## Follow-up: Approval email and grant terms

- [x] Read the supplied original approval email and compare its date with the public pilot and expansion terms.
- [x] Update News to the approval month and describe the pilot benefit in Grants & Awards.
- [x] Archive the original `.eml` in a private research grants folder on Google Drive and verify the uploaded file.
- [x] Verify the revised homepage entries and update the session record.

The original approval email is dated October 18, 2026. The [expansion announcement](https://openai.com/index/expanding-chatgpt-for-academic-researchers/) confirms that the pilot provided Pro access, and the pilot Help Center terms described up to five complimentary seats for 12 months with Pro-level limits. The email itself confirms approval and gives no individual seat allocation or monetary valuation. News now uses `10/2026`, and Grants & Awards states the pilot benefit without a monetary amount.

Archived the original EML under the private Drive folder `Academic / Research / Grants & Awards`. Drive metadata and the folder listing confirmed the original file type, matching size, expected parent, and owner-only access. Verified both HTML entries, News order, official URL, and GIF. The rest of the HTML matched the baseline byte for byte. `git diff --check` passed. The user requested publishing these entries alongside the Anthropic update.
