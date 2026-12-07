# Website Ana-Nzinga Weiß – Anleitung

Die Website wird mit [Hugo](https://gohugo.io) gebaut und kostenlos über GitHub Pages veröffentlicht. Es gibt keine Datenbank und keine Plugins und es fallen keine Updates an.

## Einmalig online stellen (ca. 10 Minuten)

1. **GitHub-Konto anlegen** unter github.com, falls du noch keins hast. Der Benutzername steckt später in der Adresse, z. B. `aweiss` → `aweiss.github.io`.
2. **Neues Repository anlegen:** oben rechts auf „+“ und dann „New repository“. Als Name nimmst du genau `BENUTZERNAME.github.io`. Stelle es auf „Public“ und klicke „Create repository“.
3. **Dateien hochladen:** Klicke auf „uploading an existing file“. Ziehe den *Inhalt* dieses Ordners hinein, also nicht den Ordner selbst. Danach auf „Commit changes“.
   - Wichtig: Der versteckte Ordner `.github` muss mit hoch. Am Mac blendest du ihn im Finder mit `Cmd + Shift + .` ein. Fehlt er, legst du in GitHub über „Add file → Create new file“ die Datei `.github/workflows/deploy.yml` an und kopierst den Inhalt hinein.
4. **Pages einschalten:** Gehe zu „Settings → Pages“ und wähle unter „Build and deployment → Source“ den Eintrag **„GitHub Actions“**.
5. Nach 1–2 Minuten ist die Seite unter `https://BENUTZERNAME.github.io` online. Den Fortschritt siehst du im Reiter „Actions“.

## Inhalte ändern

Jede Datei kannst du direkt auf github.com bearbeiten: Datei anklicken, auf den Stift klicken, ändern und „Commit changes“. Die Seite baut sich dann von selbst neu.

| Was | Datei |
|---|---|
| Name, Position, Links, Forschungsthemen | `hugo.toml` |
| Text „About“ auf der Startseite | `content/_index.md` |
| Publikationen | `data/publications.yaml` |
| Konferenzbeiträge | `data/presentations.yaml` |
| Eingeladene Workshops | `data/invited.yaml` |
| Lehre (`current: true` = „This term“ + Startseite) | `data/teaching.yaml` |
| Medien | `data/media.yaml` |
| CV-Abschnitte | `data/cv.yaml` |
| Impressum & Datenschutz | `content/legal.md` |

**Neue Publikation:** Kopiere einen bestehenden Eintrag in `data/publications.yaml`, setze ihn ganz oben ein und passe ihn an. Auf die Einrückung mit Leerzeichen kommt es an. Die obersten drei Einträge der Datei erscheinen automatisch auf der Startseite.

**Foto:** Lade ein Porträt (Hochformat, etwa 800 × 1000 px) als `static/images/profile.jpg` hoch. Bis dahin erscheinen die Initialen.

**Buchcover:** Das Cover liegt unter `static/images/book-cover.jpg`. Willst du es austauschen, lädst du eine neue Datei mit genau diesem Namen hoch. Alle Angaben zum Buch (Titel, Verlag, Seiten, ISBN, Link, Kurztext) stehen in `hugo.toml` im Abschnitt `[params.book]`. Sobald es einen direkten Link zum kostenlosen PDF gibt, trägst du ihn dort bei `pdfUrl` ein.

**PDFs deiner Artikel:** Lade dein akzeptiertes Manuskript nach `static/files/papers/` hoch. Beim passenden Eintrag in `data/publications.yaml` ergänzt du dann z. B. `pdf: "files/papers/weiss-2025-frontiers.pdf"`. Daraufhin erscheint ein dunkelblauer Button „PDF ↓“. Lade nur Fassungen hoch, die der Verlag erlaubt, also bei Abo-Artikeln das akzeptierte Manuskript und nicht das Verlags-PDF.

**Preprints:** Mit `preprint: "https://…"` erscheint der Button „Preprint“.

**Suchbegriffe:** Titel neuer Einträge landen automatisch in Google, in den strukturierten Daten und in der Datei `llms.txt` für KI-Tools. Zusätzlich kannst du bei jedem Eintrag eine Zeile `topics: ["Begriff 1", "Begriff 2"]` ergänzen. Diese Begriffe sieht man auf der Seite nicht, sie werden aber automatisch in deine Themenliste für Suchmaschinen übernommen.

**Open Access:** Mit `oa: true` erscheint ein grüner Button „Open Access“.

**CV als PDF:** Lade die Datei als `static/files/CV_Ana-Nzinga_Weiss.pdf` hoch. Auf der CV-Seite erscheint dann automatisch ein Download-Button. Achtung: Eine Fassung für die Website darf keine Privatadresse, keine private Telefonnummer und kein Geburtsdatum enthalten.

**Lehre:** Am Semesterende entfernst du bei den Kursen die Zeile `current: true`.

## Eigene Domain bei INWX

1. **GitHub:** Gehe zu „Settings → Pages → Custom domain“, trage `www.DEINE-DOMAIN.de` ein und klicke „Save“.
2. **INWX:** Gehe zu „Domains → DNS / Nameserver“ und klicke bei deiner Domain auf „DNS“. Lösche dort vorhandene A-, AAAA- und CNAME-Einträge, die auf INWX-Parkseiten zeigen. Lege dann diese Einträge an:

   | Typ | Name | Wert |
   |---|---|---|
   | CNAME | www | `BENUTZERNAME.github.io` |
   | A | *(leer)* | 185.199.108.153 |
   | A | *(leer)* | 185.199.109.153 |
   | A | *(leer)* | 185.199.110.153 |
   | A | *(leer)* | 185.199.111.153 |

   Die TTL kann auf 3600 bleiben.
3. **Warten**, bis GitHub unter „Custom domain“ einen grünen Haken zeigt. Das dauert zwischen 10 Minuten und ein paar Stunden. Setze dann den Haken bei **„Enforce HTTPS“**.
4. **Einmal neu bauen:** Gehe zu „Actions“, öffne den letzten Lauf und klicke „Re-run all jobs“. Erst dann zeigen alle Links und Suchmaschinen-Angaben auf die neue Domain.
5. Trag in `hugo.toml` ganz oben bei `baseURL` deine Domain ein.

**Verlängerung:** INWX verlängert die Domain automatisch, aber nur, wenn genug Guthaben auf dem Konto ist. Lade vor dem Ablaufdatum rechtzeitig auf.

## Google und Bing

1. **Google Search Console** (search.google.com/search-console): Wähle „Property hinzufügen → Domain“ und gib `DEINE-DOMAIN.de` ein. Google zeigt einen TXT-Eintrag `google-site-verification=…` an. Leg ihn in INWX als TXT-Eintrag mit leerem Namen an und lösch ihn nie wieder. Danach in Google auf „Bestätigen“ klicken.
2. Unter „Sitemaps“ trägst du `https://www.DEINE-DOMAIN.de/sitemap.xml` ein. Die Meldung „Konnte nicht abgerufen werden“ ist in den ersten Tagen normal.
3. Gib oben im Suchfeld (URL-Prüfung) deine Startseite ein und klicke „Indexierung beantragen“.
4. **Bing Webmaster Tools** (bing.com/webmasters): Melde dich an und wähle „Import from Google Search Console“. Dadurch wird alles übernommen. Danach kannst du unter „URL Submission“ die Startseite noch einmal einreichen.
5. Mit `site:DEINE-DOMAIN.de` bei Google bzw. Bing prüfst du, ob die Seite schon gefunden wird. Bei Google dauert das ein paar Tage, bei Bing oft 2–3 Wochen.

**Danach:** Verlinke die Website im LMU-Profil (falls möglich), bei ORCID („Websites & social links“), auf LinkedIn („Kontaktinfo → Website“), bei Google Scholar und bei ResearchGate. Solche Links helfen Google und KI-Tools am meisten.

## Lokal ansehen (optional)

Installiere Hugo und starte im Ordner `hugo server`. Die Seite läuft dann unter http://localhost:1313.
