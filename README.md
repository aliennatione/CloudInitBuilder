# 🚀 Self-Hosted Cloud-Init Builder per VPS

Questo repository contiene la documentazione web statica e i template per generare un file `user-data.yaml` compatibile con **cloud-init**. Questo file è progettato per essere utilizzato durante il provisioning di un **VPS Debian 13** (es. su Hetzner Cloud) al fine di automatizzare l'installazione e la configurazione di un'infrastruttura di servizi self-hosted basata su **Docker Compose** e **Traefik**.

### ✨ Overview del Progetto

L'obiettivo è fornire un modo rapido e riproducibile per lanciare un set di servizi containerizzati (Coolify, n8n, Freqtrade, ecc.) con un reverse proxy (Traefik) e una gestione automatica dei certificati SSL (Let's Encrypt), utilizzando un dominio **DuckDNS**.

### 🌟 Caratteristiche Principali

Lo script `cloud-init` generato automaticamente esegue le seguenti operazioni:

*   Installa **Docker** e **Docker Compose** su Debian 13.
*   Configura **Traefik** come reverse-proxy con certificati **Let's Encrypt** automatici.
*   Definisce una rete Docker (`traefik-net`) e monta i volumi persistenti necessari.
*   Lancia uno stack di servizi essenziali e opzionali:
    *   **Coolify:** Piattaforma di hosting e deployment.
    *   **SemaphoreUI:** Interfaccia utente per Ansible.
    *   **Freqtrade:** Bot di trading (per gli appassionati di crypto).
    *   **n8n:** Strumento di automazione workflow (simil Zapier).
    *   **FOSSBilling:** Sistema di fatturazione e gestione clienti.
    *   **Codium-Server:** Editor di codice in-browser per la gestione delle configurazioni.
    *   **Keycloak (Opzionale):** Sistema di Single Sign-On (SSO) e Identity Management.
*   Applica un **hardening** di base (aggiornamento, ufw, disabilita login root SSH).

### 📋 Prerequisiti

1.  **Dominio DuckDNS Funzionante:** Devi aver registrato un dominio (es. `miodominio.duckdns.org`) e configurato il token di aggiornamento per puntare all'IP del tuo VPS.
2.  **VPS (Virtual Private Server):** Una macchina virtuale con sistema operativo **Debian 13** (o compatibile, es. Debian 12) che supporti l'inizializzazione tramite `cloud-init`.
3.  **Client Git:** Per clonare questo repository.

### 💡 Guida d'Uso

1.  **Clonare il Repository:**
    ```bash
    git clone [https://github.com/tuo-utente/tuo-repo.git](https://github.com/tuo-utente/tuo-repo.git) # Sostituisci con l'URL del tuo repository
    cd tuo-repo
    ```
2.  **Accedere alla Documentazione:** Apri la pagina principale nel tuo browser.
    ```bash
    # Se hai un server web locale (consigliato per test e per evitare restrizioni del browser su file://):
    python3 -m http.server 8000
    # Quindi apri http://localhost:8000/docs/index.html nel tuo browser.

    # Altrimenti, apri direttamente il file (potrebbe avere limitazioni di sicurezza del browser per i file locali):
    firefox docs/index.html
    ```
3.  **Compilare il Form:** Naviga alla pagina "Configura il tuo VPS" (`docs/config-form.html`) e inserisci tutti i parametri richiesti (dominio, email, hostnames, volumi, ecc.). I dati vengono salvati localmente nel tuo browser.
4.  **Generare il `user-data.yaml`:** Vai alla pagina "Genera cloud-init" (`docs/generate.html`), verifica l'output e clicca sul bottone per scaricare il file.
5.  **Provisioning del VPS:** Al momento del deploy del tuo nuovo VPS (es. su Hetzner Cloud), fornisci il file `user-data.yaml` scaricato nella sezione dedicata a `cloud-init`.
6.  **Avvio Automatico:** Il VPS si avvierà, eseguirà lo script `cloud-init` che installerà Docker e lancerà lo stack di servizi. Controlla `/var/log/cloud-init.log` sul VPS per la tracciabilità.

### 📂 Struttura Volumi e Naming

Tutti i dati persistenti dei servizi verranno salvati in volumi locali sul VPS, sotto la directory base `/srv/volumes/`.

| Servizio | Percorso Locale sul VPS | Uso |
| :--- | :--- | :--- |
| **Condiviso** | `/srv/volumes/shared` | Dati e configurazioni comuni, accessibile da Codium-Server. |
| **Coolify** | `/srv/volumes/coolify` | Dati persistenti di Coolify. |
| **SemaphoreUI** | `/srv/volumes/semaphoreui` | Dati persistenti di SemaphoreUI. |
| **Freqtrade** | `/srv/volumes/freqtrade` | Dati e configurazioni di Freqtrade (es. strategie). |
| **n8n** | `/srv/volumes/n8n` | Database e configurazioni di n8n. |
| **FOSSBilling** | `/srv/volumes/fossbilling` | Dati e database di FOSSBilling. |
| **Keycloak** | `/srv/volumes/keycloak` | Database e configurazioni di Keycloak (se abilitato). |
| **Traefik** | `/srv/volumes/traefik` | Per i certificati SSL di Let's Encrypt. |
| **Codium-Server** | `/srv/volumes/codium` | Dati persistenti dell'editor web. |
| **Database** | `/srv/volumes/{service}-db` | Volumi per database specifici (es. `n8n-db`, `semaphore-db`, `fossbilling-db`). |

### 🔒 Accesso ai Servizi

I servizi saranno accessibili tramite Traefik utilizzando i seguenti schemi di hostname (sostituisci `miodominio.duckdns.org` con il tuo dominio):

*   **Coolify:** `coolify.miodominio.duckdns.org`
*   **SemaphoreUI:** `semaphoreui.miodominio.duckdns.org`
*   **Freqtrade:** `freqtrade.miodominio.duckdns.org`
*   **n8n:** `n8n.miodominio.duckdns.org`
*   **FOSSBilling:** `fossbilling.miodominio.duckdns.org`
*   **Codium-Server (Web Editor):** `code.miodominio.duckdns.org`
*   **Traefik Dashboard (Visibilità limitata):** `traefik.miodominio.duckdns.org`
*   **Keycloak (Opzionale):** `auth.miodominio.duckdns.org`

### 🔧 Customizzazione e Suggerimenti per la Produzione

*   **Customizzazione:**
    *   **Freqtrade:** Modifica le strategie in `/srv/volumes/freqtrade/user_data/strategies/` tramite Codium-Server.
    *   **n8n:** Il file `docker-stack.tpl.yml` è configurato per montare `/srv/volumes/shared/n8n-workflows` dove puoi salvare i tuoi workflow.
*   **Produzione:**
    *   **Certificati Wildcard:** Per un ambiente multi-servizio più scalabile, considera di passare a certificati Let's Encrypt **wildcard** (richiede l'uso di un DNS challenge, non HTTP-01 come in questo setup).
    *   **Sicurezza Traefik:** **Nascondi o proteggi con autenticazione forte** la dashboard di Traefik (es. con Basic Auth o Keycloak OIDC). In questo setup, è esposta ma protetta da un *middleware IPWhitelisting* (vedi `docker-stack.tpl.yml`) e richiede un nome utente/password impostati nel form.
    *   **Limiti di Memoria:** Monitora l'uso di RAM e CPU. Alcuni servizi (come n8n e Coolify) possono essere esigenti. Imposta `deploy: resources: limits:` nel compose file se necessario.
    *   **Backup:** Implementa una strategia di **backup regolare** dei volumi in `/srv/volumes/` su una destinazione remota (S3, rsync, ecc.).

### 🚧 Aggiornamenti Futuri

Per aggiornare i container, connettiti al tuo VPS e lancia:
```bash
cd /opt/docker-stack/
docker compose pull
docker compose up -d
```

### ❓ Troubleshooting (Guida Rapida)

#### Certificato non Rilasciato (Errore 502/Timeout)
**Causa:** Traefik non è riuscito a ottenere il certificato Let's Encrypt.
**Soluzione:**
1.  Verifica che il tuo dominio DuckDNS punti all'IP corretto del VPS.
2.  Controlla i log di Traefik: `docker logs traefik`. Cerca messaggi di errore ACME.
3.  Assicurati che le porte 80 e 443 non siano bloccate dal firewall (UFW). Lo script cloud-init le apre, ma verifica: `sudo ufw status`.

#### Permessi Volume Errati (Errore di I/O o Container non si avvia)
**Causa:** Il container non può scrivere nel volume perché i permessi (UID/GID) sul VPS non corrispondono a quelli del processo interno al container.
**Soluzione:**
1.  Controlla i log del container: `docker logs <nome-servizio>`. Cerca errori di "permission denied".
2.  Connettiti al VPS e ricrea/ripristina i permessi sul volume (es. per n8n, che spesso usa l'utente `node` con un certo UID): `sudo chown -R 1000:1000 /srv/volumes/n8n` (i permessi corretti dipendono dal container).
3.  Il cloud-init tenta di settare permessi generici per l'utente docker, ma potrebbe essere necessario personalizzare.

#### Traefik non Routea (Risponde solo la dashboard o "404 Not Found")
**Causa:** Le etichette Docker (labels) sul container non sono corrette o la rete Traefik non è collegata.
**Soluzione:**
1.  Verifica che i container siano sulla rete `traefik-net`: `docker inspect <nome-servizio> | grep traefik-net`.
2.  Controlla la configurazione (labels) tramite l'interfaccia di Traefik (`traefik.miodominio.duckdns.org`) per vedere se i servizi sono stati rilevati correttamente.
3.  Riavvia lo stack se hai modificato il compose file: `docker compose down && docker compose up -d`.

#### Keycloak Login Fallisce (Se abilitato)
**Causa:** Credenziali iniziali errate o configurazione del database non riuscita.
**Soluzione:**
1.  Controlla i log di Keycloak e PostgreSQL.
2.  Verifica di aver usato le credenziali iniziali corrette definite nel form per l'utente admin del realm (non l'utente DB).

### ⚙️ Tecnologie Utilizzate

*   **Deployment:** `cloud-init`, Debian 13
*   **Containerizzazione:** Docker, Docker Compose (v3.8)
*   **Reverse Proxy & SSL:** Traefik (v2.10), Let's Encrypt, DuckDNS
*   **Frontend Builder:** HTML, CSS, JavaScript (client-side per la generazione del `user-data.yaml`)
*   **Servizi Inclusi:** Coolify, SemaphoreUI, Freqtrade, n8n, FOSSBilling, Codium-Server, Keycloak (opzionale), PostgreSQL, MariaDB.

### 📂 Struttura del Repository

```
/
├── README.md                  # Questo file
└── docs/                      # Contiene la documentazione web statica e i template
    ├── index.html             # Pagina introduttiva e troubleshooting
    ├── config-form.html       # Form per configurare i parametri del VPS
    ├── generate.html          # Pagina per visualizzare e scaricare il user-data.yaml
    ├── css/
    │   └── style.css          # Stili CSS per la documentazione
    ├── js/
    │   └── app.js             # Logica JavaScript per il form e la generazione
    └── templates/             # Template YAML con i placeholders
        ├── cloudinit.tpl.yaml # Template per il file user-data.yaml
        └── docker-stack.tpl.yml # Template per il file docker-compose.yml
```