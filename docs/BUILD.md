# Programm selbst bauen (Windows, Linux, macOS)

Gebaut wird **auf dem jeweiligen System** (Windows-Programm unter Windows usw.).
Voraussetzung: Python 3.10+ mit Tk (Windows/macOS: python.org-Installer; Linux:
`sudo apt install python3-tk python3-venv`) und das Repository von GitHub.

**Ohne Bauen** geht es immer: `pip install -r requirements.txt` und `python main.py`.
Dann liegen Symbole, Blöcke und Vorlagen einfach im Repo-Ordner.

## Wie kommen Symbolbibliothek, Rahmen, Vorlagen mit?
KatieCAD sucht `symbols/`, `title_blocks/`, `report_templates/` und `docs/` relativ zum
Programm. PyInstaller packt diese Ordner mit der Option `--add-data` neben das Programm
(bei Windows/Linux in den Ordner `_internal`, bei macOS ins App-Paket). Die Build-Skripte
unten machen das bereits. Eigene Blöcke legst du weiter im Block-Browser/Projektordner ab.

## Lizenzen von Drittsoftware
`THIRD_PARTY_NOTICES.txt` (im Hauptordner) nennt die verwendete Fremdsoftware und ihre Lizenzen. Die Build-Skripte
(`build_windows.bat`, `build_unix.sh`, der GitHub-Workflow) rufen vor PyInstaller
`python tools/lizenzen_sammeln.py build/licenses` auf. Das Skript kopiert die Lizenzdateien der installierten
Pakete aus `requirements.txt` samt ihrer Abhängigkeiten (z. B. numpy, fonttools) und legt sie als Ordner `licenses/` neben
das Programm; `LICENSE` und `THIRD_PARTY_NOTICES.txt` kommen ebenfalls mit (`.deb`: unter `/usr/share/doc/katiecad/`).
Meldet das Skript „NOT INSTALLED“ oder „WITHOUT licence file“, vor dem Release klären. Ändert sich eine Abhängigkeit
(neue Bibliothek in `requirements.txt` oder ein anderes Lizenzmodell), `THIRD_PARTY_NOTICES.txt` ergänzen.

## Windows
0. `KatieCAD.ico` und `KatieCAD.png` müssen im Hauptordner des Repos liegen (ebenso `LICENSE`).
1. `installer\build_windows.bat` ausführen → `dist\KatieCAD\KatieCAD.exe`
2. Installer: Inno Setup installieren, `installer\KatieCAD.iss` öffnen, „Compile“
   (oder `iscc /DAppVersion=1.1.0 installer\KatieCAD.iss`) → `release\KatieCAD-1.1.0-Windows-Setup.exe`
   Das Skript nimmt den ganzen Ordner `dist\KatieCAD` mit, also auch alle Bibliotheken.
   Die Installer-Bilder (`installer\wizard_*.bmp`) entstehen aus `installer\KatieCAD_Setup_Banner.png` mit `python tools/make_installer_images.py` (nur nötig, wenn das Banner geändert wird).

## Linux
1. `sh installer/build_unix.sh` → `dist/KatieCAD/KatieCAD`
2. Als Paket (Debian/Ubuntu): `installer/build_deb.sh 1.1.0` → `release/KatieCAD-1.1.0-Linux-amd64.deb`,
   installieren mit `sudo apt install ./release/KatieCAD-1.1.0-Linux-amd64.deb`
   (legt das Programm nach `/opt/katiecad`, Startmenü-Eintrag und Befehl `katiecad`).
3. Als **AppImage** (eine einzelne Datei, ohne Ordner und ohne Installation): `installer/build_appimage.sh 1.2.2`
   → `release/KatieCAD-1.2.3-Linux-x86_64.AppImage` (lädt bei Bedarf `appimagetool` 1.9.0 (SHA-256-geprüft) mit curl, wget oder python3; braucht das Programm `file`, Debian/Ubuntu: `sudo apt install file`; läuft ohne FUSE).
   Starten: `chmod +x KatieCAD-*.AppImage && ./KatieCAD-*.AppImage`.
   Alternativ den Ordner `dist/KatieCAD` kopieren, er ist ohne Installation lauffähig.

## macOS
1. `sh installer/build_unix.sh` → `dist/KatieCAD.app`
2. Disk-Image: `mkdir dmg && cp -R dist/KatieCAD.app dmg/ && ln -s /Applications dmg/Applications && hdiutil create -volname KatieCAD -srcfolder dmg -ov -format UDZO KatieCAD-1.1.0-macOS.dmg`
   Beim ersten Start: Rechtsklick auf die App > Öffnen (nicht signiert).

## Prüfen
Nach dem Bauen das Programm starten und im Block-Browser nachsehen, ob „Symbole“
erscheint und unter Rahmen die Titelblock-Vorlagen auswählbar sind.

## Oberfläche: Kivy (Standard) oder Tk
Die Oberfläche läuft über Kivy (OpenGL); `kivy` steht in `requirements.txt`. Die
Build-Skripte binden mit `--additional-hooks-dir installer/hooks` die Kivy-Bibliotheken
(unter Windows SDL2, GLEW, ANGLE aus `kivy_deps`) ein. Fehlen sie, startet das Programm
automatisch mit der bisherigen Tk-Oberfläche. Tk lässt sich auch erzwingen:
`set KATIECAD_UI=tk` (Windows) bzw. `KATIECAD_UI=tk ./KatieCAD`.
Prüfen: Unter Windows hat das Programmfenster bei Kivy die Fensterklasse `SDL_app`.
