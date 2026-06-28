# Arbeitsblatt 2 – Installation der lokalen KI-Umgebung

**Gruppe:** Burak, Calvin und Jonas **Domäne:** http://localhost:3000/

> **Ziel:** Ihr habt Docker, Ollama und Open WebUI eingerichtet und das Modell
> `gemma3:1b` läuft.
> **Hintergrund:** `docs/03_installation.md` · Bei Fehlern: `docs/05_troubleshooting.md`

---

## Architektur – was läuft wo?

Trage ein, wo welche Komponente läuft (im Container / direkt auf dem PC):

| Komponente | läuft … | Port |
|------------|---------|------|
| Open WebUI | open-webu| 3000:8080 |
| Ollama | ollama  | 11434 |
| gemma3:1b | (im Modell-Speicher von Ollama) | – |

---

## Checkliste Installation

Hake ab, sobald ein Schritt erledigt und geprüft ist.

- [x] **Docker Desktop** läuft (`docker --version` zeigt eine Version)
- [x] **Ollama installiert** (`ollama --version`)
- [x] **Umgebungsvariable** `OLLAMA_HOST = 0.0.0.0` gesetzt
- [x] **Modell geladen** (`ollama pull gemma3:1b`)
- [x] **Compose-Datei** im Projektordner
- [x] **Container gestartet** (`docker compose up -d`)
- [x] **WebUI erreichbar** unter `http://localhost:3000`
- [x] **Account angelegt** (lokal)
- [x] **Modell `gemma3:1b`** in der Auswahl sichtbar
- [x] **Erste Antwort** erhalten

---

## Prüf-Befehle (Ergebnis notieren)

**Ollama läuft?**
```bash
curl http://localhost:11434
```
Ollama is running
**Welche Modelle sind installiert?**
```bash
curl http://localhost:11434/api/tags
```
Gefundene Modelle: "gemma3:1b"

---

## Fehler-Protokoll

Notiert **jedes** Problem und wie ihr es gelöst habt – das ist später Teil eurer
Dokumentation und hilft anderen Gruppen!

| Problem | Lösung | gelöst? |
|---------|--------|---------|
| | | ☐ |
| | | ☐ |
| | | ☐ |

> **Tipp:** Die drei häufigsten Fehler sind: (1) WebUI findet kein Modell →
> `host.docker.internal` statt `localhost`; (2) `OLLAMA_HOST` nicht gesetzt;
> (3) Firewall blockiert Port 11434. Alle Lösungen in `docs/05_troubleshooting.md`.

---

✅ **Geschafft, wenn:** Das Modell `gemma3:1b` in Open WebUI antwortet und euer
Fehler-Protokoll ausgefüllt ist.
