# Lernlagune

Startseite für lernlagune.de. Von hier aus kommen die Kinder zu den Lernplattformen. Die Plattformen selbst laufen getrennt in ihren eigenen Repositories, diese Seite verlinkt sie nur.

- Reines HTML, CSS und JavaScript, ohne Framework, Build-Schritt oder Abhängigkeiten.
- Keine Cookies, kein Tracking, keine fremden Skripte oder Schriften. Alles liegt im Projekt.
- Nicht in Suchmaschinen: `<meta name="robots" content="noindex, nofollow">` in `index.html`, wie bei den Plattformen. Bewusst keine `robots.txt` mit Sperre, sonst könnten Suchmaschinen das noindex gar nicht lesen.
- Gestaltung und Designsystem: siehe `DESIGN.md`.

## Lokal ansehen

```
py -m http.server 4173 --bind 127.0.0.1
```

Dann im Browser `http://127.0.0.1:4173/` öffnen. Die Datei `index.html` direkt per Doppelklick öffnen funktioniert nicht, weil der Browser ES-Module von `file://` blockiert.

## Neue Station hinzufügen

Geändert wird nur `js/plattformen.js`. Die Seite baut die Fenster daraus selbst.

1. **Bild vorbereiten:** 720 px breit, das Motiv unten, oben ruhiges Wasser. Speichern als `assets/stationen/<id>.webp` (Qualität 60) und zusätzlich als `<id>.png`.
2. **Eintrag anlegen:** In `js/plattformen.js` einen bestehenden Eintrag kopieren und `id`, `name`, `beschreibung`, `url`, die Bildpfade, `alt` und `hoehe` (Pixelhöhe des Bildes) anpassen, dazu `fach`: die `id` des Fachs (`mathe`, `deutsch`, `medien` oder `spielen`), unter dessen Überschrift die Station steht. Die Reihenfolge der Einträge ist die Reihenfolge innerhalb des Fachs.
3. **Status setzen:** `status: 'live'` macht die Station antippbar. `status: 'bald'` zeigt sie als kleines Nebel-Fenster mit Schloss.
   **Freigabe (optional):** `freigabe` bekommt den Namen, unter dem die Plattform im Lehrerbereich des Perlentauchers steht (Verwaltung, Reiter „Plattformen“). Dann lässt sich die Station dort sperren, siehe „Stationen sperren und freigeben“. Der Name muss genau stimmen, er ist nicht immer gleich der `id` (zum Beispiel `riffakten` für `riff-akten`). Ohne das Feld ist die Station immer offen.
4. **Bild nachjustieren, falls nötig:** Wenn das Bild mit dem Text oder dem Pfeilknopf kollidiert, `abstandUnten` anpassen. Standard ist 70, kleinere Werte schieben das Bild tiefer.
5. **Versionsnummer hochzählen:** In `index.html` (bei `css/lagune.css?v=` und `js/lagune.js?v=`), in `js/lagune.js` (Import `plattformen.js?v=`) sowie in `impressum.html` und `datenschutz.html` (bei `css/lagune.css?v=` und `css/recht.css?v=`) überall dieselbe Zahl um eins erhöhen. Sonst zeigen iPads noch eine Weile die alte Liste aus dem Zwischenspeicher.
6. **Prüfen:** `py tests/pruefen.py` laufen lassen und die Seite einmal hoch und einmal quer ansehen.

Die Stationen stehen nach Fächern geordnet: Über jeder Gruppe steht eine Überschrift, darunter die Fenster des Fachs (quer drei nebeneinander, iPad hoch zwei, Handy eins). Der Platzhalter steht allein ganz unten.

**Neues Fach:** In `js/plattformen.js` oben in der Liste `faecher` einen Eintrag mit `id`, `name` (Überschrift) und `farbe` (Leuchtpunkt in der Überschrift und unter den Stationsnamen) ergänzen. Die Reihenfolge der Liste ist die Reihenfolge der Abschnitte. Ein Fach ohne Station wird nicht angezeigt.

## Stationen sperren und freigeben

Gesperrt und freigegeben wird nicht hier, sondern im Lehrerbereich des Perlentauchers (Verwaltung, Reiter „Plattformen“). Dafür ist kein Push nötig.

- Beim Laden fragt die Seite einmal eine öffentlich lesbare Liste ab: je Plattform „offen“ oder „gesperrt“, sonst nichts. Die Adresse steht in `js/lagune.js` (`FREIGABE_ADRESSE`).
- Eine gesperrte Station zeigt statt des Pfeilknopfs das Schild „Bald offen“ und ist nicht antippbar. Das Bild bleibt farbig.
- Ist die Liste nicht erreichbar oder antwortet sie nicht innerhalb von vier Sekunden, bleiben alle Stationen offen.
- Das ist die einzige Verbindung der Seite nach außen. Die Sicherheitsregeln (CSP) in `index.html` erlauben genau diese Adresse, der Test prüft das, und `datenschutz.html` nennt die Abfrage unter Punkt 4. Es wird nichts mitgeschickt und nichts gespeichert.
- Die Sperre auf der Lernlagune ist ein Hinweis für Kinder. Die direkte Adresse einer Plattform sperrt sie nicht.

## Test

```
py tests/pruefen.py
```

Das Skript prüft:
- ob alle eingebundenen Dateien vorhanden sind
- dass keine fremden Skripte eingebunden sind
- ob die Sicherheitsregeln (CSP) gesetzt sind
- dass es genau eine Abfrage nach außen gibt (Freigabe der Stationen), ohne Cookies und ohne Absender, und dass die CSP nur diese Adresse erlaubt
- ob die Zieladressen der Plattformen erreichbar sind (HTTP 200)
- ob der erste Aufruf im Ladebudget bleibt: Grundseite unter 400 KB, insgesamt höchstens 400 KB + 50 KB je Station (Stationsbilder als WebP mit Qualität 60 speichern)

## Ordner

| Pfad | Inhalt |
|---|---|
| `index.html` | Seite, Sicherheitsregeln (CSP), Ersatzlinks ohne JavaScript, Fuß mit den Links zu Impressum und Datenschutz |
| `impressum.html`, `datenschutz.html` | Leseseiten für Erwachsene (seit 14.11.2026). Ohne JavaScript, eigene CSP mit `script-src 'none'`. Die Datenschutzseite beginnt mit einer kurzen Fassung für Kinder. |
| `css/lagune.css` | Gestaltung. Der Maßstab `--s` rechnet die Werte aus dem Entwurf (1088 px breit) auf die echte Breite um. |
| `css/recht.css` | Gestaltung der beiden Leseseiten. Farben, Schriften und Maßstab kommen aus `lagune.css`. |
| `js/plattformen.js` | **Liste der Stationen** (hier wird gepflegt) |
| `js/lagune.js` | baut die Fenster und misst die echte Bildschirmbreite. Pausiert die Bewegung, wenn sie nicht zu sehen ist. |
| `assets/` | Hintergrund, Stationsbilder, Schriften (OFL-Lizenzen liegen bei) |
| `tests/pruefen.py` | Schnelltest |
| `.impeccable/`, `Dateien/` | nur lokal: Entwürfe, Messungen, Originale. Per `.gitignore` aus dem Repo ausgeschlossen. |

## Wichtige Entscheidungen

- **Fenster bündig, nicht gekippt.** Das weicht bewusst von Entwurf C ab, ebenso die größere Schrift.
- **Glas ohne Lichtbrechung.** Nur eine leichte Unschärfe (6 px), damit es auch auf alten iPads flüssig läuft.
- **Sparsame Bewegung.** Nur das Licht und ein paar Blasen am Rand bewegen sich. Bei „Bewegung reduzieren“ steht alles still.
- **Maßstab ohne Scrollleiste.** JavaScript setzt `--breite` auf die echte Breite, damit eine Windows-Scrollleiste kein Fenster in die nächste Zeile schiebt.
- **Alle Bilder aus Canva**, eigens für die Lernlagune erstellt.

## Veröffentlichen

Die Seite liegt im Repo `Setsna/lernlagune` und wird über GitHub Pages ausgeliefert. Die Datei `CNAME` legt die Domain `lernlagune.de` fest. Ein Push auf `main` veröffentlicht die Änderungen automatisch, nach etwa 1–2 Minuten sind sie online.

```
git add -A
git commit -m "Neue Station: …"
git push
```

Die `.gitignore` lässt nur die Webseite ins Repo. Alles andere bleibt lokal. Eine neue Datei auf oberster Ebene (wie `impressum.html`) muss dort freigegeben werden, sonst fehlt sie online.

Ändert sich, was die Seite speichert oder welcher Dienst eingebunden ist, muss `datenschutz.html` mitgeändert werden.

## Hosting und Domain (Stand 14.11.2026)

- **Repo:** https://github.com/Setsna/lernlagune (öffentlich). Pages läuft aus dem Branch `main`, Ordner `/`.
- **Domain:** `lernlagune.de` liegt bei netcup (CCP → Domains → lernlagune.de → CloudDNS).
- **DNS-Einträge** (TTL 3600):

| Name | Typ | Ziel |
|---|---|---|
| @ | A | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 |
| @ | AAAA | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 |
| www | CNAME | setsna.github.io. |
| _github-pages-challenge-Setsna | TXT | Prüfcode von GitHub (GitHub → Settings → Pages → Verified domains) |

- **Die Domain ist bei GitHub verifiziert** (seit 14.11.2026). Damit kann kein fremdes GitHub-Konto `lernlagune.de` für eine eigene Seite eintragen. Der TXT-Eintrag muss stehen bleiben: GitHub prüft ihn weiter, ohne ihn verliert die Domain den Status „verifiziert“.
- `www.lernlagune.de` leitet automatisch auf `lernlagune.de` um.
- Das HTTPS-Zertifikat stellt GitHub automatisch aus und verlängert es selbst. „Enforce HTTPS“ ist in den Pages-Einstellungen eingeschaltet.
- Andere DNS-Einträge (z. B. für E-Mail) gibt es nicht. Wer später welche ergänzt, lässt die Einträge oben unverändert. Einträge, die auf GitHub zeigen, ohne dass dort eine Seite liegt, gehören gelöscht.
- Die verlinkten Plattformen laufen unabhängig in eigenen Repos unter `setsna.github.io`. Diese Seite verlinkt sie nur.
