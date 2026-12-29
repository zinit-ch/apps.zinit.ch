# apps.zinit.ch

Website für die Apps von zinit: <https://apps.zinit.ch>

Die Seite wird mit [Jekyll](https://jekyllrb.com) gebaut und über GitHub Pages veröffentlicht.
Der Workflow [`deploy.yml`](.github/workflows/deploy.yml) veröffentlicht nur bei einem
Release; Pull Requests werden nur gebaut. Ein Merge auf `main` ändert die Website noch nicht.

| Adresse | Inhalt |
|---|---|
| `/` | Übersicht aller Apps |
| `/webseiten/` | Übersicht der Webseiten (z. B. PrintLab, QRCR) |
| `/datenschutz/` | Datenschutz der Website, verlinkt die Erklärungen der Apps |
| `/spuric/` | SPURIC – Simple PURI Calculator |
| `/spuric/datenschutz/` | Datenschutzerklärung SPURIC (URL für Google Play) |
| `/merkpost/` | Merkpost – Teilen, mailen, später lesen |
| `/merkpost/datenschutz/` | Datenschutzerklärung Merkpost (URL für Google Play) |
| `/merkpost/privacy/` | Datenschutzerklärung Merkpost auf Englisch |

## Aufbau

```
_apps/<app>.md              Eine Datei pro App: Angaben im Kopf, freier Text darunter
datenschutz.md              Datenschutz der Website
<app>/datenschutz.md        Datenschutzerklärung der App
assets/apps/<app>/          Symbol, Favicon, Feature-Grafik
_webseiten/<name>.md        Eine Datei pro Webseite (Karte unter /webseiten/)
assets/webseiten/<name>/    Symbol der Webseite
_layouts/                   default (Rahmen), app (App-Seite), page (Textseite)
_includes/                  Kopf, Fuss, Store-Button
assets/css/site.css         Gestaltung (hell und dunkel)
CNAME                       Domain apps.zinit.ch
```

## Neue Version veröffentlichen

Unter *Releases → Draft a new release* einen neuen Tag auf `main` anlegen (z. B. `v1.0.0`) und das
Release veröffentlichen. Der Workflow baut diesen Stand, und der Tag steht als «Build: v1.0.0» in
der Fusszeile. Entwürfe und Vorabversionen werden nicht veröffentlicht. Lokal steht dort «dev».

## Neue App hinzufügen

1. `_apps/spuric.md` nach `_apps/<app>.md` kopieren. Der Dateiname wird die Adresse
   (`_apps/meineapp.md` → `apps.zinit.ch/meineapp/`), `slug` muss gleich lauten.
2. Angaben im Kopf anpassen: `name`, `tagline`, `short_description`, `package`, `colors`,
   `features`, `highlights`, Bildpfade. `order` bestimmt die Reihenfolge in der Übersicht.
3. Bilder nach `assets/apps/<app>/` legen: `icon.png` (512 px), `icon-192.png`,
   `favicon.png` (64 px), optional `feature-graphic.png` (1024 × 500).
4. Datenschutzerklärung als `<app>/datenschutz.md` anlegen (Kopf wie bei SPURIC, mit
   `app: <slug>` und `permalink: /<app>/datenschutz/`) und `privacy_url` in der App-Datei setzen.
5. Sobald die App in Google Play öffentlich ist: `play_store_live: true`. Dann führt der Button
   direkt zum Store-Eintrag.

Übersicht, Kopf- und Fusszeile übernehmen neue Apps automatisch.

## Neue Webseite hinzufügen

`_webseiten/printlab.md` nach `_webseiten/<name>.md` kopieren und die Angaben im Kopf anpassen:
`name`, `tagline`, `short_description`, `link`, `accent`, `order`. Das Symbol kommt nach
`assets/webseiten/<name>/`. Die Karte im Reiter «Webseiten» führt direkt zur Adresse in `link`,
eine eigene Unterseite gibt es nicht.

## Datenschutzerklärung SPURIC

Die Vorlage liegt im App-Repository unter `docs/privacy-policy.md`. Ändert sie sich dort,
den Text in `spuric/datenschutz.md` ersetzen (Kopfzeilen behalten).

## Datenschutzerklärung Merkpost

Massgebend sind `merkpost/datenschutz.md` und die englische Fassung `merkpost/privacy.md`, das
App-Repository verweist nur darauf. Die App verlinkt beide Adressen, sie dürfen sich also nicht
ändern. Bei Änderungen beide Fassungen und das Datum anpassen.

## Lokal ansehen

```bash
bundle install
bundle exec jekyll serve    # http://localhost:4000
```

## Einrichtung (einmalig)

1. Repository öffentlich stellen (GitHub Pages braucht das im Gratis-Plan).
2. *Settings → Pages → Build and deployment → Source:* **GitHub Actions**.
3. Beim DNS von zinit.ch einen Eintrag anlegen: `apps  CNAME  zinit-ch.github.io.`
4. *Settings → Pages → Custom domain:* `apps.zinit.ch`, nach der DNS-Prüfung
   **Enforce HTTPS** aktivieren.
5. *Settings → Environments → github-pages → Deployment branches and tags:* eine Regel vom Typ
   **Tag** mit `v*` hinzufügen, sonst lehnt GitHub das Veröffentlichen aus einem Release ab.
