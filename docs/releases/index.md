---
title: "Release notes"
description: "Every CommyPanel release: what is new, what changes on your server, and what to do before you upgrade."
---

# Release notes

Each release has notes that say **what is new**, **what to do before you upgrade** (new ports, permissions, files) and **known limitations**. Read the notes of every version between yours and the one you install.

| Version | Highlights |
|---|---|
| [0.11.2](v0.11.2.md) | Restoring an older panel backup brings it up to date, commit hashes link to your Git host, dependency security updates |
| [0.11.1](v0.11.1.md) | A password and an address list for the panel's domain, names with no app no longer show the panel, tabs that work on a phone, dependency security updates |
| [0.11.0](v0.11.0.md) | Laravel apps (database step, services, `.env` editor, deployment script), a deployment script for Node.js, Python and .NET apps too, wildcard domains and certificates, server updates for nginx, PHP and Docker, metrics for Prometheus and Grafana, four more ready-made apps |
| [0.10.1](v0.10.1.md) | A shorter menu on the app page, with related sections under drop-downs |
| [0.10.0](v0.10.0.md) | A bigger API with an OpenAPI file, the `commy` command and clients for Go, Node, Python, PHP and .NET, a deploy mode that stops the old version first, Python apps |
| [0.9.4](v0.9.4.md) | Small fixes and improvements on top of 0.9.3 |
| [0.9.3](v0.9.3.md) | A newer n8n and the pages that depend on it |
| [0.9.2](v0.9.2.md) | Redeploying Elasticsearch, Redis and Garage works: a deploy mode that stops the old version first; memory chosen on the create page |
| [0.9.1](v0.9.1.md) | Search engines are told to ignore every page of the panel |
| [0.9.0](v0.9.0.md) | Ready-made apps (Meilisearch, Typesense, Grafana, Elasticsearch, Kibana), the encryption key page, active sessions, audit log export |
| [0.8.2](v0.8.2.md) | A health check timeout per app, and long builds no longer marked interrupted |
| [0.8.0](v0.8.0.md) | The panel in seven languages, alerts for apps, certificates, disk, backups and databases to six kinds of targets, restore over a database or a volume, nightly volume backups, remote copies list |
| [0.7.0](v0.7.0.md) | Safe deployments (automatic rollback, gradual rollouts), remote access to databases, audit log colours |
| [0.6.0](v0.6.0.md) | Database tools (phpMyAdmin, pgAdmin), API tokens, deployment messages, GitHub connection, Apply changes without redeploying |
| [0.5.1](v0.5.1.md) | Restore from dumps, S3 copies of backups, volume backups, disk warning, automatic server address, waiting pages that follow along, agent security fixes |
| [0.4.2](v0.4.2.md) | Fix for installing and upgrading on Ubuntu 24.04 |
| [0.4.1](v0.4.1.md) | Fix for new installs on Debian 13 |
| [0.4.0](v0.4.0.md) | Database servers, links between apps and databases, a network for each app, backups |
| [0.3.0](v0.3.0.md) | Log viewer, persistent volumes with a file browser, containers and networks view, terminal in a container |
| [0.2.2](v0.2.2.md) | Fix: 0.2.1 could not be installed or upgraded |
| [0.2.1](v0.2.1.md) | PHP security fixes and a 502 on page reload (install 0.2.2 instead) |
| [0.2.0](v0.2.0.md) | Release command, start/stop/restart, private repositories, deploy on push, live usage, per-app nginx editor |
| [0.1.2](v0.1.2.md) | Users and roles, the Server pages, creating apps in steps, uploads, the panel on its own domain |
| [0.1.1](v0.1.1.md) | Installer fixes |
| [0.1.0](v0.1.0.md) | The first release: deploys without downtime, domains and HTTPS |

Release candidates (versions with `-rc`) are published as pre-releases on [GitHub](https://github.com/CommyPanel/panel/releases) and share the notes of the version they lead to.
