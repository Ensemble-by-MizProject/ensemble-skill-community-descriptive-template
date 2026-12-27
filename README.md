# Ensemble Descriptive World-Mechanics Skill Template

Starter repository template for publishing a **descriptive world-mechanics** `SKILL.md` for Ensemble, verified and sealed with `Ensemble-by-MizProject/ensemble-skillchecks-ci`.

Unlike concise tone/craft coaching guides, descriptive skills document concrete setting mechanics (power systems, elemental or magic interaction tables, regional rules, and hard costs) plus guidance for handling evolving live-service lore, no-browser/offline collaboration, and author-directive primacy.

## Choosing the Right Community Skill Template

| Template | Repository | Best For | Default Taxonomy |
|---|---|---|---|
| **Single Craft Skill** | `Ensemble-by-MizProject/ensemble-skill-community-template` | One focused prose, dialogue, pacing, or AO3 publishing guide | `craft` / `prose-and-dialogue` |
| **Bundled Multi-Skill Pack** | `Ensemble-by-MizProject/ensemble-skill-community-template-bundled` | A pack of related skills users can cherry-pick independently | `craft` / `pacing-and-structure`, `publishing` / `html-and-accessibility` |
| **Descriptive World-Mechanics (This Repo)** | `Ensemble-by-MizProject/ensemble-skill-community-descriptive-template` | Deep fandom mechanics, elemental/magic systems, evolving live-service lore, and worldbuilding rules | `lore` / `descriptive-world` (or `canon` / `fandom-mechanics`) |

## Canonical Skill Taxonomy (`category` / `subcategory`)

Add matching `category` and `subcategory` keys in your `SKILL.md` YAML frontmatter so Ensemble Desktop and the Marketplace can filter your skill cleanly:

| Category | Valid Subcategories |
|---|---|
| `craft` | `prose-and-dialogue`, `pacing-and-structure`, `character-and-relationships`, `genre-and-tone` |
| `canon` | `fandom-mechanics`, `fandom-dossier`, `timeline-and-continuity`, `crossover-integration` |
| `lore` | `descriptive-world`, `magic-and-power-systems`, `factions-and-politics`, `lore-graph-templates` |
| `publishing` | `workskin-and-layout`, `tagging-and-metadata`, `html-and-accessibility` |
| `utility` | `beta-and-proofing`, `research-and-intake`, `localization-and-scripts` |

## Required Frontmatter Metadata

Every standalone `.md`, `.tar.gz`, or `.zip` skill package imported into Ensemble requires these YAML frontmatter keys so Ensemble can validate and place it under `ensemble://skills/community/<author>/<name>`:

- `name`: lowercase slug (`2` to `64` chars, matching the folder name)
- `author`: author handle slug (normalized to repo owner on remote GitHub installs)
- `version`: strict SemVer (`MAJOR.MINOR.PATCH`)
- `description`: concise summary (minimum `10` characters)
- Recommended: `category`, `subcategory`, `fandom`, and `tags`

## Installing Online or Offline in Ensemble

- **From GitHub (sealed release):** Open **Skills** or **Marketplace > Skills** in Ensemble and inspect `https://github.com/<owner>/<repo>`. Ensemble verifies the sealed release tag, `bundle-manifest.json`, commit SHA, and SHA-256 digests before installing.
- **Offline `.tar.gz` / `.zip` / `.md` import:** Download the release archive (`ensemble-skills-<version-id>.tar.gz` or `.zip`) or a properly tagged `.md` file, then choose **Import Local Skill** in Ensemble Desktop. Ensemble validates archive safety (no symlinks, traversal, or scripts), verifies CI digests when present, checks required frontmatter, and lets you cherry-pick skills to install.

## Curated Reference Links & Safety Policy

Because live-service games and ongoing series evolve past model training cutoffs, descriptive skills may cite curated HTTPS reference domains (such as `*.fandom.com`, `*.wiki.gg`, `*.miraheze.org`, `en.wikipedia.org`, `wiki.hoyolab.com`, `www.sekaipedia.org`, `www.reddit.com`, `forums.spacebattles.com`, and `www.youtube.com` / `youtu.be`). All non-allowlisted URLs, non-HTTPS schemes, executable blocks, CLI instructions, invisible Unicode characters, and raw emojis remain blocked by `Ensemble-by-MizProject/ensemble-skillchecks-ci@v1`.

Always include:
1. A **No-Browser / Offline Fallback** telling agents without browser access to ask the writer for excerpts instead of inventing mechanics.
2. **Author-Directive Primacy** so the writer's custom AU rules always outrank default canon guidance.

## Release & CI Pipeline

Pushes to `main` run `.github/workflows/skills-ci.yml` (`Ensemble-by-MizProject/ensemble-skillchecks-ci@v1`), producing:

- `bundle-manifest.json`
- `skills-index.json`
- `verdict-summary.md`
- `ensemble-skills-<version-id>.sha256`
- `ensemble-skills-<version-id>.tar.gz`
- `ensemble-skills-<version-id>.zip`
