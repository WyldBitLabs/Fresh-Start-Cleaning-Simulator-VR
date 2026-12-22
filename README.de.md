# Fresh Start Cleaning Simulator VR

**Inoffizielle OpenXR-Mod** · Windows x64 · v0.1.7 · [English](README.md)

Du kannst eine trockene Wiese bewässern und dich dabei schon nach dem nächsten Müllberg umsehen. Die Düse folgt deiner rechten Hand unabhängig von der Blickrichtung. Mit dem rechten Trigger sprühst du Wasser, mit dem linken saugst du Müll auf.

**[Mod herunterladen](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/tag/v0.1.7)** · [Installation](#installation) · [Touch-Steuerung](#touch-steuerung) · [VR-Einstellungen](#vr-einstellungen)

| Wasserstrahl | Inventar oben | Inventar unten |
|:---:|:---:|:---:|
| [![Wasserstrahl im Tutorial](water.png)](water.png) | [![Freie Sicht auf die Düse](hud-top.png)](hud-top.png) | [![Ursprüngliche Position des Inventars](hud-bottom.png)](hud-bottom.png) |

*Die Bilder zeigen jeweils ein Auge aus Spieltests mit simulierter Kopfbewegung. Zum Vergrößern anklicken.*

## Getestete Kombination

- [Fresh Start Cleaning Simulator auf Steam](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/), Build `26044783`, Windows x64, Direct3D 11.
- Meta Quest 3, Touch-Controller und Virtual Desktop mit VDXR als aktiver OpenXR-Laufzeit.

Version **0.1.7** hält jedes Augenbildpaar mit der zugehörigen Kopfhaltung zusammen. Beim Test am Alpenbahnhof verschwand damit das stufenweise Nachziehen beim Kopfdrehen. Andere Headsets, Laufzeiten und Controllerbelegungen sind ungetestet. Das Werkzeug sitzt rechts. Die Mod zeigt keine zusätzlichen Hände oder Arme.

## Installation

Für eine Neuinstallation brauchst du die Steam-Version des Spiels und **zwei ZIP-Dateien**. Den Loader lädst du separat herunter.

1. Beende das Spiel. Klicke in Steam mit der rechten Maustaste auf den Spieltitel und wähle **Verwalten → Lokale Dateien durchsuchen**. Dort liegt `Fresh Start.exe`.
2. Lade [BepInEx 6 für Unity IL2CPP, Windows x64, Build 794](https://builds.bepinex.dev/projects/bepinex_be/794/BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.794%2B54792c7.zip) herunter. Entpacke den Inhalt neben `Fresh Start.exe`. Im selben Ordner müssen jetzt `winhttp.dll`, `BepInEx` und `dotnet` liegen. Starte das Spiel einmal bis ins Hauptmenü und beende es wieder. Beim ersten Start braucht der Loader Internet und eventuell einige Minuten Zeit.
3. Lade unter [Assets](https://github.com/WyldBitLabs/Fresh-Start-Cleaning-Simulator-VR/releases/tag/v0.1.7) die Datei **FreshStartVR-0.1.7-Windows-x64.zip** herunter. Die automatisch erzeugten „Source code“-Archive kannst du überspringen. Öffne im Mod-ZIP den Ordner `Spielordner` und kopiere den darin enthaltenen Ordner **BepInEx** ins Spielverzeichnis. Führe die Ordner zusammen.
4. Prüfe, ob `FreshStartVR.dll` und `OpenXR.dll` zusammen in `BepInEx/plugins/FreshStartVR/` liegen. Verbinde die Brille und beide Controller, starte das Spiel über Steam und lasse das Spielfenster im Vordergrund.

**Du nutzt schon BepInEx?** Sichere deine Plugins und prüfe die Loader-Version. Bei einer kompatiblen IL2CPP-x64-Installation kannst du Schritt 2 überspringen und nur den Ordner `FreshStartVR` nach `BepInEx/plugins/` kopieren.

> **Das Menü erscheint auf einer virtuellen Leinwand.** Zeige mit der rechten Hand auf die Auswahl und bestätige mit dem rechten Trigger. Sobald du die Figur steuerst, wechselt das Spiel zu stereoskopischem 3D. Pausen und Kamerafahrten erscheinen wieder auf der Leinwand.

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
| Nur der Monitor zeigt das Spiel | Prüfe die aktive OpenXR-Laufzeit und die Verbindung zur Brille. Drücke **F9** für einen neuen Versuch. Bei Grafikproblemen hilft eventuell die Steam-Startoption `-force-d3d11`. |
| Die Ansicht ist versetzt | Schau geradeaus und drücke beide Sticks gleichzeitig oder **F8**. |
| Das Bild steht auf dem Kopf | **F2** dreht den Menüinhalt vertikal um. **F3** spiegelt beide Augenbilder vertikal. |
| Das HUD verdeckt die Sicht | **F10** blendet das HUD ein oder aus. Halte **F4** für eine Vorschau des Monitorbilds. |

Bei Fehlern helfen Angaben zu Spielversion, Headset, Laufzeit, Level und den Schritten zum Nachstellen. Entferne persönliche Pfade aus Auszügen von `BepInEx/LogOutput.log`, bevor du sie teilst.

**Monitorbetrieb** — Mit **F9** schaltest du VR ein oder aus. Für den Start am Monitor setze bei geschlossenem Spiel in `BepInEx/config/at.local.freshstartvr.cfg` unter `[Start]` den Wert `Enabled = false`. Zum Entfernen der Mod verschiebe den Ordner `FreshStartVR` aus `BepInEx/plugins`. Behalte gemeinsam genutzte Loader-Dateien.

## Mitwirkende

[Fresh Start Cleaning Simulator](https://store.steampowered.com/app/1856030/Fresh_Start_Cleaning_Simulator/) stammt von Chicken Launcher. Die unabhängige Fan-Mod ist kostenlos. Das Spiel ist separat erhältlich.

[King-EJ](https://github.com/King-EJ) · [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) · [BepInEx](https://github.com/BepInEx/BepInEx) · [HarmonyX](https://github.com/BepInEx/HarmonyX)

Danke an Astien für die OpenXR-Brücke. Die Lizenz erlaubt die kostenlose, nicht kommerzielle Weitergabe mit beiliegender Lizenz. Die Bedingungen stehen in `OpenXR_bridge_LICENSE.txt` im Plugin-Ordner.
