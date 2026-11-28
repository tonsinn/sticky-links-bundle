# CHANGELOG

### v1.0.1 (28.11.2026)

#### Behoben
- Barrierefreiheit: Symbole ohne Text hatten keinen zugänglichen Namen (axe/Lighthouse `link-name`). Ist kein Text
  gesetzt, bekommt der Link bzw. Panel-Button einen abgeleiteten `aria-label` (Telefonnummer, E-Mail-Adresse,
  Host/URL, Artikeltitel); die Panel-Region nutzt ihn ebenfalls. Mit Text bleibt alles unverändert, optisch ändert
  sich nichts.

#### Geändert
- Hilfetext am Feld „Text“ weist darauf hin, dass es zugleich der zugängliche Name ist.

### v1.0.0 (13.11.2026)

#### Neu
- Inhaltselemente „Sticky-Links“ (Leiste) und „Sticky-Link-Symbol“ (Link oder Panel mit Artikel).
- Frontend-Modul „Sticky-Links“ für die seitenweite Ausgabe über das Seitenlayout.
- Symbole aus Font Awesome Free (Inline-SVG) und aus der RockSolid-Icon-Schrift der Themes Tao und Oneo.
- Position links/rechts und oben/mittig/unten, Symbolgröße, Farben, drei Varianten für kleine Bildschirme.

## Claude-Code-Session-Historie

## 2026-11-13 — Teil 1: Projekt angelegt

- Projektverzeichnis `/home/tonsinn/Sticky-Links/` aus der Session in `KI-Projekte` angelegt: Contao-Bundle von tonsinn,
  parallel zu `belegungsplan-bundle`.
- Gerüst: `CLAUDE.md`, `TODO.md`, `CHANGELOG.md`, `HINWEISE.md`, `.gitignore`, `.stignore`,
  `.claude/settings.local.json` (`autoMemoryDirectory` → `~/Obsidian/Claude-Memory/Sticky-Links`).
- In `KI-Projekte/projekte.md` als Nr. 14 eingetragen.
- Bewusst offen: Funktionsumfang, Paket-Identität, Git, Syncthing-Aufnahme.

## 2026-11-13 — Teil 2: Syncthing-Aufnahme (Desktop)

- Syncthing-Ordner `Sticky-Links` per REST am Desktop angelegt (`/home/tonsinn/Sticky-Links`, `sendreceive`,
  `ignorePerms`, `fsWatcherEnabled`, `rescanIntervalS=60`, geteilt mit Notebook `CE4P4LZ…`). `.stignore` lag vorher vor
  (`vendor`, `composer.lock`, `node_modules`, `*Zone.Identifier`, `.DS_Store`). Status: `idle`, 0 Fehler, 6 Dateien.
- Das Notebook war zum Zeitpunkt offline (`completion: 0`); Freigabe dort noch nicht angenommen — siehe TODO 5.

## 2026-11-13 — Teil 3: Anforderungen geklärt, Bundle implementiert

- Anforderungen geprüft und mit Rückfragen festgelegt: Typ je Symbol (Link/Panel), Element + Modul, Mobil-Modus
  einstellbar, Icons aus RockSolid-Font und Font Awesome Free. Korrekturen an der Vorgabe: Hintergrund-Default
  `#ffffff` (statt `#fffff`); „Akzentfarbe“ als CSS-Variable `--stickylinks-accent`, da das Bundle die Theme-Farbe
  nicht kennt; Hover allein reicht nicht (Touch/Tastatur) → Button mit `aria-expanded`.
- Vollständiges Bundle nach Vorbild `img-navi` angelegt (siehe `CLAUDE.md`), lokales Git-Repo, erster Commit.
- Geprüft: `php -l`, XLIFF wohlgeformt, `composer validate`, Icon-Provider gegen `fortawesome/font-awesome` 7.3.1
  (2.883 Icons) und einen Test-SVG-Font. **Nicht geprüft:** Lauf in Contao (Docker Desktop war aus).

## 2026-11-13 — Teil 4: Test in Contao 5.7.13 (DDEV `~/contao57`)

- Bundle als Path-Repository `./sticky-links-bundle` eingebunden (`repositories.stickylinks`), Migration legte 14
  Spalten an; als Nebeneffekt lief die bis dahin ausstehende Core-Migration `PrepareForOutputEncodingMigration`.
  Sicherungen: `composer.json.bak-stickylinks`, `composer.lock.bak-stickylinks` in `~/contao57`.
- Testdaten per SQL: Seite 900 „Sticky-Inhalte“, Artikel 900/901, Leiste 900 mit Symbolen 901–903, Modul 900 im
  Layout 1.
- Frontend (Playwright gegen Headless-Chromium): alle sechs Positionen, Farben/Defaults, Label bei Hover, Panel per
  Klick/Tastatur/Escape/Außenklick/Hover, drei Mobil-Modi, kein Panel-Inhalt im Suchindex, keine JS-Fehler.
- Backend: Formulare von Leiste, Symbol (Link/Panel) und Modul, Unterpaletten, Speichern, Vorschau in der Liste.
- RockSolid mit selbst erzeugter Test-Schrift: Auswahlmenü und Icon-Picker v2.1.3 (auswählen, speichern), Schrift
  lädt im Frontend. Picker, Test-Schrift und temporärer Admin danach wieder entfernt.
- Nachgebessert: Hilfetexte gekürzt (das Backend schneidet lange Texte ab).
- Hinweis: Der Headless-Browser meldet `(hover: hover)` nicht; die Hover-Logik wurde mit überschriebenem
  `matchMedia` geprüft.

## 2026-11-13 — Teil 5: GitHub-Repo (privat) und Test in Contao 6.0.6

- Privates Repo `tonsinn/sticky-links-bundle` angelegt, `main` gepusht, CI grün. Neues Logo von Mathias committet.
- Neue lokale DDEV-Instanz **`~/contao60`** (Contao 6.0.6, PHP 8.4, MariaDB 11.8, `https://contao60.ddev.site`),
  Konfiguration von `contao57` übernommen. Bundle als Path-Repository installiert, Testdaten wie in `contao57`.
  Die Instanz hat **keinen Backend-Benutzer** (Test-Admin wieder gelöscht).
- Gleiche Tests wie in 5.7 bestanden: Frontend (Positionen, Hover, Panel, Mobil), Backend (Formulare, Speichern),
  Suchindex, RockSolid mit Test-Schrift inkl. Icon-Picker v2.1.3 (MooTools ist im Contao-6-Backend vorhanden).
- Zusätzlich geprüft: Text mit `<b>`, `&` und Anführungszeichen wird roh gespeichert und maskiert ausgegeben.

## 2026-11-13 — Teil 6: Veröffentlichung v1.0.0

- Mathias hat das Bundle in W246 über ein hochgeladenes ZIP (Version 0.9.0, Paket-Upload des Contao Managers)
  ausführlich getestet und freigegeben.
- Repo öffentlich geschaltet, Tag `v1.0.0` gesetzt und gepusht.
- Mathias hat das Paket bei Packagist eingetragen; `v1.0.0` (Commit `d6ee501`) ist dort gelistet, der GitHub-Hook
  `packagist.org/api/github` ist aktiv.

## 2026-11-13 — Teil 7: Metadaten-PR

- W246 läuft mit 1.0.0 von Packagist (Mathias).
- Logo: weiße Hintergrundfläche entfernt (jetzt transparent, 360×360), im Bundle committet und gepusht.
- PR https://github.com/contao/package-metadata/pull/865 geöffnet: `de.yml`, `en.yml`, `logo.svg`, „Tao“ und „Oneo“
  in `linter/allowlists/default.txt`. Linter vorab lokal im Docker-Container (`php:8.3-cli` + aspell) geprüft.
  Die Rechtschreibprüfung lehnt Komposita wie „Symbolleiste“ oder „Kontaktformular“ ab — Beschreibung umformuliert.

## 2026-11-28 — Teil 9: Zugänglicher Name für Symbole ohne Text (v1.0.1 vorbereitet)

- Auslöser: Seitenqualitäts-Messung (Projekt Hosting) fand auf W246 `<a class="stickylinks__trigger" href="tel:…">`
  ohne Namen (`link-name`). Ursache: Name kam allein aus `text`.
- `StickyLinksItemController::deriveName()` setzt `accessible_name` (nur wenn `text` leer): `tel:` → „Anrufen: …“,
  `mailto:` → „E-Mail an …“, sonst Host bzw. URL; Panel → Artikeltitel, sonst „Weitere Informationen anzeigen“.
  Texte in `contao/languages/{de,en}/default.xlf` (`MSC.stickyLinksCall|Mail|Panel`). Template setzt `aria-label`
  an `<a>`/`<button>` und als Fallback an der Panel-Region.
- Geprüft in `~/contao60` (Contao 6.0.6): tel:, mailto:, https:// und Panel ohne Text tragen den `aria-label`,
  Elemente mit Text (z. B. „Zu den Inhalten“) keinen. CSS unverändert. Testdaten danach zurückgesetzt.
- Leiste (`sticky_links.html.twig`): Liste mit `role="list"` und `aria-label` (Überschrift oder „Schnellzugriff“),
  Symbole `role="listitem"`; keine Änderung nötig. Frontend-Modul hat kein eigenes Markup außer dem Core-Wrapper.
- Auf Wunsch von Mathias als v1.0.1 getaggt und gepusht.

## Aktueller Stand (2026-11-13, Teil 8)

Abschluss der ersten Entwicklungs-Session: Das Bundle ist von der Anforderung bis zur Veröffentlichung fertig.
Anforderungen geprüft und festgelegt (Teil 3), implementiert nach Vorbild `img-navi`, getestet in Contao 5.7.13
(`~/contao57`, Teil 4) und 6.0.6 (neue Instanz `~/contao60`, Teil 5) per Playwright gegen Headless-Chromium, von
Mathias in W246 über ein hochgeladenes ZIP (0.9.0) geprüft und freigegeben, als `v1.0.0` auf GitHub und Packagist
veröffentlicht (Teil 6), Metadaten-PR `contao/package-metadata#865` geöffnet (Teil 7). Seit Teil 7: zwei
unversionierte Restdateien in `public/` gelöscht (`sticky-links - Kopie.svg`, `Sticky-Links.svg:Zone.Identifier`);
PR-Status geprüft — offen, Lint grün, wartet auf Review eines Contao-Maintainers. W246 läuft mit 1.0.0 von
Packagist.

Nicht verifiziert bleiben: echte RockSolid-Schrift (nur selbst erzeugte Test-Schrift), PHP 8.5 auf dem
KeyHelp-Server, Hover mit echtem Mauszeiger (im Headless-Browser nur mit überschriebenem `matchMedia`).

### Geänderte/erstellte Dateien — Session 2026-11-13 (Teil 8)
- `composer.json`, `LICENSE`, `.gitattributes`, `.github/workflows/ci.yml` — Paketgerüst nach `img-navi`
- `src/` — Bundle-Klasse, Manager-Plugin, Extension + `Configuration` (`rocksolid_font`), Controller für Leiste,
  Symbol und Modul, `StickyLinksListener` (Backend-Callbacks), `Icon/FontAwesomeIconProvider`,
  `Icon/RockSolidIconProvider`
- `config/services.yaml`, `contao/dca/tl_content.php`, `contao/dca/tl_module.php`
- `contao/languages/{de,en}/*.xlf` — aus einer Tabelle erzeugt, Hilfetexte nachträglich gekürzt
- `contao/templates/` — `content_element/sticky_links`, `sticky_links_item`, `frontend_module/sticky_links`
- `public/css/sticky-links.css`, `public/js/sticky-links.js`, `public/sticky-links.svg` (Logo von Mathias,
  weiße Hintergrundfläche entfernt)
- `bin/sync-sticky-links.sh` (mit `STICKY_PROJECT` für andere Instanzen), `bin/remote-install.sh`,
  `bin/remote-uninstall.sh`, `testinstall.env.example`
- `README.md`, `README.en.md`, `CLAUDE.md`, `TODO.md`, `HINWEISE.md`, `CHANGELOG.md`
- außerhalb des Repos: `~/contao57` (Path-Repository + Testdaten), `~/contao60` (neu), `~/package-metadata`
  Branch `add-tonsinn-sticky-links-bundle`; `sticky-links-bundle-0.9.0.zip` im Projektordner (nicht versioniert)

### Entscheidung — Teil 8
- Typ je Symbol (Link oder Panel mit Artikel) statt „Mouseover + Artikel“ für alle: Hover allein funktioniert
  weder auf Touch noch per Tastatur.
- Leiste als Inhaltselement mit verschachtelten Symbolen plus schlankes Modul für die seitenweite Ausgabe: eine
  Konfiguration, zwei Einbauorte.
- Font Awesome als Composer-Abhängigkeit und Ausgabe als Inline-SVG (Wunsch von Mathias: zweite Icon-Quelle);
  RockSolid-Schrift nur aus `files/` lesen, weil sie kommerziell ist.
- Eigenes Feld `stickyLinksArticle` statt Core-Feld `articleAlias`: dessen Options-Callback schließt bei
  verschachtelten Elementen den falschen Artikel aus. Nachteil: Redakteure sehen alle Artikel.
- Contao 6 lokal in neuer DDEV-Instanz getestet statt auf dem Remote-Server: keine `testinstall.env` vorhanden.
- Vorab-Test in W246 über ZIP-Upload mit Version 0.9.0, damit sie nicht mit der späteren 1.0.0 kollidiert.
- Metadaten mit dem Logo von Mathias, Hintergrund transparent gemacht (dunkles Manager-Design).

## Aktueller Stand (2026-11-28, Teil 10)

Barrierefreiheits-Fix und Release: Eine Seitenqualitäts-Messung (Projekt Hosting) fand auf W246 einen Link ohne
zugänglichen Namen (`link-name`, `tel:`-Symbol ohne Text). Das Bundle leitet jetzt bei leerem Text einen `aria-label`
ab (Details Teil 9). Als **v1.0.1** getaggt und gepusht, auf Packagist gelistet; Mathias hat W246 im Contao Manager
auf 1.0.1 aktualisiert. Verifiziert: lokal in `~/contao60` (tel:, mailto:, https, Panel; Element mit Text ohne
`aria-label`), CI-Schritte lokal (php -l, XLIFF, composer validate) und live auf W246 per axe-core 4.10.2
(`link-name`/`button-name`: 0 Verstöße, Startseite). Nicht geprüft: weitere Seiten, voller Lighthouse-Lauf.

### Geänderte/erstellte Dateien — Session 2026-11-28 (Teil 10)
- `src/Controller/ContentElement/StickyLinksItemController.php` — `deriveName()`, Variable `accessible_name`
- `contao/templates/content_element/sticky_links_item.html.twig` — `aria-label` an Link/Button, Panel-Region-Fallback
- `contao/languages/{de,en}/default.xlf`, `tl_content.xlf` — neue Texte, kürzerer Hilfetext am Feld `text`
- `CHANGELOG.md`, `CLAUDE.md`, `TODO.md`, `HINWEISE.md` — Doku; Tag `v1.0.1`

### Entscheidung — Teil 10
- `aria-label` nur bei leerem Text, damit nichts doppelt vorgelesen wird; kein Textzwang im Backend.

## Archiv (erledigte TODO-Punkte)

- Anforderungen geklärt, Paket-Identität bestätigt, Bundle-Gerüst angelegt (2026-11-13).
- Erster Test in Contao 5.7 (DDEV) bestanden (2026-11-13).
- v1.0.0 auf GitHub und Packagist veröffentlicht (2026-11-13).
- Privates GitHub-Repo angelegt und gepusht; Test in Contao 6.0.6 (DDEV `~/contao60`) bestanden (2026-11-13).
- ~~Sichttest durch Mathias~~ erledigt (Teil 8, Test in W246)
- ~~Packagist-Eintrag, W246 auf 1.0.0 von Packagist umstellen~~ erledigt (Teil 8)
- ~~Metadaten-PR in `contao/package-metadata` öffnen~~ erledigt (Teil 8, PR #865 — Merge steht aus)
- ~~Überflüssige Dateien in `public/` löschen~~ erledigt (Teil 8)
- ~~W246 auf v1.0.1 heben~~ erledigt (2026-11-28, von Mathias im Contao Manager; `link-name` per axe-core 4.10.2 auf der Startseite bestätigt: 0 Verstöße, 33 bestanden)
- v1.0.1 (a11y-Fix) auf GitHub und Packagist veröffentlicht (2026-11-28).
