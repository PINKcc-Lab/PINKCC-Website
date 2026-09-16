# PINKcc Website

Public website of the **PINKcc Lab** — *Precision Imaging as a New Key in Cancer Care* — a research
lab at the crossroads of medical imaging, artificial intelligence and precision oncology.

The site presents the lab, its research axes, upcoming events (including the PINKcc Data
Challenges), the team, and contact information.

🔗 <https://pinkcc.com>

## Stack

A deliberately simple, dependency-free static site:

- Plain HTML, CSS and vanilla JavaScript — no framework, no build step, no package manager.
- Served by Apache `httpd:2.4` inside Docker.
- Everything under `web/src/` is copied as-is into the image's document root.

## Project structure

```
docker-compose.yml        # web service, published on :8080
web/
  Dockerfile              # httpd:2.4 + COPY ./src/ -> htdocs
  src/
    index.html            # the entire site: all sections + one modal per team member
    robots.txt
    sitemap.xml
    assets/
      css/
        style.css         # base layout, header, hero, buttons, footer, modals
        work.css          # research tabs and panels
        team.css          # team grid and person cards
        events.css        # events list
      js/
        script.js         # modal open/close (click, backdrop, Escape)
        work.js           # research tabs, opens on a random tab at load
      img/
        logo/             # partner and funder logos
        team/<person>/    # head.* portrait, plus optional extra figures
        work/             # research axis illustrations
        events/           # event banners
```

`index.html` is a single page. Sections are marked with `<!-- MARK: ... -->` comments so they can be
jumped to quickly in an editor:

| Section | Anchor | Content |
| --- | --- | --- |
| Hero | `#home` | Title and tagline |
| The Lab | `#the-lab` | Description, photo, key numbers, partners |
| Research | `#works` | Tabs: Medical Imaging, Radiomics, Virtual Biopsies, Pathomics, Data Integration |
| Events | `#events` | Upcoming events, PINKcc Challenge, lab days |
| Team | `#team` | Scientists, Clinicians, Engineers, Students, alumni |
| Contact | `#contact` | `pinkcc.contact@gmail.com` |

Publications, News and Careers are not hosted here — the navbar links out to PubMed and Notion.

## Running locally

With Docker:

```bash
docker compose up --build
# http://localhost:8080
```

Without Docker, any static file server over `web/src/` works:

```bash
python3 -m http.server 8000 --directory web/src
# http://localhost:8000
```

Opening `web/src/index.html` directly in a browser also works, since no assets are loaded via
`fetch`/XHR.

## Editing content

### Add or update a team member

1. Drop the portrait in `web/src/assets/img/team/<firstname>/head.<ext>` (square images look best).
2. Add a card in the `#team` section, under the right heading (*Scientists*, *Clinicians*,
   *Engineers*, *Students*, or *They worked in our lab*):

   ```html
   <article class="person">
       <img src="assets/img/team/jane/head.jpg" alt="Portrait of Jane Doe" />
       <h3>Jane Doe</h3>
       <p class="role">Post doc</p>
       <button class="btn primary open-modal" data-target="#person-jane">
           View more →
       </button>
   </article>
   ```

3. Add the matching modal near the bottom of the file. The `id` must match the card's `data-target`,
   otherwise the button silently does nothing:

   ```html
   <!-- MARK: Jane -->
   <div class="modal" id="person-jane" aria-hidden="true" role="dialog" aria-modal="true">
       <div class="modal-dialog">
           <button class="modal-close" aria-label="Close">✕</button>
           <div class="modal-content" style="grid-column: 1/-1">
               <div class="centered">
                   <img src="assets/img/team/jane/head.jpg" alt="Portrait of Jane Doe" class="personhead" />
               </div>
               <div class="name-row">
                   <h3>Jane Doe</h3>
                   <p class="edited-date">Last updated: January 1, 2026</p>
               </div>
               <p class="muted">Post doc</p>
               <p>Bio…</p>
           </div>
       </div>
   </div>
   ```

4. Bump the "Updated on …" line at the top of the `#team` section.

### Add a research axis

Add a `<button class="works-tab" data-target="works-xxx">` in `.works-nav` and the matching
`<div id="works-xxx" class="works-panel">` in `.works-panels`. `work.js` wires them up by
`data-target`; only one panel should carry the `active` class in the markup.

### Add an event

Add an `<li>` to the `.pub-list` in the `#events` section, with its banner in
`assets/img/events/`, and update the "Updated on …" line.

## Deployment

The container publishes port **8080** and restarts automatically. It is intended to sit behind a
reverse proxy terminating TLS for `pinkcc.com`. `docker-compose.yml` also contains a commented-out
`api` service on port 8081 reserved for a future backend, alongside the shared `pinkcc-network`
bridge.

When the site structure changes, remember to update `web/src/sitemap.xml` (`lastmod`).

## License

MIT — see [LICENSE](LICENSE).
