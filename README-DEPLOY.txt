DEPLOYING THE NEW HOMEPAGE TO https://anduill.github.io/
================================================================

What's in this folder
  index.html            The new homepage. All CSS is inline, so it needs no style.css.
  assets/               Videos, poster images, social preview image, favicon.
  preview-desktop.png   Screenshots for review only. Do NOT upload these.
  preview-mobile.png
  README-DEPLOY.txt     This file.

Current repo state (checked Dec 15, 2026)
  github.com/anduill/anduill.github.io (branch: main) contains:
    index.html, style.css, README.md
  There is NO _config.yml, no Gemfile, and no theme, so the site is plain
  static HTML, not a Jekyll site. Nothing will conflict with the new page.
  The old style.css is only used by the old index.html. You can leave it
  (harmless) or delete it.

Steps (from your Mac, in Terminal)
----------------------------------
1. Get the repo (skip the clone if you already have it locally):

     git clone https://github.com/anduill/anduill.github.io.git
     cd anduill.github.io

   If you already have it, update it first:  git pull

2. Unzip anduill-site.zip somewhere, e.g. ~/Downloads, then copy the new
   files into the repo root (this overwrites the old index.html):

     cp ~/Downloads/anduill-site/index.html .
     cp -R ~/Downloads/anduill-site/assets .

   Optional: remove the old stylesheet that is no longer used:
     git rm style.css

3. Check locally before publishing (optional):

     python3 -m http.server 8000
     open http://localhost:8000
     (Ctrl+C to stop)

4. Commit and push:

     git add index.html assets
     git commit -m "New academic homepage"
     git push origin main

5. Wait about 1 minute, then hard-refresh https://anduill.github.io/
   (Cmd+Shift+R). If nothing changes, check the repo's Settings > Pages:
   Source should be "Deploy from a branch", branch "main", folder "/ (root)".

GitHub limits: files must be under 100 MB (these are all under 10 MB),
and a Pages site should stay under 1 GB (this one is about 21 MB).

Placeholders to fill in later (search index.html for "TODO")
-----------------------------------------------------------
  * Google Scholar link: commented-out button in the hero and a commented
    contact item. Replace YOUR_ID and uncomment.
  * LinkedIn / X: optional, commented spots in the hero and contact list.
  * Profile photo: optional. Put it at assets/photo.jpg and add an <img>
    where the TODO comment is in the About section.
  * Survey PDF: add a PDF button in Publications once the preprint is
    posted publicly (e.g. on arXiv). There is no public PDF right now.
  * Advisor name, CV link, bio details: optional TODO in About.
  * News: the December 2026 item assumes the survey preprint counts as
    released this month. Edit or delete it if that's not right.
