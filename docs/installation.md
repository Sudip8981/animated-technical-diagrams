# Install and use the skill

[Back to the README](../README.md)

The canonical package is [skills/animated-motion-technical-diagrams](../skills/animated-motion-technical-diagrams/SKILL.md). Copy the **directory**, including `SKILL.md`, `LICENSE`, and `references`. Do not copy just the main file, install the outer repository as a skill, or create an extra nested `skills/skills` directory.

## 1. Download and inspect

Open [the repository](https://github.com/Sudip8981/animated-technical-diagrams), select **Code > Download ZIP**, and extract it. Open a terminal in the extracted repository root, where `README.md` and `skills` are visible.

If Git is already installed, you can instead run:

```powershell
git clone https://github.com/Sudip8981/animated-technical-diagrams.git
Set-Location .\animated-technical-diagrams
```

Read `SKILL.md` and its references before installation. This package contains instructions, not executable scripts or tool permission grants. Your assistant's normal permissions and your organization's policies still apply.

## 2. Choose one installation

### GitHub Copilot: one project

Use the following PowerShell commands from this package's repository root. Replace the example project path with the project where you want Copilot to discover the skill.

```powershell
$source = (Resolve-Path '.\skills\animated-motion-technical-diagrams').Path
$project = (Resolve-Path 'C:\path\to\your-project').Path
$skillsParent = Join-Path $project '.github\skills'
$destination = Join-Path $skillsParent 'animated-motion-technical-diagrams'
if (Test-Path -LiteralPath $destination) { throw 'Skill already exists. Review it before updating.' }
New-Item -ItemType Directory -Path $skillsParent -Force | Out-Null
Copy-Item -LiteralPath $source -Destination $skillsParent -Recurse
Test-Path -LiteralPath (Join-Path $destination 'SKILL.md')
```

The final command should print `True`. In a team repository, review and commit the copied directory so cloud agents and collaborators can access it. Copilot documents `.github/skills`, `.claude/skills`, and `.agents/skills` for project skills; choose one location, not three duplicate copies.

### GitHub Copilot: personal local installation

From the package root:

```powershell
$source = (Resolve-Path '.\skills\animated-motion-technical-diagrams').Path
$skillsParent = Join-Path $HOME '.copilot\skills'
$destination = Join-Path $skillsParent 'animated-motion-technical-diagrams'
if (Test-Path -LiteralPath $destination) { throw 'Skill already exists. Review it before updating.' }
New-Item -ItemType Directory -Path $skillsParent -Force | Out-Null
Copy-Item -LiteralPath $source -Destination $skillsParent -Recurse
Test-Path -LiteralPath (Join-Path $destination 'SKILL.md')
```

GitHub also documents `~/.agents/skills` as a personal location. Personal local installation does not upload the directory into a remote/cloud session. Use a project skill there, following that host's documentation and trust controls.

### Claude Code

Use the personal copy commands above, changing only:

```powershell
$skillsParent = Join-Path $HOME '.claude\skills'
```

Make that change **before** computing `$destination` and running the copy. For a project install, use the project copy block with `.claude\skills` instead of `.github\skills`.

The expected personal layout is `~/.claude/skills/animated-motion-technical-diagrams/SKILL.md`. Start a new Claude Code session and invoke:

```text
/animated-motion-technical-diagrams Explain a browser request through an API and database.
```

Local skill paths are not interchangeable with Claude.ai uploads, Cowork, or every cloud session. Check current host documentation and organization restrictions.

### Claude.ai: ZIP upload, not a local folder path

Claude.ai uses an account UI rather than a local `.claude` directory. From this package root, create a ZIP **containing the skill directory**, not the whole repository:

```powershell
Compress-Archive -LiteralPath '.\skills\animated-motion-technical-diagrams' -DestinationPath '.\animated-motion-technical-diagrams.zip'
```

The ZIP should contain `animated-motion-technical-diagrams/SKILL.md` and its sibling files. Do not commit the generated ZIP into your project.

In the current documented interface, go to **Customize > Skills**, choose **+ > Create skill > Upload a skill**, upload the ZIP, and enable it. Code execution/file creation must be enabled for Claude's Skills feature, even though this skill itself has no scripts. Organization settings can restrict access, sharing, or installation. UI labels and availability can change; consult the official guide below if the interface differs.

On macOS/Linux, the same directory layouts apply. Use your file manager to copy the whole directory or your platform's normal copy command; the commands above are specifically PowerShell examples.

## 3. Run a small first request

```text
Use animated-motion-technical-diagrams.
Explain a browser sending a request to an API that reads a database.
Audience: beginners. Tool: PowerPoint. Duration: 12 seconds.
Return a Mermaid diagram, timed storyboard, and production steps.
State assumptions and distinguish requests from responses.
```

Copilot can select relevant skills based on the description; naming the skill helps make your intent clear. Host-specific slash-command support varies, so the natural-language prompt is the portable starting point.

Compare the result with the [reference example](../examples/web-request.md). Confirm that the assistant can read the selected tier reference, not just recite the skill name. Generated text is not proof that an animation was rendered.

## Troubleshooting and updates

| Symptom | Check |
| --- | --- |
| Skill not discovered | Directory location, exact `SKILL.md` capitalization, frontmatter, host support, and a fresh session |
| Main instructions load but tool recipe is missing | Copy the `references` directory; do not install `SKILL.md` alone |
| Different instructions appear | Check for older same-named personal/project skills and host precedence rules |
| No local folder visible to a cloud agent | Commit a project installation where supported; local home directories are not remote storage |
| Feature is blocked by policy or trust | Follow the host's approval UI or contact your administrator; do not bypass the restriction |
| Plugin/menu is unavailable | Use the native fallback in the tier guide and report the exact product/version |

For updates, download a reviewed revision, compare your installed directory against it, back up intentional customizations, and replace the package deliberately. The copy commands intentionally stop rather than overwrite an existing skill. No automatic updater is bundled.

## Official installation references

- [Agent Skills specification](https://agentskills.io/specification)
- [GitHub Copilot: adding agent skills](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)
- [Claude Code: skills and supported locations](https://code.claude.com/docs/en/skills)
- [Claude: using and uploading skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
