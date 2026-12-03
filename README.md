<div align="center">

# 🎵 hAI.Musike

**Dein Musik-Player für YouTube Music – self-hosted im `highfishNetwork`** 🐟

[![Build](https://github.com/jbkunama1/hAI.Musike/actions/workflows/build.yml/badge.svg)](https://github.com/jbkunama1/hAI.Musike/actions/workflows/build.yml)
[![GHCR](https://img.shields.io/badge/ghcr.io-hai.musike-2496ED?logo=docker&logoColor=white)](https://github.com/jbkunama1/hAI.Musike/pkgs/container/hai.musike)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-Stack-13BEF9?logo=portainer&logoColor=white)
![Arch](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-success)
![Daily](https://img.shields.io/badge/build-t%C3%A4glich%2003%3A30%20UTC-orange)
![Netzwerk](https://img.shields.io/badge/network-highfishNetwork-0b7285)
![Upstream](https://img.shields.io/badge/upstream-Ernani1234%2Fmusike-black?logo=github)
![License](https://img.shields.io/badge/upstream%20license-MIT-yellow)

[🚀 Quick Start](#-quick-start) · [🔄 Updates](#-updates) · [💾 Daten & Backup](#-daten--backup) · [🛠️ Troubleshooting](#️-troubleshooting) · [🌐 Projektseite](index.html)

</div>

---

## ✨ Was ist das?

[Musike](https://github.com/Ernani1234/musike) ist ein Musik-Player für YouTube Music mit Web-Oberfläche (PWA), Audio- und Videomodus, Playlists, Favoriten und Verlauf. Dieses Repository liefert den **fertigen Docker-/Portainer-Stack** dazu: täglich frisch gebaut, in dein Docker-Netz `highfishNetwork` eingehängt und sofort startklar.

| | Feature |
|---|---|
| 🐳 | Multi-Arch-Image für **amd64** und **arm64** (z. B. Raspberry Pi / DietPi) |
| 🔁 | **Täglicher Neubau** mit aktuellem Upstream-Code (GitHub Actions → GHCR) |
| 🌐 | Externes Netzwerk **`highfishNetwork`**, Reverse-Proxy-Ziel `hai-musike:4180` |
| 💾 | Persistente Volumes für Bibliothek (`/data`) und Videocache (`/cache`) |
| ❤️‍🩹 | Healthcheck auf `/api/health` und rotierende Logs |
| 🏷️ | Watchtower-Opt-in-Label für optionale Auto-Updates |

## 🧩 Architektur

```mermaid
flowchart LR
  U["📱 Browser / PWA"] -->|HTTPS| RP["🛡️ Reverse Proxy"]
  RP -->|highfishNetwork| M["🎵 hai-musike :4180"]
  M --> D[("💾 musike-data /data")]
  M --> C[("🗂️ musike-cache /cache")]
  M -->|yt-dlp + FFmpeg| YT["▶️ YouTube"]
  GH["🐙 GitHub Actions\n03:30 UTC"] -->|build + push| GHCR["📦 ghcr.io/jbkunama1/hai.musike"]
  UP["🔧 Ernani1234/musike"] -->|Source| GH
  GHCR -->|docker compose pull| M
```

## 🚀 Quick Start

### 🧱 Portainer

1. ✅ Ersten erfolgreichen Workflow unter [Actions](https://github.com/jbkunama1/hAI.Musike/actions) abwarten.
2. 🔓 GHCR-Paket auf **Public** stellen oder in Portainer GHCR-Zugangsdaten hinterlegen.
3. 🌐 Netzwerk `highfishNetwork` muss auf dem Endpunkt existieren.
4. 📦 Stack `hai-musike` aus diesem Repository oder per Copy & Paste von `docker-compose.yml` anlegen.
5. ⚙️ Optional `MUSIKE_PORT` setzen, falls `4180` belegt ist.
6. 🎉 Deployen und `http://SERVER-IP:4180` öffnen.

### 💻 CLI

```bash
git clone https://github.com/jbkunama1/hAI.Musike.git
cd hAI.Musike
docker network inspect highfishNetwork || docker network create highfishNetwork
docker compose up -d
```

> 🔐 **Sicherheit:** Musike hat keine eigene Anmeldung. Stell es hinter einen HTTPS-Reverse-Proxy mit Zugriffsschutz oder ein VPN und nicht ungeschützt ins Internet. Für reinen Proxy-Betrieb kannst du das `ports`-Mapping entfernen.

## 🔄 Updates

| Was | Wann |
|---|---|
| 🏗️ Image-Build | täglich 03:30 UTC (04:30 MEZ / 05:30 MESZ), bei Workflow-Änderung, manuell per *Run workflow* |
| 🏷️ Tags | `latest`, `upstream-<SHA>`, `build-<YYYYMMDD>-<Lauf>` |
| ▶️ Container-Update | **manuell** oder optional per Watchtower |

```bash
docker compose pull
docker compose up -d
docker compose ps
```

🐙 **Watchtower (optional):** Der Container trägt das Label `com.centurylabs.watchtower.enable=true`. Es wirkt nur, wenn dein Watchtower mit `WATCHTOWER_LABEL_ENABLE=true` läuft. Plane den Lauf nach dem Build, z. B. 06:00 Uhr.

> ⚠️ Der Build folgt bewusst dem aktuellen Upstream-Stand und ist kein getesteter Release-Kanal. Für einen festen Stand nimm einen `build-…`-Tag oder einen Image-Digest.

## 💾 Daten & Backup

| Volume | Pfad | Inhalt |
|---|---|---|
| `musike-data` | `/data` | 📚 Bibliothek, Playlists, Favoriten, Verlauf |
| `musike-cache` | `/cache` | 🎬 Videocache (Standard max. 2048 MB) |

- 📤 Vor Updates in Musike unter **Settings → Your data → Export** sichern.
- 🗄️ Für Dateisicherungen Container stoppen und das Volume kopieren.
- 🚫 `docker compose down -v` löscht die Volumes und ist kein Update-Befehl.

## ⚙️ Konfiguration

| Variable | Wert | Zweck |
|---|---|---|
| `MUSIKE_PORT` | `4180` | Host-Port |
| `MUSIKE_LOCATION` | `DE` | Region für YouTube-Music-Ergebnisse |
| `MUSIKE_CACHE_MAX_MB` | `2048` | Limit des Videocaches |
| `TZ` | `Europe/Berlin` | Zeitzone |
| `YTDLP_EXTRA_ARGS` | *(optional)* | z. B. `--cookies /data/cookies.txt` bei Bot-Check |

🇩🇪 Die Region `DE` ändert nur die Ergebnisse. Die Oberfläche bleibt in den von Upstream unterstützten Sprachen.

## 🛠️ Troubleshooting

| Symptom | Lösung |
|---|---|
| `network highfishNetwork declared as external, but could not be found` | Netzwerk auf genau diesem Docker-Endpunkt anlegen oder prüfen |
| `denied` beim Pull | Build abwarten, Paketname prüfen, Paket öffentlich stellen oder Registry-Login setzen |
| Wiedergabe bricht ab | In Musike unter *Settings* yt-dlp aktualisieren oder frisches Image ziehen |
| „Sign in to confirm you're not a bot“ | Heim-IP nutzen, VPN aus, ggf. Cookies per `YTDLP_EXTRA_ARGS` |
| Container `unhealthy` | `docker compose logs --tail=100 musike` prüfen |

> 🏠 YouTube blockiert Rechenzentrums-IPs häufig. Ein Heimserver mit privater IP funktioniert in der Regel besser als ein VPS.

## 🗂️ Repository

```text
hAI.Musike/
├─ 📄 docker-compose.yml        Portainer-Stack
├─ 🏗️ .github/workflows/build.yml  täglicher GHCR-Build
├─ 🌐 index.html                Projektseite (keine Player-Oberfläche)
└─ 📘 README.md
```

## 🙏 Credits & Rechte

Musike stammt von [Ernani1234](https://github.com/Ernani1234/musike) und steht laut Upstream unter MIT-Lizenz. Dieses Repository enthält nur die Deployment-Konfiguration. Beachte die [rechtlichen Hinweise](https://github.com/Ernani1234/musike#legal-notice) des Upstreams und die Nutzungsbedingungen der Inhaltsanbieter.

<div align="center">

🐟 Gebaut mit Liebe von **highfishAI** · Karlsruhe

</div>
