# Cleanuparr

Home for the [Cleanuparr](https://github.com/cleanuparr/cleanuparr) container
deployment on the home NAS. Cleanuparr watches qBittorrent + Sonarr/Radarr/Lidarr
and deletes stalled, malware, or otherwise-bad downloads, triggering an auto
re-search in the *arr apps.

## Deployment target

- Host: `nas.jonslab.com` (ASUSTOR AS6704T, Docker via AppCentral)
- App dir: `/volume1/apps/cleanuparr/`
- Config dir (persistent, bind-mounted): `/volume1/vol1/cleanuparr/config`
- Image: `ghcr.io/cleanuparr/cleanuparr:latest`
- Container port: `11011` (proxied to `cleanuparr.jonslab.com` via nginx)

Deployment is driven by the sibling repo `nas-automation`:

```
cd ~/code/github/jongillies/nas-automation
make cleanuparr
```

That playbook rsyncs this repo to `/volume1/apps/cleanuparr/`, runs
`docker compose -f docker-compose.yml -f docker-compose.nas.yml up -d`, and
installs the nginx vhost for `cleanuparr.jonslab.com`.

## Local dev

```
docker compose up -d
open http://localhost:11011
```

## Ops quick reference

```
# Status
ssh nas 'sudo docker ps --filter name=cleanuparr'

# Logs
ssh nas 'sudo docker logs -f cleanuparr'

# Restart
ssh nas 'sudo docker restart cleanuparr'

# Update image
ssh nas 'sudo docker pull ghcr.io/cleanuparr/cleanuparr:latest && \
         cd /volume1/apps/cleanuparr && \
         sudo docker compose -f docker-compose.yml -f docker-compose.nas.yml up -d'
```

## History

Originally deployed on `media` via Ansible
(`server-setup/playbooks/install/08-install-cleanuparr.yml`). Docker tooling
was removed from `media`, so the deployment moved to `nas` under the same
docker-compose + nas-automation pattern used by `compress`, `swarm`, and
`pandora`. The `/volume1/vol1/cleanuparr/config` data directory (SQLite DBs,
settings) carries over untouched from the previous deployment.
