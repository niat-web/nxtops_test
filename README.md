# NXTOPS Knowledge Transfer guide (with voice)

A role-wise guide to NXTOPS (NxtWave's training and placement app). Pick a role and learn every feature it uses: where it is, the steps, screenshots, a short video of each feature and one full walkthrough video per role.

**Every video has a male voiceover.** The narration was made with Sarvam text-to-speech (model Bulbul, voice Amit). It reads each feature's title, then every step as its caption appears on screen, then what you get. In the full walkthroughs, each title card is spoken as well. Turn your sound on.

## Open it

- **Online:** turn on GitHub Pages for this repository (Settings › Pages › Deploy from a branch › `main` / root). The guide is then served at `https://<owner>.github.io/<repo>/`.
- **Locally:** download the repository and open `index.html` in Chrome, Edge or Safari. It works straight from disk.

## What is inside

| Path | What |
|---|---|
| `index.html` | The whole guide in one file: styles, script and all guide content. |
| `assets/img/<role>/` | Screenshots (WebP). |
| `assets/video/<role>/` | One narrated clip per feature (MP4: H.264 video, AAC audio) and a `posters/` folder of preview images. |
| `assets/video/full/` | One narrated full walkthrough per role. |

## The guide

- **15 roles:** Student, Instructor, ASE, Mentor, Pool Manager, CRM, ISE, PSM, Company contact, COS, Coordinator, Student Coordinator, Admin, PM Class Tracker and Developer. Shared tools, Intensive Offline, flows, glossary and troubleshooting have their own sections.
- **Live captures:** 188 features. 107 were captured live with a narrated video; the rest were documented from the code.
- **Step links:** clicking a step jumps the video to the moment that step is spoken.
- **Dummy data:** screenshots and videos were recorded in the real app on a test database. Every name, company, email and phone in them is invented.
- **Steps not taken:** where a feature's last button would send email, call AI or change HubSpot, the Learning Portal or BigQuery, the guide shows everything up to that button. That button was never pressed, and the feature is marked "Documented from code".
