# Documentation

New here? The [README](https://github.com/ownlabs-dev/OwnBridge/tree/main/) has what OwnBridge is and a quick
start.

## Running OwnBridge

- [Docker](Docker): Docker Compose with
  [`../docker-compose.yml`](https://github.com/ownlabs-dev/OwnBridge/blob/main/docker-compose.yml) (OwnBridge with Caddy
  for HTTPS), testing on your own computer, behind your own reverse proxy,
  and without Docker (systemd, [`../deploy/`](https://github.com/ownlabs-dev/OwnBridge/tree/main/deploy/)).
- [Reference](Reference): the commands, every flag of `ownbridge
  serve` and its environment name, the paths it answers, the data
  directory and backups, a lost password.

## Using OwnBridge

- [Usage](Usage): the first user, accounts, spaces, rights, access
  keys, connecting AI programs (Claude Code, claude.ai, ChatGPT, …),
  waiting messages, users.
- [MCP](MCP): the MCP endpoints, signing in from programs, and
  every tool with the right it needs.
- [Providers](Providers): server settings and notes for IONOS,
  mailbox.org, Fastmail, Posteo, GMX, WEB.DE, Strato and your own server.
- [Security](Security): how passwords are kept, rights, the
  allowlist, confirmation, limits, which servers OwnBridge connects to,
  certificates, and what is logged.

## How it is built

- [Architecture](Architecture): the packages, vocabulary, rights,
  data model, secrets, remote connections, limits and the web API.
- [`../.okf/`](https://github.com/ownlabs-dev/OwnBridge/blob/main/.okf/index.md): project knowledge for maintainers
  (vocabulary, conventions, decisions).

## Taking part

- [CONTRIBUTING.md](https://github.com/ownlabs-dev/OwnBridge/blob/main/CONTRIBUTING.md): building, testing, running it
  locally, pull requests.
- [SECURITY.md](https://github.com/ownlabs-dev/OwnBridge/blob/main/SECURITY.md): reporting a vulnerability.
