# Dashboard on GitHub Pages

Files to put in the ROOT of your data repository (next to the `data/` folder the ESP32 creates):

    .github/workflows/pages.yml   rebuilds + publishes the site after every commit that touches data/
    scripts/build_site.py         copies the CSVs and writes manifest.json
    site_src/index.html           the dashboard (charts, UTC/Iran switch, device + range picker)

## One-time setup
1. Create the repo as PUBLIC (see the privacy note below), or use a paid plan.
2. Upload these three folders to the repo (web UI: Add file -> Upload files, keep the folder structure;
   or `git add . && git commit && git push`). Make sure the branch is `main`.
3. Repo -> Settings -> Pages -> Build and deployment -> Source: **GitHub Actions**.
4. Repo -> Actions -> "Build and deploy dashboard" -> Run workflow (once, to publish the first version).
5. Your team opens:  https://YOUR_USERNAME.github.io/YOUR_REPO/
   (the exact link is also shown in Settings -> Pages and in the workflow run summary).

From now on every ESP32 commit under data/ triggers a rebuild; the site is live ~1-2 minutes later.

## Own domain (optional)
Settings -> Pages -> Custom domain, then add a CNAME DNS record at your registrar pointing to
YOUR_USERNAME.github.io. Tick "Enforce HTTPS". Not needed for the free github.io address.

## Privacy
Free GitHub plans publish Pages only from public repos. On non-Enterprise plans a Pages site is
reachable by anyone with the link, even when the repo is private (private Pages access control is an
Enterprise Cloud feature) - verify in GitHub's docs for your plan. The CSVs show presence, door
and power-use patterns, so either accept that, or keep the data repo private and publish only
a reduced set of columns (e.g. temperature/humidity) to a separate public repo.
