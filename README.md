# Mosquito Alert Labs

The landing page of <https://labs.mosquitoalert.com>, which links to the maps, models, data and tools that the
[Mosquito Alert](https://www.mosquitoalert.com) team and its partners publish.

It is a static page: plain HTML and CSS, with no build step and nothing to install.

## What it links to

Each project has a card on the page.

| Card | Where it leads | Kept in |
|---|---|---|
| E4Warning Vector Risk Portals | <https://e4warning.github.io/vector-risk/> | [E4Warning/vector-risk](https://github.com/E4Warning/vector-risk) |
| Species Report Coverage Map | <https://labs.mosquitoalert.com/sites/species_report_coverage.html> | this repository |
| Spain Mosquito Nowcast | <https://labs.mosquitoalert.com/spain-nowcast/> | [spain-nowcast](https://github.com/Mosquito-Alert/spain-nowcast) |
| Data Portal | <https://labs.mosquitoalert.com/metadata_public_portal/> | [metadata_public_portal](https://github.com/Mosquito-Alert/metadata_public_portal) |
| Users Presence Map | <https://labs.mosquitoalert.com/sites/users_presence.html> | this repository |
| Mosquito R | <https://labs.mosquitoalert.com/mosquitoR/> | [mosquitoR](https://github.com/Mosquito-Alert/mosquitoR) |
| Barcelona Mosquito Nowcast | <https://labs.mosquitoalert.com/barcelona-nowcast/> | [barcelona-nowcast](https://github.com/Mosquito-Alert/barcelona-nowcast) |
| Global Model Estimates | <https://labs.mosquitoalert.com/global_model_estimates/> | [global_model_estimates](https://github.com/Mosquito-Alert/global_model_estimates) |
| Report Coverage Map | <https://labs.mosquitoalert.com/sites/report_coverage.html> | this repository |
| Participation Statistics | <https://labs.mosquitoalert.com/participation/> | [participation](https://github.com/Mosquito-Alert/participation) |

## Layout

```
index.html          the landing page, with one "brick" (card) per project
sites/              the three maps kept in this repository
static/css/         style.css (the landing page) and spinner.css (the maps' loading spinner)
static/img/         the cards' images and social_preview.png (shown when the page is shared)
static/             the logos and the favicon
CNAME               the custom domain, labs.mosquitoalert.com
```

## Adding a card

1. Save a screenshot of the project in `static/img/`. About 1000 pixels wide is enough. Any proportions work, because
   the grid fits cards of different heights. Dark or plain images are best, as the title is written over them in white.
2. Copy a card in `index.html` and change its image, link and title:

   ```html
   <div class="brick">
       <img src="static/img/my_project.png" alt="What the image shows">
       <a href="https://labs.mosquitoalert.com/my_project/">
           <div class="info">
               <h3>My Project</h3>
           </div>
       </a>
   </div>
   ```

3. Add the project to the table above.

The cards fill the page column by column, so on a wide screen the second card appears below the first, not beside it.
Check the page at phone, tablet and desktop widths: it has one column below 768 pixels, two from 768 and three from
1024.

## Running it locally

```
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Publishing

GitHub Pages publishes the root of the `main` branch, so **anything pushed to `main` goes live**, usually within a few
minutes. Try larger changes on a branch first.

This is the organization's main Pages site, so its custom domain also serves the organization's project sites. A
repository `Mosquito-Alert/my_project` with GitHub Pages turned on, and no custom domain of its own, appears at
`https://labs.mosquitoalert.com/my_project/`, and its `mosquito-alert.github.io` address redirects there. Changing or
deleting `CNAME` therefore affects all of those sites, not only this page. Also avoid adding a folder here with the
same name as one of those repositories.

## The maps in `sites/`

The three maps are single HTML files made with [kepler.gl](https://kepler.gl) 2.5.5, with their settings written in the
file. Each reads its data from Mosquito Alert's server when it is opened:

| Map | Data file | Contents |
|---|---|---|
| `report_coverage.html` | [`geo_all_complete_reports.csv`](https://webserver.mosquitoalert.com/static/geo_all_complete_reports.csv) | the date, position and type of each report |
| `species_report_coverage.html` | [`geo_all_species_reports.csv`](https://webserver.mosquitoalert.com/static/geo_all_species_reports.csv) | the date, position and species of each report |
| `users_presence.html` | [`geo_user_fixes.csv`](https://webserver.mosquitoalert.com/static/geo_user_fixes.csv) | the number of app location fixes, by time and masked position |

The two files of reports are written by `util_scripts/update_geo_reports_static.py` in
[mosquito_alert](https://github.com/Mosquito-Alert/mosquito_alert), the server's code, and the file of location fixes
by `update_geo_userfixes_static.py`, beside it. The dates of the reports come from the participants' phones, so a few
can be wrong: `report_coverage.html` leaves out any in the future. `users_presence.html` opens on the last 12 months.

The files are between about 5 and 25 MB, so the maps take a moment to load. The background maps come from Mapbox and
need the access token set as `MAPBOX_TOKEN` in each file. If the backgrounds stop appearing, check that token first.

## Licence

The code is under the GNU General Public License v3 ([LICENSE](LICENSE)). The projects linked from the page have their
own licences.

## Use of AI tools

Anthropic's Claude was used, under the maintainers' direction, as an assistant for writing this README and for
updating the landing page and the maps in `sites/`.
