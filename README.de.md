# Fresh Start Cleaning Simulator VR

**Inoffizielle OpenXR-Mod · 0.1.7 · Windows x64** · [English](README.md) · [Lizenzen und Quellen](THIRD_PARTY.md)

Bewässere mit der rechten Hand die trockene Wiese und schau dich dabei schon nach dem nächsten Müllberg um. Die Düse folgt dem Controller unabhängig von deiner Blickrichtung.

**[Komplettpaket herunterladen](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/download/v0.1.7-r2/FreshStartVR-0.1.7-Windows-x64-All-in-One.zip)** · [Installation](#installation) · [Touch-Steuerung](#touch-steuerung) · [VR-Einstellungen](#vr-einstellungen)

| Wasserstrahl | Inventar oben | Inventar unten |
|:---:|:---:|:---:|
| [![Wasserstrahl im Tutorial](water.png)](water.png) | [![Freie Sicht auf die Düse](hud-top.png)](hud-top.png) | [![Ursprüngliche Position des Inventars](hud-bottom.png)](hud-bottom.png) |

*Die Bilder zeigen jeweils ein Auge aus Spieltests mit simulierter Kopfbewegung. Zum Vergrößern anklicken.*

## Installation

Paketrevision 2 vereinfacht die Installation. Wenn 0.1.7 bereits funktioniert, kannst du sie weiterverwenden.

Du brauchst [Fresh Start Cleaning Simulator auf Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), eine funktionierende OpenXR-Laufzeit auf dem PC, deine VR-Brille und die Controller. **[FreshStartVR-0.1.7-Windows-x64-All-in-One.zip](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/download/v0.1.7-r2/FreshStartVR-0.1.7-Windows-x64-All-in-One.zip)** enthält die Mod, die OpenXR-Brücke, BepInEx 6 IL2CPP x64 (Build 794) und die zugehörige .NET-Laufzeit. Du verwendest deine vorhandene Spielinstallation. Die Steam-Startoptionen bleiben leer.

1. Schließe das Spiel. Klicke in Steam mit der rechten Maustaste auf den Titel und wähle **Verwalten → Lokale Dateien durchsuchen**. Suche `Fresh Start.exe`. Wenn du bereits Mods nutzt oder Windows Dateien ersetzen will, lies zuerst **Vorhandene Mods** weiter unten.
2. Entpacke **den gesamten Inhalt der ZIP direkt in diesen Ordner**. Wähle bei „Alle extrahieren“ als Ziel den Ordner mit der EXE. Neben `Fresh Start.exe` müssen jetzt `winhttp.dll`, `doorstop_config.ini`, `BepInEx` und `dotnet` liegen. Hat Windows einen zusätzlichen Ordner mit dem Namen der ZIP angelegt, verschiebe dessen Inhalt eine Ebene nach oben.
3. Verbinde die Brille mit dem PC, aktiviere deine OpenXR-Laufzeit und klicke in Steam auf **Spielen**. Lass das Spielfenster im Vordergrund. Schon beim ersten Start kannst du spielen.

**Beim ersten Start** brauchst du Internet und eventuell ein paar Minuten Geduld. BepInEx lädt fehlende Unity-Basisbibliotheken automatisch von `unity.bepinex.dev` nach `BepInEx/unity-libs` und erzeugt `BepInEx/interop` lokal. Warte, bis der Vorgang abgeschlossen ist. Nach einem Update kann er erneut nötig sein. Falls es hängt, prüfe die Internetverbindung und `BepInEx/LogOutput.log`. Den Loader musst du nicht separat herunterladen. In `FreshStartVR-Docs` liegen die Anleitungen, Lizenztexte und Quellen. Das Quellarchiv bleibt verpackt.

**Vorhandene Mods** — Sichere zuerst Loader-Dateien, Plugins und Einstellungen außerhalb des Spielordners. Wenn du bereits BepInEx 6 Unity IL2CPP **x64 Build 794** nutzt, behalte den Loader und deine Einstellungen. Verschiebe einen alten FreshStartVR-Plugin-Ordner aus dem Spiel und kopiere aus der ZIP nur `BepInEx/plugins/FreshStartVR/` an dieselbe Stelle im Spielordner. Lass `FreshStartVR.dll`, `OpenXR.dll` und beide Lizenztexte zusammen. Bewahre die ZIP mit den übrigen Hinweisen auf. Läuft diese Version schon bei dir, kannst du alles lassen, wie es ist. Bei einem anderen Loader, einer anderen Version oder einer unbekannten `winhttp.dll` bitte nichts mischen oder überschreiben. Entferne den bisherigen Loader vor einer Neuinstallation nach dessen Anleitung.

**Das Menü erscheint auf einer virtuellen Leinwand.** Zeige mit der rechten Hand auf einen Menüpunkt und drücke den rechten Trigger. Sobald du die Spielfigur steuerst, wechselt die Welt in Stereo-3D. In Pausen und bei Kamerafahrten erscheint wieder die Leinwand.

## Touch-Steuerung

| Eingabe | Funktion |
|---|---|
| Rechter Controller | Werkzeug ausrichten oder auf Menüpunkte zeigen |
| Rechter Trigger / linker Trigger halten | Wasser sprühen / saugen |
| Rechter Griff / linker Griff | Interagieren / Pause oder zurück |
| Linker Stick / hineindrücken | In Blickrichtung laufen / sprinten |
| Rechter Stick links oder rechts | Drehen |
| Rechter Stick hoch oder runter | Sprinkler oder automatischen Sauger platzieren, sofern verfügbar |
| Rechten Stick kurz drücken und loslassen | Fähigkeitenbaum öffnen oder schließen |
| **B** bei Aufforderung / **A** während der Kamerafahrt | Natur wiederherstellen / Kamerafahrt überspringen |
| **A** im Spiel | Springen |
| **X** / **Y** | Scannen / Aufgaben ein- oder ausblenden |
| Rechten Stick gedrückt halten und **Y** drücken | Tutorialhilfe ein- oder ausblenden |
| Beide Sticks gleichzeitig drücken | Ansicht zentrieren |

Zeige zum Scrollen auf die Liste und kippe den rechten Stick nach oben oder unten. Du kannst den Scrollbalken auch mit dem rechten Trigger ziehen. Falls das Spiel noch **N** oder **Leertaste** anzeigt, drücke **B** zum Wiederherstellen der Natur und anschließend **A** zum Überspringen der Kamerafahrt.

## VR-Einstellungen

Öffne **Settings → VR** neben „Sound“. Die Mod speichert Änderungen automatisch.

[![Drehart, Werkzeugwinkel und HUD-Position](vr-settings.png)](vr-settings.png)

- **Turning** — Wähle Snap Turn in Schritten von 5° bis 90° oder Smooth Turn mit 30°/s bis 360°/s.
- **Tool angle** — Zeigt die Düse zu hoch, tippe auf **Lower**. Jeder Klick senkt sie um 1°. Der Menüzeiger bleibt unverändert.
- **VR HUD** — **Top** verschiebt Inventar und Münzen nach oben und hält die Sicht auf das Werkzeug frei. **Bottom** bringt beides zurück nach unten.

## Fehlerbehebung

| Beobachtung | Lösung |
|---|---|
| Nur der Monitor zeigt das Spiel | Prüfe die aktive OpenXR-Laufzeit und die Verbindung zur Brille. Drücke **F9** für einen neuen Versuch. |
| Die Ansicht ist versetzt | Schau geradeaus und drücke beide Sticks gleichzeitig oder **F8**. |
| Das Bild steht auf dem Kopf | **F2** dreht den Menüinhalt vertikal um. **F3** spiegelt beide Augenbilder vertikal. |
| Das HUD verdeckt die Sicht | **F10** blendet das HUD ein oder aus. Halte **F4** für eine Vorschau des Monitorbilds. |

Bei Fehlern helfen Angaben zu Spielversion, Headset, Laufzeit, Level und den Schritten zum Nachstellen. Entferne persönliche Pfade aus Auszügen von `BepInEx/LogOutput.log`, bevor du sie teilst.

**Monitorbetrieb** — Mit **F9** schaltest du VR ein oder aus. Für den Start am Monitor setze bei geschlossenem Spiel in `BepInEx/config/at.local.freshstartvr.cfg` unter `[Start]` den Wert `Enabled = false`. Zum Entfernen der Mod verschiebe den Ordner `FreshStartVR` aus `BepInEx/plugins`. Behalte gemeinsam genutzte Loader-Dateien.

## Getestete Kombination

- [Fresh Start Cleaning Simulator auf Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), Build `26044783`, Windows x64, Direct3D 11.
- Meta Quest 3, Touch-Controller und Virtual Desktop mit VDXR als aktiver OpenXR-Laufzeit.

Version **0.1.7** hält jedes Augenbildpaar mit der zugehörigen Kopfhaltung zusammen. Beim Test am Alpenbahnhof verschwand damit das stufenweise Nachziehen beim Kopfdrehen. Andere Headsets, Laufzeiten und Controllerbelegungen sind ungetestet. Das Werkzeug sitzt rechts. Die Mod zeigt keine zusätzlichen Hände oder Arme.

## Mitwirkende

[Fresh Start Cleaning Simulator](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/) stammt von Chicken Launcher. Die unabhängige Fan-Mod ist kostenlos. Das Spiel ist separat erhältlich.

[King-EJ](https://github.com/King-EJ) · [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) · [BepInEx](https://github.com/BepInEx/BepInEx) · [HarmonyX](https://github.com/BepInEx/HarmonyX)

Danke an Astien für die OpenXR-Brücke. Die Lizenz erlaubt die kostenlose, nicht kommerzielle Weitergabe mit beiliegender Lizenz. Die Bedingungen stehen in `OpenXR_bridge_LICENSE.txt` im Plugin-Ordner.

Das Paket enthält BepInEx und UnityDoorstop (LGPL 2.1) sowie Il2CppInterop (LGPL 3.0) als eigenständige Bibliotheken. Die [Lizenzübersicht](THIRD_PARTY.md) erklärt, wo du die Texte und den zugehörigen Quellcode findest.
