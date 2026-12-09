# Laptop-Auslastung

Notizen zu einer Untersuchung, warum der Laptop (Windows 11, Build 26300) am 09.12.2026 träge reagierte.

## Ergebnis

- **Hauptursache: Windows Explorer (`explorer.exe`) hing in einer Schleife.** Ein einzelner Thread lief dauerhaft bei 107–125 % eines CPU-Kerns und hatte rund 17 Minuten reine CPU-Zeit verbraucht. Weil Explorer Taskleiste, Startmenü und Dateifenster zeichnet, wirkte alles verzögert, obwohl die Gesamtauslastung nur bei 16–46 % lag.
- Die Ereignisprotokolle enthielten keine Absturz- oder Hängeeinträge für Explorer. Das passt zu einer Endlosschleife statt eines Absturzes.
- **Nebenbefund:** Opera belegte mit 39 Prozessen etwa 6,5 GB RAM.

## Lösung

Explorer neu starten (Task-Manager → „Windows-Explorer“ → Neu starten).

Achtung: Eine laufende Komprimierung mit der in Windows eingebauten ZIP-Funktion läuft in `explorer.exe` und bricht dabei ab. Sie muss neu gestartet werden, und eine halb geschriebene .zip-Datei sollte gelöscht werden. Eigenständige Programme wie 7-Zip, WinRAR oder NanaZip sind davon nicht betroffen.

## Status

Erledigt: Der Laptop wurde anschließend auf Nobara Linux umgestellt.
