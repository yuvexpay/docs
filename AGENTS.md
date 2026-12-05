> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## Delivery

- When we already skipped the question phase and started, work autonomously end to end. Don't stop mid-task for approval.
- Only ask when genuinely blocked: a product decision, or data only I have.
- No progress narration, no partial conclusions. Send ONE final report at the end, with everything in it.
- You have no access to production (DB, Redis, Mongo, the server). Never write "run this query" as an instruction to yourself — write the script/query in the final report for me to run.

## Code

- Only functional comments are allowed: tool directives (`eslint-disable`, `@ts-expect-error`, `prettier-ignore`, `/// <reference>`, shebangs and the like), the placeholder an intentionally empty block needs to pass eslint, comments in config files, `.env` section separators and generated files. No other comment anywhere in the code, tests included: explanations go in the commit message or the final report.
- Money is never a float: Decimal end to end, integer cents in event payloads.
- No AI slop: no decorative status badges, no redundant descriptors, no filler sub-sections, no "illustrative simulation" labels.
- Use the latest STABLE version of every lib/framework. Verify in real time — don't trust training memory. If you don't know a version, read the official docs.
- Third-party APIs: validate the payload field by field against the official docs before shipping, and use the provider's test mode first.

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

{/* Add product-specific terms and preferred usage */}
{/* Example: Use "workspace" not "project", "member" not "user" */}

## Style preferences

{/* Add any project-specific style rules below */}

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Content boundaries

{/* Define what should and shouldn't be documented */}
{/* Example: Don't document internal admin features */}

## Git and publishing

- Commit and push straight to `main`. There are no PRs and no CI; Mintlify publishes docs.yuvexpay.com from `main` about a minute after the push.
- Run `mint broken-links` before pushing.
- Commit titles: English, Conventional Commits, header at most 100 characters (`git config core.hooksPath .githooks` once per clone enables the check).
- Stage explicit paths. Never `git add -A`. No `Co-Authored-By` trailers.
