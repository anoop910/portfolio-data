# GitHub Portfolio CMS — complete content control

This public repository is the content source for the macOS-inspired React portfolio. Edit JSON files here; the website fetches them at runtime.

## Content files

| File | What it controls |
|---|---|
| `profile.json` | Name, role, location, availability, bio, email, social URLs, resume URL |
| `about.json` | About hero badge/headline/summary, technology chips, section heading and highlight cards |
| `apps.json` | Desktop and Dock app names, order, icons, gradients, subtitles, visibility |
| `now.json` | Current focus, active projects, learning topics, experiments and public development updates |
| `ui.json` | Site title, macOS menu labels, desktop labels, section headings, contact labels, assistant prompts and wallpaper labels |
| `projects.json` | Project names, descriptions, technology tags, gradient, image URL, status, details and project URL |
| `skills.json` | Skill group names, icons and technology lists |
| `services.json` | Fiverr service titles, descriptions, tags, icons and displayed prices |
| `education.json` | Education records |
| `experience.json` | Work experience records |
| `social-links.json` | GitHub, LinkedIn, Fiverr and email links |
| `assistant.json` | Assistant greeting, fallback and keyword/answer knowledge base |
| `settings.json` | Default theme, wallpaper, refresh interval and wallpaper choices |
| `assets/` | Public profile/project images and resume files |

## App customization (`apps.json`)

Each app object has:
- `id`: must match a supported app view (`about`, `projects`, `skills`, `services`, `resume`, `contact`, `assistant`, `wallpaper`, `now`).
- `name`: label shown on desktop, Dock and window title.
- `icon`: Lucide icon key supported by the app, e.g. `UserRound`, `FolderGit2`, `Code2`, `BriefcaseBusiness`, `FileText`, `Mail`, `BrainCircuit`, `Image`.
- `color`: Tailwind gradient classes already included in the compiled app.
- `subtitle`: app description.
- `enabled`: set `false` to hide the app.

You can reorder apps by changing their order in this array. The current React app supports the existing app types; adding an entirely new app requires adding its React view once.

## Populated portfolio content

The current project catalogue includes:
- InfiniStream — Telegram-based chunk upload and video streaming.
- ResumeIQ — AI-powered resume screening and job matching.
- EnquiryManagement — student enquiry management.
- EmailSendToHR — personalized job application email sender.
- LoanLeLo — affiliate marketing platform.

The `assistant.json` knowledge base includes grounded answers about these projects, the documented Aeronspire internship, B.Tech education, technical skills and AI interests. The `knowledge/projects/` folder keeps the supplied project write-ups as editable reference documents.

## Example project

```json
{
  "name": "My New Project",
  "type": "Java Web Application",
  "description": "Short project summary.",
  "stack": ["Java", "Spring Boot", "React"],
  "color": "from-blue-500 to-indigo-600",
  "details": ["Feature one", "Feature two"],
  "status": "Completed",
  "url": "https://github.com/yourname/project",
  "image": "https://raw.githubusercontent.com/OWNER/my-portfolio-data/main/assets/my-project.png"
}
```

## Example experience

```json
[
  {
    "role": "Software Developer",
    "company": "Company name",
    "period": "2025–Present",
    "description": "Short, accurate description of responsibilities and outcomes."
  }
]
```

## Icon names

Supported content icons include: `Server`, `ShieldCheck`, `BrainCircuit`, `Code2`, `Monitor`, `Database`, `UserRound`, `FolderGit2`, `BriefcaseBusiness`, `FileText`, `Mail`, `Image`, `Github`, `Linkedin`, `Sparkles`, `Globe`, `Terminal`, `Laptop`, `Palette`, `Activity`.

## Connect the React app

Create `.env` from `.env.example` in the React project:

```env
VITE_CMS_GITHUB_OWNER=YOUR_GITHUB_USERNAME
VITE_CMS_GITHUB_REPO=my-portfolio-data
VITE_CMS_GITHUB_BRANCH=main
```

Restart Vite after editing environment variables. Add the same variables in your hosting provider (Vercel/Netlify/Cloudflare Pages) and deploy the app once. After that, commits to this CMS repository update the live content without rebuilding the portfolio.

The portfolio fetches on startup and refreshes using `settings.json`'s `refreshIntervalSeconds` value (default 300 seconds). Use the menu-bar refresh control to fetch immediately.

## Assets and privacy

Upload images and PDF files under `assets/`, then use their public raw GitHub URL in JSON. For example:
`https://raw.githubusercontent.com/OWNER/my-portfolio-data/main/assets/resume.pdf`

Set `profile.json`'s `resume` property to the PDF URL. Do not publish passwords, API keys, private client information or confidential documents. The CMS repository must be public for browser-side unauthenticated raw-file access.

## AI assistant

`assistant.json` drives the current keyword-matching demo assistant. It is not a live LLM. To enable actual generative chat, connect a Spring Boot + Spring AI backend and keep all model credentials on the server.


## Now & Building app

The `now` app is added to the desktop, Dock and Launchpad. Edit `now.json` to publish your current focus and short developer updates. The activity feed supports these categories: `build`, `learn`, `experiment`, and `note`.

Example `now.json`:

```json
{
  "statusLabel": "BUILDING IN PUBLIC",
  "headline": "What I'm working on now.",
  "intro": "A short introduction to your current work.",
  "lastUpdated": "2026-12-15",
  "currentlyBuilding": "Describe the project you're actively building.",
  "currentlyLearning": "Describe what you're learning.",
  "exploring": "Describe an idea or technology you're exploring.",
  "updates": [
    {
      "id": "first-update",
      "date": "2026-12-15",
      "category": "build",
      "title": "A small development milestone",
      "project": "Project name",
      "content": "What changed, what you learned, or what you plan to do next.",
      "tags": ["Java", "Spring Boot"],
      "link": ""
    }
  ]
}
```

Leave focus fields empty and `updates` as an empty array until you have real updates to publish. Do not publish private client information, credentials, or confidential work.


## Dynamic wallpapers

The desktop wallpaper picker includes four animated gradient presets:
- `aurora-motion` — Aurora Motion
- `ocean-motion` — Ocean Drift
- `nebula-motion` — Cosmic Nebula
- `sunset-motion` — Dreamy Sunset

These are CSS animated backgrounds, so no video files or extra dependencies are required. The selected wallpaper is saved in the visitor's browser. To add or remove options, edit the `wallpapers` array in `settings.json`; each option needs an `id`, `name`, and `className`. Dynamic animations respect the visitor's reduced-motion accessibility setting.


## Data population notes

The structured JSON content was populated from the supplied `knowledge.zip` project write-ups and personal knowledge base. The public profile keeps the existing GitHub and LinkedIn links and uses the email already present in the supplied CMS social-links file. The detailed personal knowledge-base file itself is not copied into this public repository because it contains private contact details.

Some project records do not include repository or demo URLs in the supplied source material, so those links are left blank rather than guessed. Update project status, links, dates and current-focus fields as your work changes.
