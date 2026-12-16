# PULSAR 16 Store

Dieses Repository ist der kostenlose Community-Disk-Store für **PULSAR 16**.

## So funktioniert es

1. Alle veröffentlichten Disketten liegen als JSON-Dateien im Ordner `disks/*.pulsar.json`.
2. `catalog.json` enthält den Index, den PULSAR 16 automatisch über GitHub Raw / jsDelivr lädt.
3. Wenn jemand in PULSAR 16 auf **Submit a Disk -> Submit via GitHub Issue** klickt, öffnet sich hier ein vorausgefülltes Issue.
4. Die GitHub Action (`.github/workflows/publish-disk.yml`) prüft das JSON automatisch, speichert `disks/<id>.pulsar.json`, aktualisiert `catalog.json` und schließt das Issue.

## Einmaliges Setup in GitHub

- Stelle sicher, dass unter **Settings -> Actions -> General -> Workflow permissions** die Option **Read and write permissions** aktiviert ist.
