# AI Starter Kit website (development)

The development site for the AI Starter Kit, at **dev.ai-starterkit.org**: plain files in this repository, built by [Jekyll](https://jekyllrb.com/) and served by GitHub Pages. There is no database, server or third-party host.

This is where the site is built and where content changes are made and checked. Until launch, **ai-starterkit.org** shows a placeholder published from [`ai-starterkit/website`](https://github.com/ai-starterkit/website). At launch, ai-starterkit.org switches to this repository and the placeholder repository is retired.

- **Changing words, cards, links or images:** read [CONTRIBUTING.md](CONTRIBUTING.md). Everything happens in GitHub; there is nothing to install.
- **AI coding agents (Claude Code, Codex):** read [AGENTS.md](AGENTS.md).

## How a change reaches the site

```
edit a file  ->  commit to main  ->  checks  ->  dev.ai-starterkit.org within minutes
```

1. Someone edits a file on github.com and commits it to `main`. For a bigger change, or one made by a coding agent, the change goes through a pull request first; **checks** (`.github/workflows/checks.yml`) run on it, and merging it commits it to `main`.
2. **Every change to `main` publishes** (`.github/workflows/publish.yml`): Jekyll builds the whole site, which first checks every content file against `_schema.yml`, then HTMLProofer checks internal links, images and alt text. If anything fails, nothing is published, the last good version stays up, and the failed run in the Actions tab names the file and the problem.
3. **Each version replaces the last.** The built site goes straight to GitHub Pages, with no `gh-pages` branch and no preview folders. GitHub documents up to 10 minutes.

Undo a change with the "Revert" button on its commit or merged pull request.

## What lives where

| Content | Where | Edited by |
|---|---|---|
| Page text: hero, introductions, section headings, calls to action | `_pages/<page>.md`, an ordered list of sections | Content owners |
| Resource cards on the assessment, policy, architecture and teaching pages | `_resources/<id>.md`, placed by `page`, `section` and `order` | Content owners |
| Home kit cards, About timeline, "How we work" | In the home and about pages' sections | Content owners |
| Teaching & Learning framework, tasks and comparison | `_data/teaching_learning.yml` | Content owners |
| Prompt & Skill Library entries | `_library/<id>.md` | Content owners |
| Site name, footer, menu, contact form | `_data/site.yml` | Content owners |
| UNC System Office case study | `_case_studies/unc.md` | Content owners |
| Images and logos | `assets/img/` | Content owners (upload in GitHub) |
| Digital Education Council use cases, reproduced as published | `_use_cases/<id>.html`, `_includes/dec-collection.html` | Maintainers only |
| Layout, components, styles, scripts, the architecture diagram | `_layouts/`, `_includes/`, `assets/` | Maintainers |
| The content schema and the site's only custom code | `_schema.yml`, `_plugins/starterkit.rb` | Maintainers |
| Site settings, build and publishing | `_config.yml`, `Gemfile`, `.github/` | Maintainers |

**A file's name is its ID.** `_pages/policy.md` is the page `policy` at `/policy/`; links anywhere on the site can say `policy`. Titles, headings and order can change freely; only renaming a file changes an ID, and the checks catch any reference left behind.

## Working on the site locally (maintainers)

Needs Ruby 3.3 and Bundler.

```sh
bundle install
bundle exec jekyll serve           # http://localhost:4000, rebuilds on save
bundle exec jekyll build           # build into _site/ (runs the content check)
bundle exec htmlproofer _site --disable-external --no-enforce-https
```

## Hosting

- **Repository:** this one, `ai-starterkit/website-dev`, public, on GitHub's free plan, which publishes public repositories with GitHub Pages at no cost. Anyone can view the files; only invited people can change them.
- **Pages:** Settings > Pages, source "GitHub Actions". The custom domain `dev.ai-starterkit.org` is set there; "Enforce HTTPS" on.
- **Domain:** DNS for ai-starterkit.org is in AXIM's Cloudflare account. `dev` is a CNAME to `ai-starterkit.github.io`, set to "DNS only" so GitHub can issue its HTTPS certificate.
- **Rules on `main`:** a ruleset blocks force pushes and deletion. It does not require a pull request, so content owners can commit straight to `main`; the publish workflow is the gate.
- **Search engines:** every page tells them not to index it (`_config.dev.yml`), and the password screen keeps casual visitors out until launch.

## At launch

1. Remove the password screen: delete the `password_gate` block in `_data/site.yml`.
2. In `.github/workflows/publish.yml`, build with `_config.yml` alone, so search engines may index the site, and delete `_config.dev.yml`.
3. In `ai-starterkit/website`, Settings > Pages: remove the custom domain `ai-starterkit.org`. Then set it here, in place of `dev.ai-starterkit.org`, and turn on "Enforce HTTPS". The DNS records for ai-starterkit.org and `www` already point to GitHub Pages and stay as they are; the `dev` record can go.
4. Archive `ai-starterkit/website`. Optionally rename it (for example to `website-placeholder`) and rename this repository to `website`; GitHub forwards the old names.
5. From then on, changes to `main` go straight to ai-starterkit.org. If a separate step to check changes before they go live is wanted after launch, it needs its own repository again.
- **Weekly link check:** `.github/workflows/links.yml` opens an issue when a resource link dies or moves.
- **Updates:** Dependabot proposes updates to the pinned Actions and gems monthly, as ordinary pull requests.

## History

Until launch, the site was built from a Google Doc by a custom Node script and hosted on Vercel. At launch the Doc's content was converted once into the files here, and the Doc, its sync and the Vercel project were retired; their record stays in L&A's archived build repository.
