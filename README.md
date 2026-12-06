# UpSkillr

UpSkillr (formerly Skillora) is a full-stack learning platform deployed on AWS EC2 with a two-node DevOps architecture for automated service recovery and infrastructure health monitoring.

## Architecture Overview

The deployment splits automation/monitoring and application hosting across two Ubuntu EC2 nodes:

* **Controller Node (`13.60.170.32` / `172.31.32.174`)**
  * Runs **Ansible** playbooks and inventory from `~/devops` (`~/devops/inventory/hosts.ini` and `~/devops/recover-upskillr.yml`) over SSH.
  * Runs **Nagios Core** to monitor the application frontend, `/health` endpoint, and MongoDB port.
* **Application Server (`16.170.219.128` / `172.31.36.65`)**
  * Hosts the project under `/opt/upskillr`.
  * Serves the compiled React/Vite frontend (`/opt/upskillr/frontend/dist`) and reverse-proxies `/api/`, `/uploads/`, and `/health` through **Nginx** on port `80`.
  * Runs the backend API (`upskillr-backend`) as a `systemd` service on port `3000`.
  * Runs **MongoDB 8.0** on port `27017`.
  * Configured with **2GB swap** to keep frontend builds stable under memory pressure.

## Roles of DevOps Components

* **Nginx:** Acts as the entry web server on port `80`—serving static frontend assets from `/opt/upskillr/frontend/dist` with SPA fallback (`try_files $uri $uri/ /index.html;`) and forwarding `/api/`, `/uploads/`, and `/health` traffic to `127.0.0.1:3000`.
* **systemd:** Manages service lifecycles (`nginx`, `mongod`, and `upskillr-backend`) on the Application Server.
* **Ansible:** Provides push-based, on-demand automation from the Controller Node for deployments, service checks, and automated recovery via `recover-upskillr.yml`. *(Ansible does not run continuous background polling like a configuration agent; continuous health checks are handled by Nagios.)*
* **Nagios Core:** Continuously monitors `upskillr-app` checks—HTTP frontend availability, `/health` API health, and MongoDB TCP port `27017`.

## Key Troubleshooting Learning

* **Nginx `root` Mismatch After Rebranding:** During the Skillora-to-UpSkillr rollout, Nginx's `root` directive still pointed to `/var/www/html` instead of `/opt/upskillr/frontend/dist`, causing stale frontend assets to be served. Updating `root` to `/opt/upskillr/frontend/dist`, validating with `nginx -t`, and reloading Nginx resolved the issue.

## Operations & Viva Demo Commands

### 1. Connect to Controller Node
```bash
ssh -i .\upskillr-key.pem ubuntu@13.60.170.32
