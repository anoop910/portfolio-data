# My Portfolio Data — GitHub CMS

This repository stores the public content displayed by the macOS-inspired React portfolio.

## Files managed here

| File | Portfolio content |
|---|---|
| `profile.json` | Name, role, location, bio, email, resume URL |
| `projects.json` | Project cards, descriptions, stack, details and project links |
| `skills.json` | Skill groups and technology names |
| `services.json` | Fiverr / freelance service cards and indicative pricing |
| `social-links.json` | GitHub, LinkedIn, Fiverr and email links |
| `assistant.json` | Portfolio assistant intro, keyword/answer knowledge |
| `education.json` | Education and experience timeline entries |
| `settings.json` | Default theme, wallpaper and wallpaper choices |
| `assets/` | Optional profile photo, project images and resume |

## Connect the React portfolio

In the portfolio project, create `.env` from `.env.example` and set:

```env
VITE_CMS_GITHUB_OWNER=YOUR_GITHUB_USERNAME
VITE_CMS_GITHUB_REPO=my-portfolio-data
VITE_CMS_GITHUB_BRANCH=main
```

The portfolio fetches the JSON files from GitHub's public raw-content URLs:
`https://raw.githubusercontent.com/OWNER/REPO/main/FILE.json`

Commit and push changes to this repository. An open portfolio page refreshes content every five minutes. Visitors can also use the refresh control in the macOS menu bar. No portfolio redeploy is required for JSON content changes because the content is fetched at runtime.

## Editing content safely

- Keep the JSON valid. Use double quotes around JSON keys and string values.
- Preserve the existing field names unless you also update the React app.
- Project `color` values should be valid Tailwind gradient classes already supported by the portfolio build.
- `skills.json` icon values should be one of: `Server`, `Monitor`, `BrainCircuit`, `Database`, `ShieldCheck`, `Code2`.
- `services.json` icon values should be one of: `Server`, `ShieldCheck`, `BrainCircuit`, `Code2`, `Monitor`, `Database`.
- `assistant.json` is a small keyword-matching demo knowledge base. It is not a live LLM. Connect a Spring Boot + Spring AI backend for real generative answers.
- Only publish information and assets you are comfortable making public. Never put API keys, passwords, private client data or secrets in this repository.

## Assets

Upload your own files to `assets/`. Use public raw URLs in JSON when referencing images or the resume, for example:
`https://raw.githubusercontent.com/OWNER/my-portfolio-data/main/assets/resume.pdf`

For the resume, set the `resume` property in `profile.json` to that full URL.

## GitHub setup

1. Create a **public** GitHub repository named `my-portfolio-data`.
2. Upload the contents of this folder to the repository root (do not upload the enclosing folder itself).
3. Commit to the `main` branch.
4. Configure the three `VITE_CMS_GITHUB_*` variables in the React app's `.env` and hosting provider environment settings.
5. Restart the Vite dev server or redeploy once after setting environment variables.

## Fallback behavior

The React app includes local fallback JSON files in `public/cms` and bundled defaults. If GitHub cannot be reached or a file is missing, the app keeps showing the last/default content rather than breaking the UI.
