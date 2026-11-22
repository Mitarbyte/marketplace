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
https://hermes-agent.nousresearch.com/desktop — unter Windows **`Hermes-Setup.exe`**
(Webseiten-Installer, baut die aktuelle Version). Das signierte MSIX nur noch
als Ausnahme für Terminalserver und Geräte mit EDR (siehe unten). Beim ersten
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

## Windows: Webseiten-Installer, MSIX nur als Ausnahme

**Standard ist `Hermes-Setup.exe`** (Entscheidung Nils/Moritz, 11/2026, belegt
bei Paschertz, Immobetriebe): Der Sideload-Feed `stable.appinstaller` stand
seit 14.10.2026 auf Desktop 0.22.0, und Hermes ≥ v0.22.5 auf der VM lehnt bei
Desktop ≤ 0.22.2 Chat archivieren/bearbeiten ab (`client_upgrade_required`).
Scheitert der Installer mit „app products or command publication failed
(exit 1)“, war es meist ein Download-Timeout (GitHub) → erneut starten,
Protokoll unter `%LOCALAPPDATA%\hermes`.

Was der Webseiten-Installer tut und wann er nicht passt — `Hermes-Setup.exe` ist der **Bootstrap-Installer**:
er legt je Benutzer einen Quelltext-Checkout samt Python unter
`%LOCALAPPDATA%\hermes` an und baut die App dort selbst — `Hermes.exe` ist
unsigniert, die Prüfsumme wechselt mit jedem Update, Updates laufen über
PowerShell-Skripte (`-ExecutionPolicy Bypass`). Ein EDR (SentinelOne o. ä.)
stuft das als verdächtig ein und beendet die App.

Nur auf **Terminalservern und Geräten mit EDR** bleibt deshalb das **signierte
MSIX** der Weg (vorher die Feed-Version prüfen: `curl -s …/stable.appinstaller`
→ `MainBundle Version`; Herausgeber `CN=Nous Research Inc.`,
Azure Trusted Signing, mindestens Windows 11 22H2 bzw. Server 2025),
installiert und aktualisiert vom Windows App Installer aus
`stable.appinstaller` (Update-Prüfung beim Start, alle 12 h). Die Dateien liegen
einmal unter `C:\Program Files\WindowsApps\` (für Benutzer nicht beschreibbar),
je Benutzer nur Registrierung + Daten.

**Terminalserver (mehrere Benutzer):**

- Je Benutzer: `.appinstaller`-Datei öffnen bzw. per Anmeldeskript
  `Add-AppxPackage -AppInstallerFile https://hermes-assets.nousresearch.com/releases/win32/stable/stable.appinstaller`
  — Updates bleiben beim App Installer.
- Zentral für alle: `.msixbundle` aus dem Descriptor (`MainBundle Uri`) per
  `Add-AppxProvisionedPackage -Online -PackagePath <bundle> -SkipLicense`;
  Updates rollt dann die IT selbst aus.
- Vorher den Eigenbau je Benutzer entfernen (`%LOCALAPPDATA%\hermes\hermes-agent`);
  in der neuen App die Agent-URL eintragen und neu anmelden.
- **EDR-Ausnahme**, nur falls nach der Umstellung noch nötig: keine Ordner-
  oder Hash-Ausnahme, sondern **Signer** `Nous Research Inc.` — oder Pfad unter
  `C:\Program Files\WindowsApps\NousResearch.HermesBundled_*` (nicht
  beschreibbar). Das Paket enthält einen signierten Python-Interpreter; die
  Ausnahme darum auf `Hermes.exe` begrenzen, nicht auf den ganzen Signer.

Restliche PowerShell-Aufrufe auch im MSIX: Paketprüfung beim Update
(`-EncodedCommand`, `Get-AppxPackage`) und das Aufräumen beim Beenden
(`Get-CimInstance Win32_Process`) — beide ohne Schalter; eine reine
Fernbedien-Variante („Light") baut Upstream, veröffentlicht sie aber nicht.

## Abgrenzung

- `desktop-app.md` (Claude-Code-Desktop-App) gehört zum Claude-Paket. Hat die
  VM beide Pakete, kommt sie zusätzlich dazu; jedes Paket hat dann ein eigenes
  Chrome-Profil — Website-Logins einmal im Screen, einmal im VM-Desktop.
