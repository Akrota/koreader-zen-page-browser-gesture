<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Zen-Seitenbrowser per Geste für KOReader

**Den ZenOS-Seitenbrowser mit einer beliebigen Geste öffnen.**<br>
Nur mit ZenOS sinnvoll.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-zen-page-browser-gesture?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-zen-page-browser-gesture/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-zen-page-browser-gesture/releases/latest/download/zenbrowsergesture.koplugin.zip"><img src="docs/download-de.svg" height="46" alt="ZIP herunterladen"></a>

[**Installieren**](#installieren) · [**Einrichtung**](#einrichten) · [**Problem melden**](../../issues) · [**English**](README.md)

</div>

---

## Was es macht

ZenOS öffnet seinen Seitenbrowser (die Übersicht mit Seitenvorschau, Schieberegler und Ansicht-Umschalter) nur über „Wischen nach oben“. Schaltet man das in ZenOS aus, damit Wischen nach oben wieder KOReaders unteres Menü öffnet, kommt man nicht mehr an den Seitenbrowser heran. Dieses Plugin fügt dafür eine Gesten-Aktion hinzu, die du auf eine beliebige Geste legen kannst.

## Installieren

1. [**ZIP herunterladen**](https://github.com/Akrota/koreader-zen-page-browser-gesture/releases/latest/download/zenbrowsergesture.koplugin.zip) und entpacken. Ältere Versionen stehen unter [Releases](../../releases).
2. Den Ordner **`zenbrowsergesture.koplugin`** in KOReaders `plugins`-Ordner kopieren. Auf dem Kobo ist das `.adds/koreader/plugins/`.
3. KOReader neu starten.

## Einrichten

1. In ZenOS (Einstellungen → Lesemodus) „Zen-Seitenbrowser“ aus- und „Wischen von unten aktivieren“ einschalten. Dann öffnet Wischen nach oben wieder KOReaders unteres Menü.
2. Ein Buch oder einen Comic öffnen, dann: oberes Menü → Zahnrad → Tippen und Gesten → Gestenverwaltung. Eine Geste wählen und bei den Aktionen für den Lesemodus **„Zen-Seitenbrowser“** auswählen.

Die Aktion funktioniert nur beim Lesen, nicht in der Bibliothek.

<details>
<summary><b>Wie es funktioniert</b></summary>

Das Plugin ruft ZenOS' eigene Funktion zum Öffnen des Seitenbrowsers auf. ZenOS-Einstellungen werden nicht verändert. Ändert ZenOS in einem Update diese interne Funktion, meldet die Geste „Zen-Seitenbrowser wurde nicht gefunden“, statt abzustürzen. Dann bitte ein [Issue](../../issues) anlegen.

ZenOS ist ein eigenständiges Projekt. Dieses Plugin gehört nicht dazu.

</details>

## Weitere KOReader-Plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh gegen Ghosting, dunkle Ränder und Uhr für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tonwertkurve für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-für-Panel-Ansicht (Fork von JorgeTheFox)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Doppelseiten mit Erkennung (Fork von KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Comics, PDF und EPUB auf dem Gerät in CBZ umwandeln</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic-Ordner zu Reihen mit Bandnummern</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive als Cloud-Bibliothek</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoilerfreier KI-Rückblick auf Bücher</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Gitarren-Tabs und Chords für E-Ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>WLAN anlassen, solange das Gerät lädt</td></tr>
</table>

## Getestet auf

Kobo Libra Colour mit KOReader 2026.07.1 und ZenOS.

## Wer das gemacht hat

Der Code wurde vollständig von **Claude** geschrieben, einer KI von Anthropic (in Claude Code). Der Inhaber dieses Projekts hatte die Idee, hat das Plugin auf dem Kobo getestet und Rückmeldungen gegeben, aber keinen Code geschrieben.

Es gibt keine Garantie und keinen festen Support. Fehlermeldungen sind als [Issue](../../issues) willkommen. Bitte die `crash.log` aus dem KOReader-Ordner anhängen.

## Lizenz

[MIT](LICENSE)
