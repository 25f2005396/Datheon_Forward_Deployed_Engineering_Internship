# Datheon Forward Deployed Engineering Internship

This repository brings together two project submissions for the Datheon Forward Deployed Engineering Internship.

## Projects

- **Task 2 — Enterprise Multi-Tenant RAG with RBAC:** a secure retrieval-augmented generation service with tenant and role-based access controls, query rewriting, reranking, and verifiable citations. See [Task 2 README](Task-2-Enterprise-RAG/README.md).
- **Task 3 — Autonomous Field Agent: Enterprise ERP/CRM Tool Orchestration:** an AI agent that works with mock ERP/CRM APIs, validates actions, retries recoverable errors, and requests human approval before sensitive writes. See [Task 3 README](Task-3-Enterprise-Field-Agent/README.md).

## Project source status

The project source folders were not available in the inspected Codex workspace. The two task folders currently contain README placeholders only. Copy each completed project into its matching folder before publishing; preserve its source README and files. See each task README for the expected contents.

## Suggested structure

```text
Task-2-Enterprise-RAG/         # Copy the completed Task 2 project here
Task-3-Enterprise-Field-Agent/ # Copy the completed Task 3 project here
README.md
```

## Publish

After adding both projects, create a public GitHub repository from this folder:

```powershell
cd "<path-to>\Datheon_Forward_Deployed_Engineering_Internship"
git init -b main
git add .
git commit -m "Add Datheon internship projects"
gh repo create Datheon_Forward_Deployed_Engineering_Internship --public --source=. --remote=origin --push
```

This requires Git, GitHub CLI (`gh`), and an authenticated GitHub CLI session (`gh auth login`). Review the files staged for publication first and remove secrets, credentials, private data, and local environment files.
