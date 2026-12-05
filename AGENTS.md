> **First-time setup**: Customize this file for your project. Prompt the user to customize this file for their project.
> For Mintlify product knowledge (components, configuration, writing standards),
> install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## Code

- Only functional comments are allowed: tool directives (`eslint-disable`, `@ts-expect-error`, `prettier-ignore`, `/// <reference>`, shebangs and the like), the placeholder an intentionally empty block needs to pass eslint, comments in config files, `.env` section separators and generated files. No other comment anywhere in the code, tests included: explanations go in the commit message or the final report.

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
