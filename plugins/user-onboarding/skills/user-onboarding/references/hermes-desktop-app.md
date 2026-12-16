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
**Microsoft Store** (signiert, Updates über den Store). Ohne Store
(Terminalserver, Windows 10, Store gesperrt) die **Web-App**: Agent-URL im
Browser, keine Installation (siehe unten). Beim ersten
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

## Windows: Microsoft Store, ohne Store die Web-App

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

**Ohne Store die Web-App** (Entscheidung Nils, 15.12.2026): Windows 10,
Windows 11 vor 22H2, Windows Server/Terminalserver oder ein vom
IT-Dienstleister gesperrter Store. Jeder öffnet seine Agent-URL
`https://<VM_USER>-agent.<base-domain>` in Edge oder Chrome, meldet sich mit dem
Firmen-Login an und landet direkt im Dashboard — kein Gateway eintragen, nichts
installieren, auf dem Terminalserver muss sich niemand abmelden. Die übrigen
Schritte (Modell verbinden, Test im Chat) laufen im Dashboard wie in der App.
Grenze: den **Screen** (Übernehmen → anmelden → Zurückgeben) gibt es nur in der
Desktop-App; Website-Logins im Browser der VM erledigt dann jemand mit App
(Admin oder IT-Dienstleister). Erster Fall: Schwerber Haus (Terminalserver
Server 2019, 15.12.).

> [!note] `Hermes-Setup.exe` gibt es nicht mehr
> Die Download-Seite bietet unter Windows nur noch `stable.appinstaller`
> (geprüft 15.12.2026). Der frühere Webseiten-Installer (bis 28.11. Standard,
> Paschertz, Immobetriebe) startete nur `install.ps1 -IncludeDesktop`; diesen Weg
> (je Benutzer Eigenbau, unsigniert, auf Server ungetestet) nicht mehr anbieten.
> Bestehende Eigenbauten bleiben, bis sie Probleme machen.

> [!warning] Kein Sideload über `stable.appinstaller`
> Der Windows-Sideload-Feed `stable.appinstaller` steht seit 14.10.2026 auf
> Desktop 0.22.0 und rückt nicht vor: Upstream baut die Stable-Releases seit
> v0.22.3 ohne Windows-Paket (offenes Issue NousResearch/hermes-agent#150104).
> Wer so installiert, bekommt keine Updates; Hermes ≥ v0.22.5 auf der VM lehnt bei
> Desktop ≤ 0.22.2 außerdem Chat archivieren/bearbeiten ab (`client_upgrade_required`).

**Wechsel des Installationswegs ist eine Neuinstallation:** Sideload
(`NousResearch.HermesBundled`), Store (`NousResearchInc.HermesAgent`) und
Webseiten-Installer (`%LOCALAPPDATA%\hermes\hermes-agent`) sind getrennte
Installationen. Erst die alte App entfernen (Einstellungen → Apps bzw. den
Eigenbau-Ordner), sonst steht die App doppelt da. Chats und Jobs liegen auf der
VM, neu einzutragen ist nur das Gateway.

Was der frühere Webseiten-Installer tat (für Bestand) — `Hermes-Setup.exe` war der **Bootstrap-Installer**:
er legt je Benutzer einen Quelltext-Checkout samt Python unter
`%LOCALAPPDATA%\hermes` an und baut die App dort selbst — `Hermes.exe` ist
unsigniert, die Prüfsumme wechselt mit jedem Update, Updates laufen über
PowerShell-Skripte (`-ExecutionPolicy Bypass`). Ein EDR (SentinelOne o. ä.)
stuft das als verdächtig ein und beendet die App (dann Store). Scheitert er mit „INSTALL
DIDN'T FINISH – dependency install failed“, ist das ein offener Upstream-Fehler
mit je Rechner anderer Ursache (`bootstrap-installer.log` anfordern).

**Terminalserver (mehrere Benutzer):** Windows Server hat keinen Microsoft Store,
der Sideload-Feed hängt, und das MSIX verlangt Windows 11 22H2 (Server 2019 =
Build 17763). Weg ist die Web-App (siehe oben); ein vorhandener Eigenbau je
Benutzer (`%LOCALAPPDATA%\hermes\hermes-agent`) kann weg.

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
