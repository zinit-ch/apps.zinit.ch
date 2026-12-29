# apps.zinit.ch – Hinweise für Claude

- Jekyll-Website für alle Apps von zinit; Deployment über `.github/workflows/deploy.yml` auf GitHub Pages.
- Neue App = neue Datei in `_apps/` plus Bilder in `assets/apps/<app>/`, siehe README. Neue Webseite = neue Datei in `_webseiten/`. Layouts nicht pro App kopieren.
- Keine Quellenangaben (Websites, Bücher) in den App-Texten. Normen: NIN (Schweiz), keine DIN/VDE.
- Vor dem Push `bundle exec jekyll build` ausführen.
