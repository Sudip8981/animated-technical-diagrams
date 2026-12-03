# Beginner guide: use, share, and maintain your skill

[Back to the README](../README.md)

This public repository is the distribution home for **Animated Technical Diagrams**, published under the personal account [Sudip8981](https://github.com/Sudip8981). Publishing files makes the skill available to download; it does not automatically install it in someone's assistant or list it in every marketplace.

## What the repository parts mean

| GitHub term or file | Plain-language purpose |
| --- | --- |
| Repository | The public project folder and its history |
| README | The landing page: value, preview, installation, examples, and limits |
| `SKILL.md` | The instructions the AI assistant loads; YAML at the top describes when to use it |
| `references` | Detailed tool recipes loaded only when relevant |
| `examples` | Worked inputs and reference outputs that show useful results |
| Issue | A report, question, correction, or proposal |
| Pull request | A proposed change that can be reviewed before merging |
| Commit | A saved revision with an identifiable SHA |
| Release | A named/tagged snapshot with release notes; not required just to download the project |
| MIT license | Permission to reuse and modify, subject to retaining the license notice; no warranty |

## Step 1: check your public landing page

Open [the repository](https://github.com/Sudip8981/animated-technical-diagrams). Confirm the README renders, the diagrams appear, example links open, and the MIT license is visible. The About description/topics should describe what the project actually does, not popularity claims.

The main distinction to preserve everywhere is: **this skill produces a production blueprint; rendering happens separately**.

## Step 2: use it yourself

Follow [installation](installation.md) for your exact host. Start with the short browser/API/database prompt. Check the arrows and compare with the worked example before trying a complex product architecture.

Save a sanitized prompt and the real result. Note the AI host/version, chosen software/version, and any corrections you made. A result you personally observed is more useful evidence than a generic "works everywhere" statement.

## Step 3: improve evidence gradually

Create a real animation in a tool you use. Check readability, labels, timing, and technical accuracy. If you publish a recording or screenshot later, label it with the tool and describe what you actually built. Keep a static diagram or captions for accessibility.

Do not upload an invented demo or imply that an AI-generated image is a screenshot of a working application.

## Step 4: optionally create your first release

After you are happy with a stable revision:

1. On GitHub, open **Releases** and choose **Draft a new release**.
2. Choose a new tag such as `v0.1.0` pointing to the intended `main` commit.
3. Title it clearly, such as "Initial public skill package".
4. Summarize the six paths, examples, installation support, and known limitations. Mention that live host/application testing is limited unless you have since performed it.
5. Optionally attach a ZIP containing only `animated-motion-technical-diagrams` and its contents, suitable for Claude.ai upload. Inspect the archive before uploading.
6. Publish only after checking the preview. Users can use the tag or commit to identify the exact revision.

This guide describes a future maintainer action; it does not claim that a release or downloadable skill-only archive already exists. GitHub's automatic source archives contain the whole repository.

## Step 5: make discovery useful, not noisy

Pin the repository on your personal GitHub profile. Use accurate topics such as `agent-skills`, `technical-diagrams`, `mermaid`, `motion-graphics`, and `github-copilot`. Add a profile link if you want people to find the project.

Share a short, truthful launch post in a community where sharing projects is allowed:

> I published Animated Technical Diagrams, an MIT-licensed AI skill for turning technical topics into Mermaid/PlantUML diagrams, timed storyboards, and tool-specific animation build guides. It includes a simple web-request example and an Intune SCEP flow. It generates a blueprint, not a rendered video. Feedback on clarity, installation, and technical accuracy is welcome: https://github.com/Sudip8981/animated-technical-diagrams

Show one useful before/after explanation or a real build result when available. Credit third-party assets. Ask for feedback, not coordinated star exchanges. Submit to a directory only if its contribution policy accepts the project; do not mass-post issues, unsolicited pull requests, or messages.

Stars are an optional signal, not a promised outcome. Clear examples, correct information, easy installation, and responsive maintenance give people better reasons to use the project.

## Step 6: maintain with small, reviewable updates

Read issues, reproduce the smallest example, and verify changed product behavior against official sources. Update the relevant tier guide rather than duplicating instructions across platforms.

For a small documentation correction, use GitHub's edit button, preview the change, and save it through a commit or pull request. For larger changes, work on a branch and review a pull request before merging. Do not edit the MIT copyright notice casually or add proprietary assets.

When changing the skill, keep the directory and frontmatter name aligned. Recheck local links, diagram syntax, storyboard totals, and installation packaging. Record host/application tests honestly: exact version and observed result, not a blanket compatibility claim.

Publish release notes for meaningful updates, including breaking installation changes and removed capabilities. Review your sources periodically because tool menus, plugins, plans, and exports evolve.
