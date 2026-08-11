# Tdarr Intel-QSV-HEVC/MKV-Flow

[English documentation](README.md)

Importierbare Backups nativer Tdarr-Flows für eine SDR-Mediathek. Das Projekt ist für Plex, Emby und Jellyfin auf Unraid mit Intel Xeon E-2146G / UHD P630 und Tdarr 2.85.01 ausgelegt.

## Produktiv-Flow

[`tdarr-final-sdr-hevc-mkv-de-en-flow.json`](tdarr-final-sdr-hevc-mkv-de-en-flow.json) ist der kombinierte Produktiv-Flow und wird in Tdarr importiert.

### Verarbeitungsregeln

- **HDR und Dolby Vision:** werden nie angefasst – weder remuxt, bereinigt noch neu encodiert.
- **Auflösung:** Nur SDR bis einschließlich 1080p ist zulässig. Alles darüber bleibt unverändert.
- **Bereits HEVC:** wird kopiert; Dateien außerhalb von MKV werden nach MKV remuxt.
- **H.264:** unter 1080p sowie 1080p unter 6 Mbit/s werden nur kopiert/remuxt; 1080p ab 6 Mbit/s wird mit Intel Quick Sync zu HEVC Main10 encodiert.
- **Video-Encoding:** ausschließlich QSV, niemals CPU-Fallback; Qualität 20, Preset `medium`, `-tune film -look_ahead 1`, 10-Bit-SDR-Ausgabe.
- **Container:** MKV.
- **Audio:** explizit als Deutsch (`deu`, `ger`, `de`) und Englisch (`eng`, `en`) markierte Tonspuren bleiben. Explizit anderssprachige Tonspuren werden entfernt. Nicht getaggte Tonspuren bleiben vorsichtshalber erhalten. Deutsch wird nach vorne sortiert und – falls vorhanden – als Standard gesetzt.
- **Untertitel:** Alle Untertitel bleiben erhalten. Eine sichere Datei mit ausschließlich `mov_text` wird zu eingebettetem SRT. Bilduntertitel wie PGS/VobSub werden kopiert und nie eingebrannt. Dateien mit einer Mischung aus `mov_text` und Bilduntertiteln werden unverändert übersprungen, damit keine Spur unsicher konvertiert wird.
- **Bereinigung:** Datenstreams und eingebettete Bild-/Cover-Streams werden entfernt.
- **Sicherheit:** Die Dauer muss 95–102 % und die Dateigröße 15–105 % der Quelle betragen. Bei einem fehlgeschlagenen Check behält Tdarr mit dem nativen **Fail Flow** das Original und meldet einen Fehler. Nur nach Erfolg wird die Quelldatei ersetzt.

## Weitere Flows

- [`tdarr-qsv-sdr-test-flow.json`](tdarr-qsv-sdr-test-flow.json): früherer Test-Flow für Video/MKV.
- [`tdarr-audio-de-en-default-flow.json`](tdarr-audio-de-en-default-flow.json): früherer eigenständiger Test-Flow für die Audio-Policy.

Für den normalen Betrieb ist der kombinierte finale Flow vorgesehen.

## Voraussetzungen

- Unraid 7.3.1 oder kompatible Version
- Tdarr 2.85.01 oder kompatible neuere Version
- Für den Tdarr-Node erreichbare Intel-iGPU und ein GPU-Worker mit QSV-Auswahl
- Ein **mapped** Tdarr-Node für den sicheren Ersatz am Originalpfad
- verfügbare native Community-Flow-Plugins, insbesondere `checkHdr` und `failFlow`

## Betriebshinweise

- In der Tdarr-Library unter **Ignore terms in folder/filename path** mindestens `.@__thumb` eintragen, damit QNAP-Vorschaudateien ignoriert werden. Weitere ausgeschlossene Serienordner als kommagetrennte Pfadteile ergänzen, z. B. `/Beispielserie (2020)/`.
- Für diese Library keinen Legacy-Plugin-Stack konfigurieren: Das Projekt nutzt ausschließlich Flows.
- Dieses Repository schließt Medien- und Vergleichsdateien bewusst aus. Bis zum erfolgreichen Rollout immer Backups behalten.

## Getestetes Verhalten

Getestet wurden H.264- und HEVC-Quellen, M4V/MP4/MKV-Remuxing, Audiobereinigung, `mov_text` zu eingebettetem SRT, Erhalt von PGS, Überspringen von HDR/Dolby Vision, Schutz bei fehlerhaftem Output und erfolgreicher Ersatz am Originalpfad. Qualität 20 wurde nach einem Q20/Q21-Vergleich gewählt: Q20 bot einen kleinen messbaren Qualitätsvorteil bei moderat größerer Zieldatei.

## Nutzung

Nutzung auf eigene Verantwortung. Zuerst mit Kopien testen, Backups behalten und nach Änderungen oder Tdarr-Updates die Tdarr-Reports kontrollieren.
