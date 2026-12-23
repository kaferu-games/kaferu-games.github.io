# Kaferu Games Studio

Website of **Kaferu Games Studio**, an independent game developer.
Live at **https://kaferu-games.github.io**.

## Games

- **ClickTac: Idle Watch Clicker**: an idle clicker game about watches, clocks and time, for Android.
- **Kaferu Lift: Workout Log**: a free, offline strength-training log for Android.

## Pages

| Page | Link |
|---|---|
| Home | https://kaferu-games.github.io |
| ClickTac privacy policy | https://kaferu-games.github.io/clicktac/privacy.html |
| ClickTac terms of use | https://kaferu-games.github.io/clicktac/terms.html |
| ClickTac pack chances | https://kaferu-games.github.io/clicktac/odds.html |
| ClickTac open-source notices | https://kaferu-games.github.io/clicktac/licenses.html |
| Kaferu Lift privacy policy | https://kaferu-games.github.io/kaferu-lift/privacy.html |
| Kaferu Lift terms of use | https://kaferu-games.github.io/kaferu-lift/terms.html |
| app-ads.txt | https://kaferu-games.github.io/app-ads.txt |

## Folders

- **Root**: only files shared by the whole studio: the home page, the studio logo files, this README, and
  `app-ads.txt` (AdMob requires it at the root; one file covers every app).
- **One folder per app** (`clicktac/`, `kaferu-lift/`): that app's privacy policy, terms and other pages.
  A new app gets its own folder and a section on the home page.
- **Exception:** `privacy.html`, `terms.html`, `odds.html` and `licenses.html` in the root only forward to
  `clicktac/`. ClickTac 1.0.0 opens these old addresses, so do not delete them.

The ClickTac pages are generated in the ClickTac project (`tools/make_website.py`).

## Contact

Support and questions: **kaferu.games@gmail.com**

---

This repository is published with GitHub Pages from the `main` branch (root folder).
