# Repository Ownership Notice

This GitHub user account is an authentication identity for Chris / Flagship Publishing work.

Do not create or place Flagship company repositories under `flagshippublishinginc`.

Use the GitHub organization `FlagshipPublishing` for company repositories, including Codex, ChatGPT, automation, publishing, InDesign, HubSpot, infrastructure, and integration work.

## Required Default

- Correct owner for company repos: `FlagshipPublishing`
- Do not use as company repo owner: `flagshippublishinginc`
- If a tool, assistant, script, or workflow is about to create a repo under `flagshippublishinginc`, stop and ask for confirmation.
- For GitHub CLI creation, use:

```powershell
gh repo create FlagshipPublishing/<repo-name>
# or
gh repo create <repo-name> --owner FlagshipPublishing
```

## Exception

This repository, `flagshippublishinginc/flagshippublishinginc`, exists only as the GitHub profile README warning surface. It is not a project workspace.