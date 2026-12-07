# Hermes-Desktop-App verbinden (Hermes-Paket)

Gegenstück zu `desktop-app.md`: für das Hermes-Paket gibt es **keine lokale
Registrierung** — keine `ssh_configs.json`, kein `~/.claude.json`-Eintrag.
Die Hermes-Desktop-App verbindet sich als **„Remote gateway"** direkt mit dem
Agenten auf der VM: eine URL, dann dein Firmen-Login. Die App ist **Pflicht**:
dort arbeitest du mit dem Agenten, und nur dort steuerst du seinen
Bildschirm (Screen).

> [!important] Kein Token, kein VM-Desktop im Browser
> Du meldest dich mit **demselben Firmen-Login** an wie im Browser (ADR § 5.6h);
> es gibt kein Geheimnis, das du aufbewahren oder geschützt übertragen musst.
> Einen VM-Desktop im Browser gibt es für das Hermes-Paket nicht — Anmeldungen
> auf der VM laufen im **Screen der App**.

## Verbinden

Download (installiert in Teil 2 der Anleitung): macOS und Windows über
https://hermes-agent.nousresearch.com/desktop — unter Windows aus dem
**Microsoft Store** (signiert, Updates über den Store), nur ohne Store
**`Hermes-Setup.exe`** (Webseiten-Installer, siehe unten). Beim ersten
Start „Einrichtung überspringen“, keinen lokalen Agenten. In der App unter
**Settings → Gateways → Remote gateway** die Agent-URL eintragen:
`https://<VM_USER>-agent.<base-domain>` — aus der Übergabe-Nachricht (Pfad H)
bzw. `GATEWAY_AGENT_URL` aus Schritt 7. Der Admin liest sie mit
`ki-os-fleet vm zugang --user <VM_USER>` aus.

Danach meldet dich die App an: sie öffnet deinen **System-Browser** mit dem
Firmen-Login (RFC 8252 + PKCE), du meldest dich wie gewohnt an, und die App
übernimmt die Sitzung.

Auf **Pfad H** (nur Hermes-Paket) ist das die komplette Einrichtung: kein
SSH-Key, kein Skript, kein VM-Zugriff vom eigenen Gerät (ADR 22 Nr. 10).

## Screen: Anmeldungen auf der VM

Der Agent hat auf der VM einen eigenen Bildschirm mit Browser. Die App zeigt
ihn als **Screen** — oben unter **Bots → Bot → Scheduled Jobs**, per
Rechtsklick auf den Bot → **Open Screen** oder als Screen-Box unter dem Profil
in der Sessions-Leiste.

- **Live-Bild:** du siehst, was der Agent gerade tut; der Kopf zeigt, wer
  steuert („Bot is in control").
- **Übernehmen** („Take over"): der Rahmen wird rot, Tastatur und Maus steuern
  jetzt den Screen. Anmelden, 2FA, Captcha bestätigen. Der Agent ist solange
  gesperrt.
- **Zurückgeben** („Hand back"): der Agent steuert wieder und arbeitet mit der
  Sitzung weiter, die du gerade angemeldet hast. Den Screen schließen gibt
  ebenfalls zurück; bricht nur die Verbindung ab, behältst du die Steuerung bis
  zum Zurückgeben (nach einem Neuladen: **Hand back (force)**).
- **Tastatur läuft mit US-Belegung.** Beim Übernehmen sind auf einer
  deutschen Tastatur Y und Z vertauscht; Sonderzeichen und Umlaute landen als
  das Zeichen, das auf einer US-Tastatur an derselben Stelle liegt. Passwörter
  darum vor dem Absenden prüfen oder per Zwischenablage einfügen (Einfügen in
  den Screen funktioniert).

Firmen-Tools (Outlook, SharePoint, …) meldest du so an: dem Agenten sagen
„Melde mich bei Outlook an" oder im Dashboard (Agent-URL im Browser) Tab
**KI-OS → Anmeldungen** → „Anmelden". Der Login öffnet sich im Screen:
**Desktop-App → Screen → Übernehmen**, anmelden, **Zurückgeben**. Website-Logins
(CRM, Google, …) genauso: übernehmen, im Browser des Screens anmelden,
zurückgeben — die Sitzung bleibt auf der VM.

## Wie die Anmeldung funktioniert

- Deine Sitzung in der App ist **dieselbe** wie im Browser — angemeldet wird
  einmal, beim Firmen-IdP. Das Dashboard prüft kein eigenes Passwort: es
  vertraut der Identität, die der Gateway bestätigt hat.
- Nichts läuft „für immer": die Sitzung endet wie jede andere Firmen-Sitzung,
  die App erneuert sie im Hintergrund.
- Zugang entziehen heißt darum: Zugang **im IdP** entziehen — nicht beim Admin
  ein Token rotieren lassen.

## Was du vom Admin brauchst (Vorlage für die Anfrage)

Nicht geheim, darf per Mail kommen:

```
Hi Admin,

mein lokales Setup für die Hermes-Desktop-App steht. Schickst du mir
meine Agent-URL (https://<VM_USER>-agent.…)?

(ki-os-fleet vm zugang --user <VM_USER>)

Danke!
```

## Troubleshooting

| Symptom | Ursache / Fix |
|---|---|
| App verbindet nicht | Agent-URL im Browser öffnen: landest du beim Firmen-Login, ist der Gateway in Ordnung — dann in der App neu anmelden. Fehlerseite/Timeout = Admin |
| Anmeldung öffnet den Browser, kommt aber nicht zurück | Der Rücksprung geht an die App; Pop-up-/Standardbrowser-Blocker prüfen und erneut versuchen. Bleibt es dabei: Admin (`/auth/native/token` muss **422** antworten, nicht 302) |
| 401 nach funktionierender Kopplung | Sitzung abgelaufen oder im IdP beendet — in der App neu anmelden |
| Screen zeigt kein Bild / „Start screen" | „Start screen" klicken; startet er nicht, den Admin bitten (er prüft `ki-os-fleet vm doctor`, Check `bot-screen`) |
| Agent meldet `human_has_control` | Du hältst noch die Steuerung: im Screen **Zurückgeben** (bzw. **Hand back (force)**) |
| Falsche Zeichen beim Tippen im Screen | US-Belegung, siehe oben |

## Windows: Microsoft Store, Webseiten-Installer nur ohne Store

**Standard ist der Microsoft Store** (Entscheidung Nils, 28.11.2026): Produkt
`9PMXK8CZC7KR`, https://apps.microsoft.com/detail/9PMXK8CZC7KR, Paket-Identität
`NousResearchInc.HermesAgent`, mindestens Windows 11 22H2. Signiertes MSIX, auf
dem Rechner wird nichts gebaut, keine Adminrechte nötig, Updates kommen über den
Store mit jedem Release (auch Patches). Die Dateien liegen unter
`C:\Program Files\WindowsApps\` (für Benutzer nicht beschreibbar), je Benutzer nur
Registrierung + Daten. Aktualisiert wird über den Store (Bibliothek → „Updates
abrufen“), nicht über das Update-Menü der App. Download ~6,6 GB. Belegt bei
Feingeist (Johanna, 23.11.), nachdem `Hermes-Setup.exe` dort an „dependency
install failed“ scheiterte.

**`Hermes-Setup.exe` nur ohne Store:** Windows 10 bzw. Windows 11 vor 22H2,
oder der IT-Dienstleister hat den Store gesperrt. Bis 28.11. war er der Standard
(Paschertz, Immobetriebe). Scheitert er mit „app products or command publication
failed (exit 1)“, war es meist ein Download-Timeout (GitHub) → erneut starten,
Protokoll unter `%LOCALAPPDATA%\hermes`.

> [!warning] Kein Sideload über `stable.appinstaller`
> Der Windows-Sideload-Feed `stable.appinstaller` steht seit 14.10.2026 auf
> Desktop 0.22.0 und rückt nicht vor: Upstream baut die Stable-Releases seit
> v0.22.3 ohne Windows-Paket (offenes Issue NousResearch/hermes-agent#150104).
> Wer so installiert, bekommt keine Updates; Hermes ≥ v0.22.5 auf der VM lehnt bei
> Desktop ≤ 0.22.2 außerdem Chat archivieren/bearbeiten ab (`client_upgrade_required`).
> Die Upstream-Doku nennt `.appinstaller` (signiertes MSIX-**Bundle**) wieder als
> Weg, und die Canaries kommen inzwischen als `.msixbundle` — vor jeder Aussage an
> einen Kunden den Stand des stable-Feeds neu prüfen (Release-Seite, Installations-
> Doku), nicht aus dieser Notiz übernehmen.

**Wechsel des Installationswegs ist eine Neuinstallation:** Sideload
(`NousResearch.HermesBundled`), Store (`NousResearchInc.HermesAgent`) und
Webseiten-Installer (`%LOCALAPPDATA%\hermes\hermes-agent`) sind getrennte
Installationen. Erst die alte App entfernen (Einstellungen → Apps bzw. den
Eigenbau-Ordner), sonst steht die App doppelt da. Chats und Jobs liegen auf der
VM, neu einzutragen ist nur das Gateway.

Was der Webseiten-Installer tut und wann er nicht passt — `Hermes-Setup.exe` ist der **Bootstrap-Installer**:
er legt je Benutzer einen Quelltext-Checkout samt Python unter
`%LOCALAPPDATA%\hermes` an und baut die App dort selbst — `Hermes.exe` ist
unsigniert, die Prüfsumme wechselt mit jedem Update, Updates laufen über
PowerShell-Skripte (`-ExecutionPolicy Bypass`). Ein EDR (SentinelOne o. ä.)
stuft das als verdächtig ein und beendet die App (dann Store). Scheitert er mit „INSTALL
DIDN'T FINISH – dependency install failed“, ist das ein offener Upstream-Fehler
mit je Rechner anderer Ursache (`bootstrap-installer.log` anfordern).

**Terminalserver (mehrere Benutzer):** Windows Server hat keine Store-App, der
Sideload-Feed hängt (siehe oben). Installieren lässt sich die Store-Fassung je
Benutzer per `winget install 9PMXK8CZC7KR --source msstore` (bei einem Kunden
auf Windows Server 2025 gelaufen); einen geprüften Update-Weg gibt es dort
nicht — vor einer Zusage mit Nils klären. Vorher in jedem Fall den Altstand je
Benutzer entfernen (`%LOCALAPPDATA%\hermes\hermes-agent`, Reste früherer
Installationen in `%LOCALAPPDATA%\hermes` prüfen).

**Lokales Gateway neben der Fernverbindung** (`python.exe … gateway run --quiet`
aus dem Paket, Home `%LOCALAPPDATA%\hermes`, „No messaging platforms enabled“,
kommt nach Beenden binnen Sekunden wieder): **offener Upstream-Fehler der App ab
0.23**, auf Windows, macOS und Linux bestätigt — die VM kann es nicht abschalten.
Seit 0.23 startet die App ihren lokalen Teil als eigenständiges Gateway (unter
0.22 nicht, darum „lief vorher nicht“). Auslöser: gemerkte Chats von „Dieses
Gerät“ (Hintergrundabfragen dorthin) und die Warmhalte-Schleife der App; ein
veralteter lokaler Stand verstärkt es (Log `gateway restart exited 7`). Ein von
der App gestartetes Gateway beendet sich nie von selbst. Kein Schalter, keine
Umgebungsvariable, keine Richtlinie. Dem Kunden raten: **laufen lassen** (keine
Jobs, keine Verbindungen nach außen, ~60–250 MB je Benutzer); Stopp-Schleifen
per Skript nicht empfehlen. Stand vor jeder Antwort upstream prüfen (Issue-Suche
„remote primary still starts a local gateway“). Der 409 bei `owner-backfill`
im selben Log ist harmlos (fleet-ops-Troubleshooting).

**EDR-Ausnahme**, nur falls nach der Umstellung auf den Store noch nötig: keine
Ordner- oder Hash-Ausnahme, sondern den Pfad unter
`C:\Program Files\WindowsApps\NousResearchInc.HermesAgent_*` (nicht
beschreibbar), begrenzt auf `Hermes.exe` — das Paket enthält einen eigenen
Python-Interpreter.

Restliche PowerShell-Aufrufe auch im MSIX: Paketprüfung beim Update
(`-EncodedCommand`, `Get-AppxPackage`) und das Aufräumen beim Beenden
(`Get-CimInstance Win32_Process`) — beide ohne Schalter; eine reine
Fernbedien-Variante („Light") baut Upstream, veröffentlicht sie aber nicht.

## Abgrenzung

- `desktop-app.md` (Claude-Code-Desktop-App) gehört zum Claude-Paket. Hat die
  VM beide Pakete, kommt sie zusätzlich dazu; jedes Paket hat dann ein eigenes
  Chrome-Profil — Website-Logins einmal im Screen, einmal im VM-Desktop.
