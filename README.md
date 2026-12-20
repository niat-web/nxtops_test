# NXTOPS Guide (with voice)

A role-wise guide to NXTOPS (NxtWave's training and placement app). Pick a workspace and a role to learn every feature that role uses: where it is, the steps, screenshots, a short video of each feature and one full walkthrough video per role.

## Two workspaces, kept separate

NXTOPS has two workspaces, and so does this guide. Use the **Workspace** dropdown at the top left of the page to switch between them. **NIAT & Academy** is the default.

| Workspace | Roles | Page addresses |
|---|---|---|
| **NIAT & Academy** | Student, Instructor, ASE, Mentor, Pool Manager, CRM, ISE, PSM, Company contact, COS, Coordinator, Student Coordinator, Admin | `#start-here`, `#role-crm`, ... App paths start `/niat-academy/...` |
| **Intensive Offline** | CRM, ISE, PSM, Pool Manager, Admin, PM Class Tracker | `#io-start-here`, `#role-io-crm`, ... App paths start `/intensive-offline/...` |

Each workspace has its own home page, sidebar, role guides, flows, glossary, troubleshooting, FAQ and search. Nothing from one workspace appears in the other. The Intensive Offline screenshots and videos were recorded inside the Intensive Offline workspace of the app, so they show its own menus, addresses and data. Each Intensive Offline role page also lists what is different from NIAT & Academy.

## Voice

**Every video has a male English voiceover** made with Sarvam text-to-speech (model Bulbul v4, voice **Kalpit**, English, speed **1.10x**). It talks like a colleague showing you the screen: "Let's see how to…", then "First…", "Next…", "Finally…", and "And that's it" with the result. NXTOPS is spoken as "Next Ops".

Each full walkthrough opens with "In this Next Ops guide, I'll explain all the features and functions of the … role", moves between features with natural lines such as "Next, let's look at…", and ends with a short wrap-up. Every feature in a walkthrough starts with an animated title card (sliding title, accent bar and a progress bar). Turn your sound on.

## Open it

- **Online:** turn on GitHub Pages for this repository (Settings › Pages › Deploy from a branch › `main` / root). The guide is then served at `https://<owner>.github.io/<repo>/`.
- **Locally:** download the repository and open `index.html` in Chrome, Edge or Safari. It works straight from disk.

## What is inside

| Path | What |
|---|---|
| `index.html` | The whole guide in one file: styles, script and all guide content for both workspaces. |
| `assets/brand/` | The two workspace logos used by the Workspace dropdown. |
| `assets/img/<role>/` | Screenshots (WebP). Intensive Offline roles are in `io-<role>/`. |
| `assets/video/<role>/` | One narrated clip per feature (MP4: H.264 video, AAC audio) and a `posters/` folder of preview images. |
| `assets/video/full/` | One narrated full walkthrough per role (`io-<role>-full.mp4` for Intensive Offline). |

## Notes

- **Step links:** clicking a step jumps the video to the moment that step is spoken.
- **Dummy data:** screenshots and videos were recorded in the real app on a test database. Every name, company, email and phone in them is invented.
- **Steps not taken:** where a feature's last button would send email, call AI or change HubSpot, the Learning Portal or BigQuery, the guide shows everything up to that button. That button was never pressed, and the feature is marked "Documented from code".
