# Analyse: Roborock Qrevo Edge (T) × Valetudo

> Recherche-Dokument im Fork `DobbyNator94/Valetudo`.
> Stand: 28.11.2026. Alle Aussagen sind mit Quellen belegt. Es wurden **keine**
> Support-Behauptungen erfunden und **keine** Code-Definitionen für diesen
> Roboter hinzugefügt, weil es dafür (noch) keine Grundlage gibt (siehe unten).

## TL;DR (Kurzfassung)

- **Der Roborock Qrevo Edge wird von Valetudo NICHT unterstützt.**
- Valetudos Liste unterstützter Roboter ist **abschließend** ("exhaustive").
  Was nicht drauf steht, wird nicht unterstützt. Bei Roborock endet die
  Unterstützung bei der Generation **Q7 Max / S8 / S8 Pro Ultra**. Es gibt
  **kein** Qrevo-, S8-MaxV- oder neueres Modell auf der Liste. [1][2][5]
- Für den Qrevo Edge (Modell **QX0VIM**) existiert **kein öffentlicher
  Root-Weg**. Das Modell taucht weder in Dennis Gieses Hardware-Datenbank
  (robotinfo.dev) noch im Teardown-Index (dontvacuum.me) auf; der verbaute
  **SoC ist unbekannt**. [3][4][6][7]
- **Ohne Root ist jede Valetudo-Code-Änderung wirkungslos.** Valetudo läuft
  als eigene Software *auf dem Roboter* und setzt System-Admin-Rechte (Root)
  voraus, die nur über einen Sicherheits-Exploit erreichbar sind. [1]
- **Fazit: Aktuell nicht machbar.** Es wurden deshalb bewusst **keine**
  Roboter-/Capability-Definitionen im Fork angelegt – das wäre eine erfundene
  Support-Behauptung. Dieses Dokument hält stattdessen genau fest, was fehlt
  und was als Nächstes nötig wäre.

## 1. Was ist der Qrevo Edge (T) genau?

- US-Handelsname **Qrevo Edge** → Roboter-Modell **QX0VIM**, Dock
  **EWFD30LRR** (US) bzw. **EWFD30HRR** (EU/230 V). Akku 14,4 V / 6400 mAh. [4][7]
- Achtung Namens-Wirrwarr: Es gibt zusätzlich den **Qrevo Edge S5A** mit einem
  **anderen** Roboter-Modell **RRE0VCM** (5200 mAh). Das ist *nicht* dasselbe
  Gerät, nur ein ähnlicher Name. [8]
- Eine eigene Variante „Edge **T**" ist in den öffentlichen Quellen (FCC-Manual,
  Matter-Zertifikat, Händler-Datenblätter) **nicht** als separates Modell
  nachweisbar – wahrscheinlich eine regionale/Marketing-Bezeichnung desselben
  QX0VIM. **Bitte am Gerät das echte Modell-Kürzel vom Aufkleber an der
  Unterseite ablesen** (Format `QX0...` oder `RRE0...`), das ist für alles
  Weitere entscheidend. [4][8]
- Matter-zertifiziert (Vendor 0x1480, Product 0x0101), nur 2,4-GHz-WLAN. Matter
  deckt aber nur Basisfunktionen ab – kein Ersatz für Valetudo. [9]

## 2. Warum "nicht unterstützt" bei Valetudo endgültig gemeint ist

Valetudo ist **keine** alternative Firmware, die man "einfach mal probiert".
Es ist eine Software, die die Hersteller-Cloud ersetzt und dafür tief in die
jeweilige Hersteller-Firmware eingreift. Voraussetzung ist **permanenter
Root-Zugriff** auf den Roboter. Dieser Root kommt ausschließlich von
Sicherheitsforschern (v. a. Dennis Giese), die **0-Day-Exploits** für genau
ein Modell / eine Hardware finden. Ohne so einen Exploit gibt es keinen Weg –
Valetudo zu "portieren" ohne Root ist technisch unmöglich. [1]

Zitat von der offiziellen Seite (sinngemäß): *"Diese Liste ist abschließend.
Steht dein Roboter nicht drauf, wird er nicht unterstützt. Bitte frag nicht, ob
jemand es 'versucht' hat."* [1]

## 3. Root-Status Roborock-Generationen (zur Einordnung)

| Modell | Root möglich? | Root-Methode öffentlich? | Valetudo | SoC |
|---|---|---|---|---|
| Roborock Q7 Max | ja (Q2/2022) | **ja** | **ja (supported)** | Allwinner R16 |
| Roborock S8 / S8 Pro Ultra | ja (04/2023) | **ja** | **ja (supported)** | Allwinner MR813 |
| Roborock Q Revo (a75, 2023) | ja (Q2/2023) | **nein** | WIP (nicht "supported") | Allwinner R16 |
| Roborock S7 Max Ultra (a65) | ja (03/2023) | **nein** | ja (Builder) | Allwinner R16 |
| **Qrevo Edge (QX0VIM, 2024/25)** | **unbekannt** | **nein** | **nein** | **unbekannt** |

Quelle: robotinfo.dev Rootability-Tabelle. [3][5] Wichtig: Selbst das ältere
"Q Revo" (a75) ist nur **WIP** mit **nicht-öffentlicher** Root-Methode – und der
**Edge ist noch neuer und nicht einmal in der Datenbank erfasst**. [3][5]

## 4. Ist der Edge Dreame- oder Roborock-basiert?

Die Annahme „neuere Qrevo = Dreame-ODM" ist für dieses Modell **nicht belegt**.
Die dokumentierten Roborock-Qrevo/-S8-Geräte nutzen **Allwinner-SoCs mit
Roborock-eigener Firmware** (teils Ubuntu-, teils OpenWRT/Tina-basiert), nicht
die Dreame-Plattform. [3][5] Für den **QX0VIM konkret liegt aber keine
SoC-/Firmware-Info vor** – das muss ein Teardown klären. Bitte **nichts** aus
anderen Modellen übertragen (Gefahr: Brick). [6][7]

## 5. Mögliche Root-Wege – und warum hier keiner bestätigt ist

| Weg | Für QX0VIM nutzbar? | Begründung |
|---|---|---|
| OTA-Exploit (unsignierte FW) | **Nein** | Funktioniert nur bei alten Roborocks (< 2020-03). Neue FW ist signiert/verschlüsselt. [10][3] |
| ADB über WLAN/USB | **Unbekannt** | Kein öffentlicher Bericht; moderne Roborocks haben ADB gesperrt. |
| UART / Lötpunkte (Teardown) | **Unbekannt** | Kein Teardown/kein Pinout veröffentlicht. [6] |
| "vinda"-Datei-Methode | **Nein/Unbekannt** | Modellspezifisch, verlangt Demontage + Löten, garantierbrechend; für QX0VIM nicht dokumentiert. [10] |
| Dustbuilder (valetudo-Builder) | **Nein** | QX0VIM ist dort nicht gelistet. [1][3] |

Kurz: **Für den Qrevo Edge ist derzeit kein einziger Root-Weg öffentlich
dokumentiert.**

## 6. Feature-Vergleich: Was Valetudo *könnte* (wenn Root da wäre) vs. Hersteller-App

Nur zur Einordnung – gilt für **unterstützte** Modelle. Valetudo bildet generisch
über "Capabilities" ab: Starten/Stoppen, Saugkraft, Live-Karte, Räume/Segmente,
No-Go-Zonen, virtuelle Wände, Zonen-Reinigung, Punkt-anfahren, Auto-Empty-Dock,
Wasserstufen, Karten-Management, MQTT/Home-Assistant-Anbindung. Robot-spezifische
Dinge (Heißwasser-Moppwäsche, Mopp-Trocknung, Selbstauffüllen, AdaptiLift-
Schwellenüberwindung, DuoDivide-Bürsten, Reactive-AI-Hinderniserkennung) müssen
pro Modell einzeln reverse-engineered und als Capability implementiert werden –
das setzt Root + Protokollanalyse am realen Gerät voraus. Für QX0VIM existiert
nichts davon. [11] (Siehe z. B. `backend/lib/robots/roborock/RoborockS8ValetudoRobot.js`
im Repo – jede solche Klasse liest `/etc/rr-info` **auf dem Roboter**, d. h. Root
ist zwingend.)

## 7. Risiken (unbedingt lesen)

- **Brick-Gefahr:** Ein falscher Flash/Exploit auf nicht erforschter Hardware
  kann den Roboter dauerhaft unbrauchbar machen.
- **Garantieverlust:** Teardown/Löten bricht Siegel und Garantie.
- **Cloud-Lockout / kein Zurück:** Falsche Firmware-Operationen können den
  Zugang sperren.
- **Keine Community-Grundlage:** Ohne vorhandenen Exploit müsste man selbst
  0-Days finden – ein unkalkulierbarer Forschungsaufwand.

## 8. Konkrete nächste Schritte für Robin

1. **Echtes Modell-Kürzel ablesen** (Aufkleber Unterseite): `QX0VIM` vs.
   `RRE0VCM` vs. etwas anderes. Foto genügt.
2. **Firmware-Version** notieren (Roborock-App → Geräteinfo).
3. **Seriennummer-Präfix** notieren (erste Zeichen, keine komplette SN nötig).
4. Prüfen, ob **ADB** erreichbar ist (nur falls technisch vertraut) – i. d. R.
   gesperrt.
5. **Entscheidung:** Da offiziell *nicht* unterstützt und *kein* Root-Weg
   öffentlich ist, ist der saubere Weg heute: Roboter stock lassen und ggf. per
   **Matter / Home Assistant** einbinden (Basisfunktionen), oder für echtes
   Valetudo ein **unterstütztes** Modell (z. B. S8 / S8 Pro Ultra / Q7 Max)
   anschaffen. [1][2]
6. Wer trotzdem forschen will: Anfrage über `requests.valetudo.cloud` stellen und
   einen **Teardown** des QX0VIM abwarten/anstoßen (SoC-Identifikation zuerst). [1]

## 9. Was in diesem Fork (bewusst) NICHT geändert wurde

- **Keine** neue Datei `RoborockQrevoEdgeValetudoRobot.js`, **keine**
  Capability-/Vendor-Definition, **keine** Map-/MQTT-Anpassung.
  Grund: Das würde eine **nicht existierende** Unterstützung vortäuschen und auf
  echter Hardware zu Fehlfunktionen/Brick führen. Erst wenn Root + Protokoll am
  realen QX0VIM belegt sind, lässt sich eine korrekte Klasse ableiten
  (analog `RoborockS8ValetudoRobot.js`).
- Attribution/Lizenz (Apache-2.0) des Upstreams bleibt unverändert erhalten.

## Quellen

- [1] Valetudo – Supported Robots (abschließende Liste): https://valetudo.cloud/pages/general/supported-robots/
- [2] Electronic Enzo – Valetudo Guide ("Roborock support tops out at Q7 Max"): https://electronicenzo.com/guides/valetudo-declouded-robot-vacuum/
- [3] robotinfo.dev – Roborock Übersicht/Rootability: https://robotinfo.dev/robotinfo_roborock.html
- [4] Roborock Qrevo Edge FCC-Manual (Modell QX0VIM): https://cdn.awsusor0.fds.api.mi-img.com/support/manuals/Roborock_Qrevo_Edge_FCC_user_manual.pdf
- [5] Privacy Smart Home – Valetudo 2026 Guide ("S8/Qrevo = Unsupported, Root path: None documented"): https://www.privacysmarthome.com/guides/valetudo-2026-robot-vacuum-guide-avoid-revision-traps/
- [6] dontvacuum.me – Teardown-Index (kein QX0VIM): https://dontvacuum.me/teardowns/
- [7] Roborock Qrevo Edge Support-Manual (QX0VIM/EWFD30HRR): https://support.roborock.com/hc/en-us/article_attachments/46138238109337
- [8] Robot Vacuum Atlas – Qrevo Edge vs. Edge S5A (QX0VIM vs. RRE0VCM): https://robotvacuumscout.com/learn/roborock-qrevo-edge-vs-edge-s5a/
- [9] MatterDevices.io – Roborock Qrevo Edge (QX0VIM, Matter 1.4): https://matterdevices.io/wifi/roborock-qrevo-edge/
- [10] Valetudo – Roborock Rooting/Installation (OTA/vinda): https://valetudo.cloud/pages/installation/roborock/
- [11] Valetudo-Quellcode, Roborock-Robot-Definitionen: `backend/lib/robots/roborock/` (dieses Repo)
