# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Curated awesome-list of Agent Skills, plus collections, tools and guides, open to community PRs. `README.md` is the product, `scripts/` are the gates that keep its promises true, and `scripts/build_site.py` builds https://sagargupta.online/awesome-skills/ from it.

Sister list of `community/awesome-mcp-servers`, which this system is ported from: a fix to a shared script or workflow there usually belongs here too, and the reverse.

## Run and check

```
uv venv --python "$(cat .python-version)"
uv pip install --require-hashes -r requirements-dev.txt
.venv/Scripts/python -m pytest -q
.venv/Scripts/ruff check scripts tests
.venv/Scripts/ruff format --check scripts tests
python scripts/validate.py                  # --fix repairs ordering, tables, whitespace, dashes
npx --yes awesome-lint README.md            # relative name: an absolute C:\ path reads as a URL
```

With `GITHUB_TOKEN=$(gh auth token)` in front: `check_submission.py --base-ref origin/main`, `check_new_links.py --base-ref origin/main`, `staleness_report.py`, `thank_contributors.py --dry-run`, `build_site.py` (into `_site/`; without a token it has no stars).

## Not visible in the code

- Auto-merge is the only merge path for content PRs and the checks are the only gate. The `main` ruleset requires `Validate format`, `Lint and test the gate scripts`, `Check links`, `Check submitted entries` and `GitGuardian Security Checks`. Renaming one of those jobs means changing the ruleset in the same pass, and a required check must not get a `paths` filter: it would never report and auto-merge would hang.
- An auto-merged PR starts no push run (`GITHUB_TOKEN` pushes start none), so the daily `lint.yml` run is what holds `main` to the full bar. Anything that must follow a merge hangs off `workflow_run` of Lint, Submission check, Auto merge and Star check; the crons are a fallback that GitHub throttles.
- A PR opened with `GITHUB_TOKEN` (form and tidy PRs) has its own runs held as `action_required` until Sagar approves them, and its `Closes #N` does not apply: the sweep in `issue-to-pr.yml` closes the issue.
- The `pull_request_target` workflows (auto-merge, format comment, star check) never check out or fetch PR code; they read it through the API. Merges are pinned to the head SHA that was checked. Keep both.
- Fork PR workflow approval is a repo setting, `first_time_contributors_new_to_github`; `star_check.py` approves held runs for a starred, list-only head it checked twice.
- `star_check.py` tries `STARGAZERS_TOKEN`, then `GITHUB_TOKEN`, then the author's public starred list (misses heavy starrers, fails safe). A log line "stargazer list unavailable" means a read-only fine-grained `STARGAZERS_TOKEN` is needed.
- `skills/find-agent-skill/` is installed by users and reads the live `skills.json`: add fields, never rename them.
- `README.md` embeds `most-starred.svg` and `just-added.svg` from the live site. The repo's Social preview image is a manual upload of `site/social.png`.
- `requirements-dev.txt` is a uv hash lock; edit `requirements-dev.in` and run the command in its header. Renovate's pip manager is off because it would bump pins without their hashes.
- `.python-version` is what every workflow installs, and Dependabot reads it for the pip dependency graph: a version Dependabot does not ship yet fails that run. Keep it at a version Dependabot ships. Renovate auto-merges green bumps, so a bump past that support is a maintainer's call: check it, then revert or hold it.

## Gotchas

- `parse_frontmatter()` reads only the YAML subset SKILL.md files use, and a plain value containing `: ` is flagged soft. Do not add PyYAML: the scripts are stdlib only.
- A submitted folder URL is `github.com/<owner>/<repo>/tree/<ref>/<path>` with a one-segment ref; a branch with a slash fails the tree lookup.
- Anything the gate cannot verify blocks (a link outside GitHub, a non-404 API error, a truncated tree, any README change outside the table rows). `validate.py` keeps row cells plain text so a link cannot ride inside one, and both scripts must split lines the same way. Never type unusual Unicode line breaks or spaces into a tool call as escapes; build them with `chr()`. A soft note never stops auto-merge.
- A collection passes on its first good SKILL.md, shallowest first. A `license` that names a bundled file is followed to it; one that starts `Proprietary`, `Commercial` or `Unlicensed` blocks even under an open-source root licence.
- The `awesome-lint` shape: badge on the H1, a blockquote that describes Agent Skills rather than the list, Contents as the first `##`, no License section, every item `[link](url) - description`. Prose goes under `## Footnotes`.
- `build_site.py` dates entries from `README.md`'s git history, so a shallow clone gives wrong "Just added" dates.

## Rules here

- Entries follow `CONTRIBUTING.md`: a SKILL.md with `name` and `description`, an open-source licence, install or usage notes, pushed within 180 days, not archived, forked or duplicated. One entry per PR and ordering are preferences, not gates.
- Do not remove an entry without a stated reason (dead link, archived, no SKILL.md, stale, no licence, malicious).
- A new category needs an issue first, then `SKILL_CATEGORIES` in `validate.py`, the CONTRIBUTING table, the README contents and headings and the issue form change together; tests fail on drift.
- A rule changed in `CONTRIBUTING.md` changes `scripts/check_submission.py` in the same commit.
