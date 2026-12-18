# CLAUDE.md

Guidance for Claude (and other AI assistants) working in this repository. A rule marked *Happened* comes from a real incident.

## What this repo is

The **public** academic website of Yuanchao Ma, built with the Academic Pages Jekyll template and served by GitHub Pages at https://yma-94.github.io.

- This repository is public. Everything committed here, including Git history, is visible to anyone.
- It is a **publishing target only**. It is not the source of truth for CV data.
- Canonical, verified CV records live in a separate **private** repository. Content here is a curated public projection of approved records.

## Hard rules

1. **Never publish without explicit approval.** Pushing to the deploy branch publishes the site. Work on a feature branch and open a PR. The user merges; assistants do not push to the deploy branch.
2. **Public content only.** Include a record only if the user has approved it as PUBLIC. Never commit:
   - phone numbers, home or office addresses, date of birth, personal email addresses;
   - submitted, under-review or in-preparation work unless the user approves listing it, and then with its exact status;
   - unpublished findings, grant budgets or reviews, confidential project details;
   - internal notes, audit files, handoff logs, links to private Drive folders or to the private CV repo.
   If something private is committed by mistake, stop and tell the user: removing it from history requires a rewrite and a force-push, which only the user may authorize.
3. **Accuracy over impressiveness.** Keep publication status (published, accepted, submitted), presentation type (invited vs contributed), funding role (PI, co-PI, co-applicant) and supervision type (formal vs mentorship) exactly as recorded in the verified source. Do not infer or embellish.
4. **Do not hand-edit generated content** once a generation pipeline exists. Change the private source and regenerate. Until then, flag any manual content edit in the PR description.
5. **Never claim a deployment succeeded** without checking the live site or the Pages build status.

## Current state (2026-12-18)

- GitHub Pages deploys from `master` at `/` (legacy build). Any change to `master` publishes the site.
- `master`: placeholder `index.html` only.
- `dev`: unmodified Academic Pages template (June 2024): sample posts, publications, talks and config values still in place. Feature branches target `dev`.
- Ask the user before changing the deploy branch or branch layout.

## Template map (Academic Pages)

- `_config.yml`: site title, author sidebar, academic profile links (ORCID, Google Scholar), `exclude` list
- `_pages/`: about (home), cv, publications, talks, teaching, portfolio
- `_publications/`, `_talks/`, `_teaching/`, `_portfolio/`: one Markdown file per item
- `files/`: downloadable PDFs (public CV)
- `markdown_generator/`: TSV/BibTeX-to-Markdown scripts; the intended entry point for generated content
- `_posts/`, `_drafts/`: blog; remove samples if unused

Remove all template sample content before the first real deploy. Add `CLAUDE.md` and any other assistant files to `exclude` in `_config.yml` so they are not served as pages.

## Workflow

1. Read this file and the open PRs before changing anything. Check the local clone for unpushed commits and uncommitted changes, report them, and never push from a clone you have not checked. *Happened: an old clone held unpushed commits with unaudited CV content.*
2. **Plan first.** Write a checklist of what done looks like and the steps; ask all open questions at once, each with a recommendation; start only once the user approves.
3. Create a branch: `site/<short-description>`.
4. Make the change; build locally: `bundle install && bundle exec jekyll serve`.
5. Check: build passes; no broken internal links; no private data (search the diff for phone/address patterns, personal emails, "submitted", "draft", "TODO").
6. Commit with the GitHub noreply address, never a personal email. *Happened: the first commits of this repository expose a personal email address.*
7. Open a PR listing what changed, which records were added or updated, and anything needing the user's decision.
8. Wait for the user to review and merge.

## Files and documents

- No machine paths (`C:\Users\...`, home folders) in any file, commit message or PR: this repository is public, and such paths name a person.
- Write so that a reader with no access to the conversation understands: never refer to a rule or item by a number from a chat.
- Keep this file short; it is loaded in every session. When adding a rule, remove any rule it makes redundant.

## Writing style

- Professional academic English; concise, no filler.
- Research identity framed as an engineer working at the intersection of AI and healthcare, not as a list of buzzwords.
- The site should communicate a coherent research identity, not reproduce the full CV.
