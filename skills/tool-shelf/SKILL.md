---
name: tool-shelf
description: "A checked shelf of outside agent skills and open-source apps (web design, diagrams, SEO, media, self-hosting). Use when asked for a tool or skill for a job, before building something a shelf item already does, or for /tool-shelf."
argument-hint: "(empty: list the shelf) | <need, e.g. landing page, diagram, voice> | add <repo URL>"
---

# Tool shelf

A short list of outside skills and open-source apps that have been looked at once, with what each is for, how to install it, and what to watch for. It links to them. It does not copy them: none of their files live in this repo.

## How to use the shelf

1. Match the need to a row below. If nothing fits, say so and carry on without the shelf. Do not stretch a row to fit.
2. Recommend at most two items, with the reason and the cautions from the row.
3. Install nothing on your own. Give the install command and wait for the user to say yes.
4. Before any install, read the item's `SKILL.md`, and any install script or hook it ships, in full. Report anything that runs code, calls a paid API or sends data out. A row here means "looked at on the checked date", not "safe forever".
5. Stars, licences and prices change. If the checked date is more than three months old, look the item up again before recommending it.

Prefer what is already in the setup. Mermaid stays the default for diagrams in READMEs and plans; `spec-flow` and `fix-flow` stay the default for planning and bug work.

## Agent skills

| Item | Use it for | Install (Claude Code) | Licence | Watch for |
| - | - | - | - | - |
| [MotionSites Web Builder](https://github.com/Motionsites-AI/claude-skill) | Cinematic landing pages and hero sections built from a real reference design, then screenshotted and fixed. | `/plugin marketplace add Motionsites-AI/claude-skill` then `/plugin install motionsites-web-builder@motionsites` | MIT for instructions, references and scripts. Example prompts and media are © MotionSites: use them to build sites, do not redistribute them. | Ships 16 free designs and 76 background videos, not the "700" from the adverts. The full library needs the paid MotionSites MCP. Media is hot-linked from their servers. |
| [Archify](https://github.com/tt-a1i/archify) | Interactive architecture, workflow, sequence, data-flow and lifecycle diagrams as one self-contained HTML file. Good for a pitch or a walkthrough. | `npx skills add tt-a1i/archify -g` | MIT | The HTML does not render inside a GitHub README, so keep Mermaid there. The install pulls about 200 files. |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | SEO audits and action plans for a site: technical, content, schema, local, sitemaps. | `/plugin marketplace add AgriciDaniel/claude-seo` then `/plugin install claude-seo@agricidaniel-claude-seo` | MIT | A large plugin: about 30 skills, hooks and install scripts. Read `hooks/` and `install.sh` first. Some skills spend money through a DataForSEO key. |

## Open-source apps

These are apps to run, not skills. "Free" means the code is free. Hosting, model calls and data APIs still cost money where noted.

| Instead of | Item | Use it for | Licence | Watch for |
| - | - | - | - | - |
| Higgsfield | [Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI) | One studio for AI images and video across many models. | MIT | It is a front end. Generation runs through the author's paid MuAPI service, so cost per image or clip still applies. Marketed as having no content filters. |
| Claude Design | [Open Design](https://github.com/nexu-io/open-design) | Local desktop app that turns a coding agent into a design tool: prototypes, landing pages, decks. | Apache-2.0 | Moves fast (many releases a year). Has its own paid model service; bring your own agent to avoid it. |
| Vercel, Heroku | [Coolify](https://github.com/coollabsio/coolify) | Deploy apps and databases on your own server with a web panel. | not rechecked | You run and patch the server. |
| Semrush, Ahrefs | [OpenSEO](https://github.com/every-app/open-seo) | Keyword research, rank tracking, backlinks, site audits. Has an MCP server and skills. | MIT | Pay-as-you-go: needs a DataForSEO API key. |
| Calendly | [Cal.diy](https://github.com/calcom/cal.diy) | Self-hosted booking pages. | MIT | The maintainers recommend it for personal, non-production use only. No hosted version. |
| ElevenLabs | [Chatterbox](https://github.com/resemble-ai/chatterbox) | Text to speech and voice cloning, run locally. | not rechecked | Only clone a voice with that person's consent. Needs a capable GPU for speed. |
| Notion | [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | Notes, docs and wikis. | not rechecked | |
| Wispr Flow | [OpenWhispr](https://github.com/OpenWhispr/openwhispr) | Dictate into any app, with an offline mode. | not rechecked | |
| Asana | [OpenProject](https://github.com/opf/openproject) | Tasks and projects, self-hosted. | not rechecked | Heavy for one person. |
| Intercom | [Chatwoot](https://github.com/chatwoot/chatwoot) | Customer chat and shared inbox. | not rechecked | |
| Loom | [Cap](https://github.com/CapSoftware/Cap) | Screen recording and sharing. | not rechecked | |

Rows marked "not rechecked" were named in a source video and are well-known projects, but their licence and state were not confirmed on the checked date. Confirm before relying on them.

## Adding an item (`add <repo URL>`)

1. Read the repo's README, licence and, for a skill, its `SKILL.md`, hooks and scripts.
2. Check: what it does in one line, the install command from its own README, the licence, what costs money, what runs code or sends data out, and whether something in the setup already does the job.
3. If it passes, add one row in the right table and update the checked date. If it only repeats what an existing skill does, do not add it; say which skill covers it.
4. Never paste the item's files into this repo. Link only.

Checked: 2026-12-07.
