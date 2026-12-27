# DeployGuard

Predicts the risk that a software deployment will fail, before it ships.

> **Note:** The dataset is synthetic. This is a learning project, not a tool for real production decisions.

## Live app

**https://deployguard.ai.studio/**

Live predictions need the Colab backend to be running. If the API shows offline, the demo is paused.

## How it works

```mermaid
flowchart LR
    A[Web app<br>Google AI Studio] --> B[FastAPI<br>PyTorch model]
    A -->|high-risk alert| D[n8n Risk Alert]
    C[n8n MCP Client] --> E[n8n MCP Server] --> B
    C --> D
    D --> F[Google Sheets + Gmail]
```

## Features

- PyTorch MLP trained on 9 deployment features
- FastAPI served from Google Colab through a Cloudflare tunnel
- Web app with risk check, data insights and history
- Git diff paste with AI code review suggestions, and an AI chatbot (Gemini)
- n8n workflows: MCP server and client, high-risk email alerts
- Daily analytics and API monitoring workflows (not yet tested)

The risk score comes from the trained model. The code review and chat answers come from Gemini and may be wrong.

## Dataset

5,000 synthetic deployments, about 35% failed. The patterns were written into the data generator, so the charts show those patterns, not real-world findings.

File: [`deployguard_dataset.csv`](model/deployguard_dataset.csv)

Features: files changed, lines changed, failed tests, test coverage, past deployments, failures in last 10, day of week, deploy hour, code reviewed.

## Run it

1. Open the notebook in Colab, upload the CSV, add the required secrets and run all cells.
2. Import the workflows into n8n and connect your own credentials.
3. In the app, set the secrets `FASTAPI_URL`, `ALERT_WEBHOOK_URL` and `ALERT_WEBHOOK_KEY`.

## Limitations

- The tunnel URL changes whenever Colab restarts, so this is a demo setup, not permanent hosting.
- The model has only seen synthetic data.

## Results log

[DeployGuard Google Sheet](https://docs.google.com/spreadsheets/d/1NHa8TjEi10gm2l2LzgBS_wDhzFuJ9VpJoryb7YorO_0/edit?usp=sharing): predictions recorded by the n8n workflows.

## Author

Aamina Bibi
