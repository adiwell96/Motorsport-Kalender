# Projektdatei: Motorsport-Kalender (Übergabe an neuen Claude-Account)

Stand: 07.12.2026 · Sprache: Deutsch · Zeitzone: Europe/Berlin

> **Für Claude:** Diese Datei enthält alles, um das Projekt weiterzuführen. Der Nutzer möchte
> **nichts selbst pflegen**. Er will nur die Einträge in seinem Apple Kalender bekommen.
> Antworte auf Deutsch, kurz und handyfreundlich.

---

## 1. Ziel und Wünsche des Nutzers

- Ein **dauerhaft automatisch synchronisierter Motorsport-Kalender** im **Apple Kalender** (Abo per webcal).
- Session-Zeiten (Training, Qualifying, Rennen, Etappen) in **deutscher Zeit**.
- In jedem Termin: **wo es in Deutschland läuft**, als antippbare Links.
  - **Deutsche Angebote immer zuerst** (🇩🇪), danach internationale (▶️).
  - **Pay-TV gehört dazu**: Sky / Sky Go / WOW, discovery+, Eurosport, Motorvision TV, DF1, PitCast, Motorsport.tv, Joyn, RTL+, Disney+ usw.
  - Links **regelmäßig überprüfen**, tote Links ersetzen.
- **Doppelte Einträge vermeiden**: Rennen, die zu zwei Serien zählen, nur einmal.
- Eine reine Abo-Lösung über Motorsport-Total hatte der Nutzer schon, sie **passt ihm nicht**. Grund: nur Wochenenden, keine Sessions, kein TV.

## 2. Wie es technisch funktioniert

| Baustein | Wo | Was |
|---|---|---|
| GitHub-Repository | **github.com/adiwell96/Motorsport-Kalender** (öffentlich) | Generator, Daten, Workflow |
| Generator | `generator/build.py` (nur Python-Standardbibliothek) | baut die ICS-Dateien |
| GitHub Actions | `.github/workflows/build.yml` | **2× täglich** (03:17 und 15:17 UTC) und bei jedem Push: bauen, Link-Check, über GitHub Pages veröffentlichen |
| GitHub Pages | **https://adiwell96.github.io/Motorsport-Kalender/** | Übersichtsseite mit Abo-Links |
| Abo-Adresse (alles) | `webcal://adiwell96.github.io/Motorsport-Kalender/motorsport.ics` | Gesamtkalender |
| Abo pro Serie | `…/<serien-id>.ics`, Regionen: `gtwc-europe.ics`, `gtwc-america.ics`, `gtwc-asia.ics`, `gtwc-australia.ics`, `cigt-sprint.ics`, `cigt-endurance.ics` | einzelne Kalender |
| Status | `…/status.json` | Anzahl Termine pro Serie, Warnungen, tote Links |
| Recherche | geplante Aufgabe in Claude (**Di + Do 18:43 Uhr**) | trägt Zeitpläne, TV und Links ein, prüft Links |

**Wichtig:** Der Kalender läuft auf GitHub **unabhängig von Claude** weiter: Wochenenden, F1-Sessions, Link-Check und Veröffentlichung. Claude wird nur für die Recherche gebraucht, also für Session-Zeiten der übrigen Serien, TV und Stream-Links sowie neue Saisonkalender.

### Datenquellen (automatisch)
1. **Motorsport-Total-Gesamtfeed** `https://www.motorsport-total.com/motorsport-termine/termine.ics`: Rennwochenenden der meisten Serien als ganztägige Termine.
2. **Jolpica-F1-API** `https://api.jolpi.ca/ergast/f1/<jahr>.json`: alle F1-Sessions minutengenau.
3. **`data/sessions/*.json`**: von der Recherche gepflegt.
   - Wochenend-Dateien `JJJJ-MM-TT_<serie>_<ort>.json` mit Sessions (Zeiten in Ortszeit plus `timezone`).
   - Saison-Dateien `saison_<serie>_<jahr>.json` mit `weekends` (ganztägig), für Serien ohne Feed.
   - Vorlagen: `_beispiel.json`, `_beispiel_saison.json`. Dateien mit `_` am Anfang werden ignoriert.
4. **`data/tv_overrides.json`**: TV und Links für einzelne Wochenenden, vor allem für F1.
5. **`data/series.json`**: Serien, Standard-TV, `links`, `youtube`, `quellen`, `regionen`, `mt` (Name im Motorsport-Total-Feed, teils mit Bindestrich, z. B. „Porsche-Supercup“).
6. **`data/zusammenlegen.json`**: Serienpaare, deren gemeinsame Rennen zu einem Termin zusammengelegt werden.
7. **`data/cache/`**: letzte gute Kopie der Quellen plus `linkcheck.json`. Wird von Actions committet („Quellen-Cache aktualisiert [skip ci]“).

### Regeln im Generator
- **Termin-Titel**:
  - `🏁 <Serie>: <Event>` für Wochenenden, ganztägig.
  - `🏎️ <Serie>: <Event> – <Session>` für Sessions mit Uhrzeit.
  - Bei Regionen: `GTWC Europe`, `CIGT Sprint` usw.
  - Bei zusammengelegten Rennen: `GTWC Europe + IGTC`.
- **Beschreibung**: `📺 Deutschland: …`, Uhrzeit deutsch, dann Links (🇩🇪 zuerst), Notiz, Quelle. Das URL-Feld enthält den ersten (deutschen) Link.
- **Zusammenlegen** (`zusammenlegen.json`): gtwc↔igtc, 24hn↔igtc, supergt↔igtc, dakar↔w2rc. Bedingung: zeitliche Überschneidung und ein gemeinsames Streckenwort (mit Aliasliste, z. B. Austin = Texas = COTA). Der Termin erscheint trotzdem in beiden Serien-Kalendern.
- **Rahmenrennen bleiben getrennt**, z. B. Supercup bei F1, Carrera Cup oder GT Masters bei DTM.
- **Doppelte Wochenenden** derselben Serie und Region mit gleichem Startdatum: Motorsport-Total gewinnt.
- **Link-Check**:
  - Tot = 404 oder 410, ein YouTube-Video „nicht verfügbar“ oder ein Host, der zweimal nicht erreichbar war. Tote Links werden automatisch ausgeblendet.
  - 401, 403 und 429 (Login, Bot-Schutz) gelten als „ok-geschützt“.
- Vergangene Termine bleiben 120 Tage sichtbar.

## 3. Serien und Übertragung (Stand 07.12.2026)

`(N)` = Angabe vom Nutzer, nur ändern, wenn eine aktuelle Quelle einen Senderwechsel belegt.

| ID | Serie | Übertragung DE / Links |
|---|---|---|
| f1 | Formel 1 | Sky Sport F1, Sky Go, WOW; ausgewählte Rennen RTL / RTL+ (N) |
| supercup | Porsche Supercup | Sky / WOW (Rahmen F1) |
| wec | FIA WEC | discovery+ `https://www.discoveryplus.com/de/de`, Eurosport (N) |
| imsa | IMSA | Motorvision TV `https://www.motorvision.tv` (N) |
| fe | Formel E | Disney+; Free-TV offen (bisher DF1) |
| wrc | Rallye-WM | Rally.TV `https://rally.tv` (N); Quelle `https://www.wrc.com/en/calendar?rb3TabId=upcoming` |
| w2rc | W2RC | keine Live-Rennen, tägliche Zusammenfassung: discovery+/Eurosport, YouTube `@PITWALK` (N) |
| dakar | Rallye Dakar | wie W2RC (N); Dakar 2027 ab 09.01.2027 |
| dtm | DTM | ProSieben + Joyn `https://www.joyn.de` (N) |
| gtm | ADAC GT Masters | Joyn, SPORT1, ServusTV On, YouTube ADAC Motorsport |
| pccd | Carrera Cup Deutschland | Joyn; Porsche Motorsport Hub; Kalender 2027 eingetragen |
| gtwc | GT World Challenge (Europe/America/Asia/Australia) | YouTube `@GTWorld` (auch deutscher Kommentar) (N) |
| igtc | IGTC | YouTube `@GTWorld` (N) |
| sro | weitere SRO-GT3-Serien | YouTube `@GTWorld` |
| alms | Asian Le Mans Series | YouTube Asian Le Mans Series; Quelle `https://www.asianlemansseries.com` (N) |
| supergt | Super GT | YouTube supergtmovie |
| supercars | Supercars | SportDigital (DACH), SuperView, YouTube `@supercars` (N) |
| 24hseries | 24H Series (Creventic) | 🇩🇪 `@MotorsportTelevisionDE/streams`, sonst `youtube.com/user/24HSeries` (N) |
| nls | NLS | YouTube VLN official |
| 24hn | 24h Nürburgring | NITRO / RTL+, YouTube |
| gtopen | GT Open | YouTube `@GTOPENseries`; Kalender 2027 vorläufig eingetragen |
| cigt | Campionato Italiano GT (Sprint/Endurance) | YouTube `@ACISportTVofficial` (italienisch) (N); Kalender 2027 eingetragen |
| tcr | FIA TCR World Tour | 🇩🇪 `@MotorsportTelevisionDE/featured`, international `@TCRTV` (N) |

**Offizielle Quellen vom Nutzer** (stehen in `quellen`):
- GT Open `https://gtopen.gtsport.es`
- W2RC `https://www.worldrallyraidchampionship.com/en/`
- GTWC `https://www.gt-world-challenge.com/calendar`: rendert 2027 nur per JavaScript, deshalb Ankündigungen nutzen
- IGTC `https://www.intercontinentalgtchallenge.com/calendar`
- 24H Series `https://www.24hseries.com/races`
- Supercup `https://racing.porsche.com/de-DE/series/mobil-1-supercup`
- Asian Le Mans Series `https://www.asianlemansseries.com`
- CIGT `https://acisport.it/en/cigt/calendar-and-results/2026`: war nicht abrufbar, deshalb ACI-Magazin „L'Automobile“
- TCR `https://www.fiatcrworldtour.com/events`: Seite ohne Jahresangaben, Termine dort wurden nicht übernommen

**Saison 2027 schon eingetragen:** Carrera Cup DE, 24H Series, GT Open (vorläufig, nur Renntage), GTWC America/Asia/Australia (vorläufig), CIGT, W2RC, weitere SRO-Serien. GTWC Europe und IGTC kommen über den Feed.

## 4. Die Recherche (geplante Aufgabe)

Die ausführliche Anleitung steht im Repository in **`RECHERCHE.md`**. Kernpunkte:
- Für alle Serien die Wochenenden der **nächsten 21 Tage**: offizielle Zeitpläne (`quellen` zuerst), deutsche Übertragung, direkte Stream-Links.
- **Ganzer Kalender**: Übertragungs-Links ergänzen, sobald angekündigt, deutsch zuerst und Pay-TV inklusive.
- `data/cache/linkcheck.json` lesen und tote Links ersetzen.
- **Saison-Übersichten** für Serien ohne Feed pflegen (w2rc, gtopen, 24hseries, sro, cigt; neue Kalender eintragen).
- **GTWC/CIGT**: Feld `region` setzen.
- **F1**: keine Session-Dateien anlegen (die kommen aus der API), nur TV und Links in `tv_overrides.json`.
- Gemeinsame Rennen nur bei der Hauptserie eintragen.
- Nur belegte Zeiten, nichts schätzen; `source` angeben; mit `python generator/build.py --offline` prüfen; committen und pushen.

### Prompt der geplanten Aufgabe (im neuen Account 1:1 anlegen)
Zeitplan: **Dienstag + Donnerstag 18:43 Uhr Europe/Berlin** (`CRON_TZ=Europe/Berlin 43 18 * * 2,4`), Push-Benachrichtigung an.

```
Pflege den Motorsport-Kalender im GitHub-Repository adiwell96/Motorsport-Kalender.

1. Hänge das Repository mit add_repo (owner "adiwell96", repo "Motorsport-Kalender", access "push") an diese Sitzung an und klone es wie dort beschrieben.
2. Lies RECHERCHE.md im Repository und führe den Auftrag dort vollständig aus: Für alle Serien in data/series.json die Rennwochenenden der nächsten 21 Tage ermitteln, offizielle Session-Zeitpläne recherchieren (zuerst die Seiten im Feld "quellen"), die Übertragung in Deutschland recherchieren – deutsche Angebote zuerst, Free-TV und Pay-TV – und als JSON in data/sessions/ bzw. data/tv_overrides.json eintragen (F1-Zeiten kommen aus der API, dort nur TV/Links eintragen). Übertragungs-Links als Liste "links" [{name, url, sprache}] eintragen und jeden Link vorher prüfen. Tote Links aus data/cache/linkcheck.json ersetzen. Nur belegte Zeiten eintragen, nichts schätzen. Quelle im Feld "source" angeben.
3. Mit "python generator/build.py --offline" prüfen, dass keine Warnung zu Session-Dateien kommt.
4. Vor dem Push "git pull --rebase". Commit auf main mit der Nachricht "Zeitpläne aktualisiert (KW <Kalenderwoche>)" und pushen. Der Kalender wird danach automatisch über GitHub Actions neu gebaut.
5. Antworte am Ende auf Deutsch mit einer kurzen Liste: welche Wochenenden neu oder geändert sind, mit TV-Sender und Links, welche Serien noch ohne veröffentlichten Zeitplan sind und welche toten Links ersetzt wurden. Wenn das Pushen scheitert, sag das deutlich und nenne den Grund.
```

## 5. Umzug auf den neuen Claude-Account: Schritte

1. Im neuen Account **GitHub verbinden** (Einstellungen → Connectors → GitHub Integration → Connect) und dabei **dasselbe GitHub-Konto `adiwell96`** verwenden.
2. Der **Claude GitHub App** Zugriff auf `Motorsport-Kalender` geben: `https://github.com/apps/claude/installations/select_target` → adiwell96 → „Only select repositories“. Ohne diesen Schritt kann Claude lesen, aber nicht pushen.
3. Claude bitten, die **geplante Aufgabe** mit dem Prompt aus Abschnitt 4 anzulegen und einmal sofort zu starten.
4. Im **alten Account** die geplante Aufgabe „Motorsport-Kalender: Zeitpläne & TV recherchieren“ löschen oder pausieren, damit nicht zwei Recherchen gleichzeitig pushen.
5. Am **Kalender-Abo in Apple** ändert sich nichts. Die Adresse bleibt gleich.

Falls der Nutzer **ohne GitHub** arbeiten möchte: Die Veröffentlichung als abonnierbare ICS-Adresse braucht einen öffentlich erreichbaren Webspeicher. Artefakte in Claude sind privat und taugen nicht als Kalender-Abo. GitHub ist dafür die einfachste kostenlose Lösung und läuft auch ohne Claude weiter.

## 6. Offene Punkte

- **Recherche prüfen:** Die Läufe seit dem 24.11.2026 sind „erfolgreich“, haben aber keine neuen Commits erzeugt. Vermutlich liegt das an der Winterpause. Vor dem Dakar-Start am 09.01.2027 und vor dem Saisonstart prüfen, ob Etappen und Sessions eingetragen werden.
- **TCR World Tour 2027:** Der Kalender ist noch nicht veröffentlicht. Nachtragen, sobald er kommt.
- **24H Dubai 2027:** Das Rennen fehlt im 24H-Series-Kalender 2027. Beobachten.
- **Formel E:** Der Free-TV-Partner für 2026/27 ist offen. Prüfen, ob DF1 bleibt.
- **Pay-TV-Links** führen oft nur auf die Anbieter-Startseite. Direkte Event-Links ergänzen, wenn möglich.
- Zu Sepang (GTWC Asia 2027) widersprechen sich die Quellen: 3.–4. April eingetragen, eine Quelle nennt 4./5. April.

## 7. Verwandte Projekte des Nutzers (nicht Teil dieses Kalenders)

- **Auto-Veranstaltungskalender** (Messen, Concours, Car-Culture-Treffen) im eigenen Repository `adiwell96/Auto-Veranstaltungen`, eigene geplante Aufgabe am 1. und 15. jedes Monats. **Keine Motorsport-Serien** aus diesem Kalender dort aufnehmen.
- **Tägliches Automagazin „Drehmoment“** als Artefakt mit eigener geplanter Aufgabe.
