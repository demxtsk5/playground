# 🐳 Homelab Docker Stacks (GitOps)

Dieses Repository verwaltet die Docker-Compose-Konfigurationen für meinen Raspberry Pi. Änderungen werden über **GitHub Actions**, **Caddy** und **Portainer** vollautomatisch und gezielt ausgerollt.

---

## ⚙️ Wie das automatische Deployment funktioniert

Damit bei einer kleinen Änderung an einem Container nicht alle anderen Dienste (wie z. B. Pi-hole) unnötig neu gestartet werden, läuft jedes Update in **4 Schritten** ab:

1. **Änderung pushen:** Eine `docker-compose.yml` in einem der Unterordner (z. B. `uptime-kuma/`) wird bearbeitet und auf den `main`-Branch gepusht.
2. **Pfad-Prüfung (GitHub Actions):** Der Workflow `.github/workflows/deploy.yml` prüft automatisch, in welchem Unterordner Dateien verändert wurden. Alle unveränderten Ordner werden übersprungen.
3. **Sicherer Tunnel (DuckDNS & Caddy):** GitHub ruft ausschließlich den Webhook des geänderten Dienstes über `https://duckdns.org...` auf. Der Reverse-Proxy **Caddy** blockiert jeden anderen Zugriff aus dem Internet (HTTP 403) und leitet nur gültige Webhook-Anfragen intern an Portainer weiter.
4. **Neustart (Portainer):** Portainer zieht bei Bedarf das aktualisierte Docker-Image und startet **nur diesen einen Stack** neu.

---

## 📁 Enthaltenen Dienste & Secrets

Jeder Stack hat seinen eigenen Ordner und ein eigenes **Repository Secret** unter *Settings → Secrets and variables → Actions*:

| Ordner / Stack | Beschreibung | Hinterlegtes GitHub Secret |
| :--- | :--- | :--- |
| `autoheal/` | Überwacht Container und startet fehlerhafte automatisch neu | `WEBHOOK_AUTOHEAL` |
| `beszel/` | Ressourcen-Monitoring (CPU, RAM, Temperatur) | `WEBHOOK_BESZEL` |
| `dozzle/` | Live-Log-Viewer für Docker-Container im Browser | `WEBHOOK_DOZZLE` |
| `pihole/` | Netzwerkweiter Werbeblocker & lokaler DNS-Server | `WEBHOOK_PIHOLE` |
| `searxng/` | Datenschutzfreundliche Metasuchmaschine | `WEBHOOK_SEARXNG` |
| `uptime-kuma/` | Status-Überwachung & Benachrichtigungen für Dienste | `WEBHOOK_UPTIME_KUMA` |

---

## ➕ Neuen Dienst (Stack) hinzufügen

Wenn ein neuer Container dazukommt, sind genau **4 Handgriffe** nötig:

1. **Ordner anlegen:** Neuen Ordner im Repo erstellen (z. B. `neuer-dienst/`) und die `docker-compose.yml` dort ablegen.
2. **Stack in Portainer erstellen:** In Portainer unter *Stacks → Add stack* die Option **Repository** wählen, den Pfad `neuer-dienst/docker-compose.yml` angeben und **GitOps updates (Webhook)** aktivieren.
3. **Secret speichern:** Die von Portainer erzeugte Webhook-URL kopieren (Domain ggf. auf `https://duckdns.org...` anpassen) und in GitHub unter *Settings → Secrets and variables → Actions* als `WEBHOOK_NEUER_DIENST` speichern.
4. **Workflow erweitern:** In der Datei `.github/workflows/deploy.yml` den neuen Ordnernamen unter `outputs:`, `filters:` sowie als eigenen `deploy-neuer-dienst:`-Block ergänzen.

---

## 🛠️ Nützliche Wartungs-Befehle (Raspberry Pi)

* **Alle Webhook-URLs aus Portainer per Terminal auslesen:**
  ```bash
  TOKEN=\$(curl -s -k -X POST "https://portainer.lan" -H "Content-Type: application/json" -d '{"Username":"DEIN_USER","Password":"DEIN_PASSWORT"}' | grep -o '"jwt":"[^"]*' | cut -d'"' -f4)
  curl -s -k -H "Authorization: Bearer \$TOKEN" "https://portainer.lan" | python3 -c "import sys, json; [print(f\"{s['Name']}: https://duckdns.org{s['Webhook']}\") for s in json.load(sys.stdin) if s.get('Webhook')]"
  ```
* **Caddy-Logs auf eingehende Webhooks prüfen:**
  ```bash
  docker logs --tail 20 caddy
  ```
