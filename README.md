# myStarsBoard

JupiterTheWarlock's personal GitHub Stars board, powered by [StarsBoard](https://github.com/JupiterTheWarlock/StarsBoard).

## What is this

This repo automatically fetches my GitHub starred repositories, tags them with AI, and presents them in a searchable web UI.

**Live site:** [stars.jupiterthewarlock.com](https://stars.jupiterthewarlock.com/)

![StarsBoard Screenshot](webui/public/social/stars.png)

**Deployment:** Vercel builds `webui/dist` from `main` (see `vercel.json`). The daily workflow only commits refreshed data; its GitHub Pages step is skipped for this repo and stays enabled for repos created from the template.

## StarsBoard Template

The framework code lives in the [StarsBoard](https://github.com/JupiterTheWarlock/StarsBoard) template repo. Changes to `src/`, `webui/`, and config files in this repo are automatically synced back to the template.

To create your own stars board, head over to [StarsBoard](https://github.com/JupiterTheWarlock/StarsBoard) and follow the setup guide.

## How it works

- **Daily auto-update** via GitHub Actions: fetches stars and generates tags
- **Web UI** with keyword search, tag filtering, and a terminal aesthetic
- **Data** is embedded at build time for fast static deployment
