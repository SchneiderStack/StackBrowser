<div align="center">

<img src="twitch_browser_app_icon.ico" alt="StackBrowser" width="96" height="96">

# StackBrowser

**Der Twitch-Desktop-Client für Windows – Stream, Chat, Multiview und Moderation in einem Fenster.**

[![Release](https://img.shields.io/github/v/release/SchneiderStack/StackBrowser?style=for-the-badge&color=9146FF&label=Release)](https://github.com/SchneiderStack/StackBrowser/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/SchneiderStack/StackBrowser/total?style=for-the-badge&color=9146FF&label=Downloads)](https://github.com/SchneiderStack/StackBrowser/releases)
![Plattform](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

[**⬇ Download**](https://github.com/SchneiderStack/StackBrowser/releases/latest) ·
[Funktionen](#-funktionen) ·
[Installation](#-installation) ·
[Tastenkürzel](#-tastenkürzel) ·
[Selbst bauen](#-selbst-bauen)

</div>

<!--
  Screenshot einfügen, z. B.:
  <p align="center"><img src="docs/screenshot.png" alt="StackBrowser – Multiview mit Chat" width="900"></p>
-->

---

## ✨ Was ist der StackBrowser?

Ein schlanker Twitch-Client, der Video und Chat in **einem** Fenster zusammenbringt:
Der Player ist direkt eingebettet, der Chat zeigt animierte Emotes, Moderation, Hype Train und vieles mehr –
und mehrere Streams laufen nebeneinander, ohne dass dein Browser mit 20 Tabs kämpft.

Die App ist eine **einzelne EXE** (Runtime eingebaut), meldet sich per Twitch-Login an und hält sich selbst aktuell.

## 🚀 Funktionen

### 📺 Player & Streams
- **Eingebetteter Player** – `streamlink` holt den Stream, `mpv` rendert direkt ins Fenster. Qualitätswahl, Neustart und Vollbild in der Leiste.
- **Zurückspulen** – 10 s zurück/vor, Pause und Sprung zurück zur Live-Position (so weit, wie mpv gepuffert hat).
- **⊞ Multiview** – alle geöffneten Streams gleichzeitig als Raster oder *Fokus* (ein großer Stream + kleine Kacheln). Nur die fokussierte Kachel hat Ton und Chat.
- **Pop-out-Fenster** – jeden Stream in ein eigenes Fenster lösen, optional **📌 immer im Vordergrund**.
- **Live-Liste** – deine gefolgten Kanäle, die gerade live sind, mit Zuschauerzahl, Spiel und **🤝 Shared-Chat-Partnern**.
- **ℹ Stream-Infos** – Spiel, Titel, Zuschauer, Laufzeit und Sprache unter dem Video.
- **🎬 Clips** – per Knopfdruck erstellen; der Link landet direkt in der Zwischenablage.
- **Raid-Autofolgen** – wird ein Stream beendet, wartet die App auf das Raid-Ziel und folgt automatisch.

### 💬 Chat
- **Animierte Emotes** – Twitch, **BTTV** und **7TV** (WebP/GIF), auch im Emote-Picker.
- **GIFs, Cheermotes & Bits**, Badges und **Shared Chat** („↗ aus dem Chat von …“).
- **Verlauf beim Beitreten** – die letzten Nachrichten sind sofort da.
- **Hinweise im Chat** – Hype Train, Umfragen, Vorhersagen, Gift-Subs (inkl. Empfängerliste) und Kanalpunkte-Einlösungen.
- **Nutzerkarte** – Account-Alter, Follow-/Sub-Dauer, Rollen, bisherige Nachrichten, `@`-Erwähnung und **Profil direkt im StackBrowser**.
- **Verbindung hält** – der Chat verbindet sich nach Abbrüchen automatisch neu.

### 🛡️ Moderation
- Beim Überfahren einer Nachricht: **🗑 löschen**, **Timeout** (1 m / 10 m / 1 h) und **🔨 Bann** – mit „Aufheben“-Link danach.
- Ausgeführt über die offizielle Helix-API.

### ✉ Direktnachrichten
- **Whispers im eigenen Fenster** mit Tabs pro Unterhaltung, Ungelesen-Zähler und lokalem Verlauf.

### 🔑 Login & Komfort
- **Twitch-Anmeldung per Device-Code** direkt im StackBrowser-Fenster.
- **🔄 Automatische Login-Erneuerung** – Stream und Chat laufen weiter, wenn der Token abläuft.
- **⬇ Automatische Updates** – beim Start wird auf neue Versionen geprüft.
- **Tools laden sich selbst** – `streamlink` und `mpv` werden beim ersten Stream heruntergeladen.
- **🎁 Sub-Chance** *(optional, standardmäßig aus)* – geöffnete Streams laufen zusätzlich unsichtbar als Twitch-Seite mit, damit du bei verschenkten Subs mitgezählt werden kannst.

> Alle Funktionen im Detail: [docs/DETAILS.md](docs/DETAILS.md)

## 📦 Installation

1. Auf der Seite [**Releases**](https://github.com/SchneiderStack/StackBrowser/releases/latest) die Datei **`StackBrowser.exe`** herunterladen.
2. Starten – fertig. Es ist keine Installation und keine separate .NET-Runtime nötig.
3. **Mit Twitch anmelden** und den Code bestätigen.
4. Beim ersten Stream lädt die App `streamlink` und `mpv` einmalig herunter.

**Voraussetzungen**

| | |
|---|---|
| System | Windows 10 oder 11 (64 Bit) |
| WebView2 | Microsoft Edge WebView2 Runtime (unter Windows 11 vorinstalliert) |
| Internet | für Twitch und den einmaligen Tool-Download |

<details>
<summary>Tools lieber selbst bereitstellen?</summary>

`streamlink` und `mpv` werden auch gefunden, wenn sie im `PATH` liegen (`winget install streamlink`) oder portabel neben der EXE:

```text
tools\streamlink\bin\streamlink.exe
tools\mpv\mpv.exe
```
</details>

## 🎮 Bedienung in Kürze

| Aktion | So geht's |
|---|---|
| Stream öffnen | Channel-Namen eingeben und **▶ Stream starten**, oder in der Live-Liste anklicken |
| Mehrere Streams | **⊞ Multiview** (`Strg+M`) – Layout mit **▥ Raster / ◧ Fokus** wechseln |
| Chat ein-/ausblenden | **💬** in der Playerleiste oder `T` |
| Nutzerkarte | Auf einen Namen im Chat klicken |
| DMs | **✉ DMs** in der Kopfzeile |
| Neu anmelden | **🚪 Abmelden**, dann erneut anmelden |

## ⌨ Tastenkürzel

Übersicht im Programm mit `H` oder `F1`.

| Taste | Aktion | Taste | Aktion |
|---|---|---|---|
| `Leertaste` · `K` | Pause | `C` | Clip erstellen |
| `←` · `J` / `→` · `L` | 10 s zurück / vor | `T` | Chat ein-/ausblenden |
| `↑` / `↓` | Lautstärke ± 5 | `I` | Stream-Infos ein-/ausblenden |
| `M` | Stumm | `P` | Pop-out im Vordergrund |
| `F` · `Esc` | Vollbild / beenden | `R` | Player neu starten (Live) |
| `Strg+Tab` / `Strg+Shift+Tab` | Tab wechseln | `Strg+1` … `9` | Tab direkt wählen |
| `Strg+W` | Tab bzw. Fenster schließen | `Strg+L` | Channel-Feld |
| `Strg+M` | Multiview an/aus | | |

Im Chat-Eingabefeld wird normal getippt; mit `Esc` verlässt man es, danach gelten die Kürzel auch dort.

## ⚙️ Einstellungen & Daten

Einstellungen stehen in `%LOCALAPPDATA%\StackBrowser\settings.json` (die meisten werden über Buttons gesetzt):

| Schlüssel | Standard | Bedeutung |
|---|---|---|
| `PinPopouts` | `false` | Pop-out-Fenster immer im Vordergrund |
| `InfoBar` | `true` | Stream-Infos unter der Steuerleiste |
| `History` | `true` | Nachrichten-Verlauf beim Beitreten laden |
| `HistoryLimit` | `100` | Anzahl der geladenen Verlauf-Nachrichten (1–800) |
| `Multiview` / `MultiviewFocus` | `false` | Multiview aktiv / Fokus-Layout |
| `GiftPresence` | `false` | 🎁 Sub-Chance |
| `IvrBaseUrl` | `https://api.ivr.fi` | Dienst für die Follow-Dauer in der Nutzerkarte |

| Ort | Inhalt |
|---|---|
| `%LOCALAPPDATA%\StackBrowser` | Einstellungen, Web-Dateien, `tools` (streamlink/mpv), WebView2-Profil, `crash.log` |
| `%APPDATA%\twitchmin\auth.json` | Twitch-Login (inkl. Refresh-Token) |

Startparameter: `--logout` löscht den gespeicherten Login. Alternativ lassen sich `TWITCH_TOKEN` und `TWITCH_CLIENT_ID` als Umgebungsvariablen setzen.

## 🔒 Datenschutz & externe Dienste

Der Login-Token bleibt lokal auf deinem Rechner. Die App spricht mit diesen Diensten:

| Dienst | Wofür | Gesendet wird |
|---|---|---|
| Twitch (Helix, EventSub, IRC) | Login, Chat, Live-Liste, Moderation, DMs | dein Token laut Twitch-Regeln |
| 7TV · BetterTTV | Emotes | Channel-ID |
| `recent-messages.robotty.de` | Nachrichten-Verlauf beim Beitreten | Channel-Name (abschaltbar: `History`) |
| `api.ivr.fi` | Follow-Dauer in der Nutzerkarte (für Nicht-Mods) | Nutzername + Channel |
| GitHub | Update-Prüfung, Download von `streamlink` und `mpv` | – |

## 🔧 Selbst bauen

```powershell
git clone https://github.com/SchneiderStack/StackBrowser.git
cd StackBrowser

dotnet run                  # Debug-Build starten
dotnet publish -c Release   # einzelne EXE → bin\Release\net8.0-windows\win-x64\publish\
```

Benötigt wird das **.NET 8 SDK**. Release-Ablauf und Hilfe bei Problemen: [RELEASE.md](RELEASE.md).

<details>
<summary>Projektstruktur</summary>

| Datei / Ordner | Aufgabe |
|---|---|
| `MainWindow.xaml(.cs)` | Seitenleiste, Tabs, Multiview, Login, Token-Watcher |
| `StreamView.*` | ein Stream: Player, Chat, Moderation, Clips, Raid-Erkennung, Tastenkürzel |
| `Web/chat.html`, `Web/whispers.html` | Chat- und DM-Darstellung (HTML in WebView2) |
| `Services/Auth.cs`, `TokenManager.cs` | Anmeldung, Token-Erneuerung |
| `Services/TwitchClient.cs`, `EventSubWatcher.cs` | Twitch-API und EventSub |
| `Services/ChatClient.cs` | Chat (IRC über WebSocket) |
| `Services/Emotes.cs`, `Cheermotes.cs`, `BadgesAndTokens.cs` | Emotes, Cheermotes, Badges, Nachrichten-Aufbereitung |
| `Services/WhisperService.cs`, `WhisperWindow.cs` | Direktnachrichten |
| `Services/MpvPlayer.cs`, `MpvHost.cs` | eingebetteter Player |
| `ViewerPresence.cs`, `BrowserWindow.cs` | 🎁 Sub-Chance, Profil-/Anmeldefenster |
| `Services/Updater.cs`, `release.ps1` | automatische Updates, Release-Skript |
</details>

## 🙏 Danksagung

[streamlink](https://github.com/streamlink/streamlink) · [mpv](https://mpv.io) · [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) ·
[BetterTTV](https://betterttv.com) · [7TV](https://7tv.app) · [recent-messages](https://recent-messages.robotty.de) · [IVR](https://ivr.fi)

---

<sub>Inoffizielles Projekt – nicht mit Twitch Interactive, Inc. verbunden oder von ihr unterstützt. „Twitch“ ist eine Marke von Twitch Interactive, Inc.</sub>
