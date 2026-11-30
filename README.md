# EOS – Energyscapes Operating System

The Energyscapes team's EOS workspace: Accountability Chart, weekly Scorecard, Rocks, To-Dos, Issues, Level 10 meetings, Headlines, V/TO, Processes (visual and written SOPs), 1-on-1 boards, Resources and Directory.

**Short URL:** https://eos.energyscapes.com (branded launch page with the leaf favicon; forwards to the app)
**Live app:** https://claude.ai/artifact/9uhsYEETwH1FviFLQdUF47 (private; shared from the page's Share menu)

## How it's built

- `index.html` – the whole app: one HTML file with inline CSS and plain JavaScript, no framework and no build step.
- `img/` – the white logo for the sidebar and the leaf mark.
- `docs/` – the launch page served by GitHub Pages at eos.energyscapes.com (a Cloudflare CNAME to therealaustinevans.github.io, DNS only). It carries the leaf favicons and forwards to the live app.

The page runs inside the claude.ai artifact runtime. Data lives in the artifact's shared database (`claude.use("db")`) and sign-in comes from `claude.use("user")`. Opened anywhere else, the page degrades to an offline copy with no data.

### Collections

| Collection | What it holds |
| --- | --- |
| `people` | Team directory |
| `seats` | Accountability Chart seats (title, holder, parent, roles, GWC) |
| `metrics`, `scores` | Scorecard measurables and weekly numbers (one `scores` doc per metric, keyed by the Monday of each week) |
| `rocks` | Quarterly rocks with milestones |
| `todos`, `todolists` | To-dos and the lists on the To-Dos board |
| `issues` | Issues list (short-term and long-term) with IDS notes |
| `headlines` | Customer and employee headlines |
| `meetings` | Level 10 meeting records, including per-segment timing and ratings |
| `checkins` | 1-on-1 conversation log |
| `processes` | SOPs: ordered steps with role, type and branch targets; the flowchart is drawn from them |
| `resources` | Tools, dashboards, guides and documents |
| `vto/main` | The Vision/Traction Organizer |

## Publishing a change

Edit `index.html`, then publish it to the same artifact URL from a Claude Code session (the Artifact tool, same file path or `url`). Republishing keeps the data; only the page changes.

## Brand

Olive accent `#5B6236`, paper background `#F6F6F0`, deep olive sidebar `#2A2E17`, Manrope for headings and Inter for text, with light and dark themes.
