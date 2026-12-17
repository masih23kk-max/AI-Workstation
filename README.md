# AI-Workstation

A personal AI work assistant and automation hub, built around self-hosted n8n.

## Current stage

This repository is the starter scaffold. The first milestone is to run n8n in a GitHub Codespace with persistent workflow data. AI provider credentials are intentionally not included; providers may charge for API usage.

## Start in GitHub Codespaces

1. Open this repository and create a Codespace on the `main` branch.
2. In the Codespace terminal, copy the example environment file:

   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and replace `CHANGE_ME_WITH_A_LONG_RANDOM_VALUE` with a private encryption key. Do not commit `.env`.
4. Start n8n:

   ```bash
   docker compose up -d
   ```

5. Open port `5678` from the Codespaces Ports tab. Keep it private.
6. Finish n8n's initial owner setup in the browser.

## Local Docker use

The same `docker compose up -d` instructions work on a computer with Docker Compose installed.

## Stop / restart

- Stop: `docker compose down`
- Restart: `docker compose up -d`
- Persistent n8n data is stored in the Docker volume `n8n_data`.

## Safety and cost

- Never commit API keys, bot tokens, passwords, or `.env`.
- n8n itself can run without an AI model connected. AI providers can have separate costs; verify their pricing before adding credentials.
- Do not expose the n8n editor publicly. Keep the Codespaces forwarded port private.

## Roadmap

- [x] Starter repository and safe configuration templates
- [ ] Start n8n in Codespaces
- [ ] Configure a cost-aware AI provider
- [ ] Create the personal assistant workflow
- [ ] Add Telegram interaction
- [ ] Add selected integrations and automations
