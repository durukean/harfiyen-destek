# Harfiyen support site

Static pages for the App Store listing (same pattern as Çengelköy's `cengelkoy-destek`):

- `index.html` — support page (what the game is, how to play, FAQ, contact through the repo's Issues)
- `gizlilik.html` — privacy policy (Turkish, with an English summary)
- `style.css` — the game's night-blue / gold studio colours

Planned hosting: GitHub Pages repo **durukean/harfiyen-destek** →
- Support / marketing URL: https://durukean.github.io/harfiyen-destek/
- Privacy policy URL: https://durukean.github.io/harfiyen-destek/gizlilik.html

Nothing has been published yet. Commands to publish, for the owner to approve and run (needs `gh` signed in as durukean):

```sh
cd /Users/durukan/Desktop/Projects/harfiyen/site
git init -b main
git add index.html gizlilik.html style.css README.md
git commit -m "Harfiyen support and privacy pages"
gh repo create durukean/harfiyen-destek --public --source . --push \
  --description "Harfiyen: Kelime Yarışması — destek ve gizlilik"
# turn on GitHub Pages from the main branch root
gh api -X POST repos/durukean/harfiyen-destek/pages -f "source[branch]=main" -f "source[path]=/"
# Issues are on by default for a new repo (the contact link is /issues/new); check after a minute:
curl -sI https://durukean.github.io/harfiyen-destek/gizlilik.html | head -1
```

Keep the repo public: the privacy URL and the Issues contact link must open without a GitHub sign-in (opening a new issue needs a GitHub account, as with Çengelköy).
