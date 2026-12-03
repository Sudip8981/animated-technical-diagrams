# Animated Technical Diagrams

**Turn complex systems into clear visual stories.**

An open-source AI skill that connects **technical understanding, visual storytelling, and motion production**. Give your AI assistant a system, workflow, data process, or assembly: get diagram code, an animation storyboard, and practical instructions for your preferred tools.

**[Install the skill](docs/installation.md)** · **[Explore examples](examples/README.md)** · **[Read the skill](skills/animated-motion-technical-diagrams/SKILL.md)** · **[Beginner publishing guide](docs/beginner-guide.md)**

> **A production blueprint, not a video renderer.** This skill generates specifications, code, and prompts. You build and render the animation separately in your chosen software. No paid integration or application automation is bundled.

## From an idea to a production plan

```mermaid
flowchart LR
    accTitle: From technical topic to animation blueprint
    accDescr: A topic becomes an architecture and flow, then diagram code and a storyboard, followed by production in a chosen external tool.
    A["Your technical topic"] --> B["Entities + directional flow"]
    B --> C["Mermaid or PlantUML"]
    B --> D["Storyboard + timing"]
    C --> E["Chosen tool workflow"]
    D --> E
    E --> F["You build and render"]
```

The diagram above is an explanatory preview, not a rendered-motion demo.

## Try your first prompt

After [installation](docs/installation.md), paste:

```text
Use animated-motion-technical-diagrams to explain a web request flowing
from a browser through an API to a database and back.
Audience: beginners. Duration: 12 seconds. Tool: PowerPoint.
Give me assumptions, a Mermaid diagram, a timed storyboard,
and concrete build/export steps. Keep request and response distinct.
```

**What the output should look like:** an explicit request/response model, copyable diagram code, a scene-by-scene timeline, and a selected production recipe. See the [complete web-request example](examples/web-request.md) and the [Intune SCEP certificate example](examples/intune-scep.md).

## What you get

| Deliverable | What it answers |
| --- | --- |
| Architecture breakdown | What are the components, responsibilities, boundaries, and assumptions? |
| Directional workflow | Who sends what to whom, in which order? |
| Diagram source | How can I edit and reuse this in Mermaid or PlantUML? |
| Animation storyboard | What appears, moves, and changes in each scene? |
| Production instructions | How do I implement the selected workflow in my tool? |
| Optional AI motion prompts | How can I generate supporting visuals without losing technical accuracy? |

Use it for cloud and DevOps explainers, infrastructure training, service interactions, process handoffs, data visualizations, map routes, architectural sections, and exploded assemblies. It is designed for architects, educators, technical creators, engineers, and motion designers.

## Six paths, one technical story

The skill recommends a suitable path and expands only the relevant instructions, rather than burying every answer under six tutorials.

| Tier | Tool path | Best fit | Guide |
| --- | --- | --- | --- |
| 1 | Draw.io + Mermaid/PlantUML; Flowyboard, Canva, Lucidchart alternatives | Fast diagrams and flow explainers | [Web and zero-code](skills/animated-motion-technical-diagrams/references/tier-1-web.md) |
| 2 | PowerPoint | Slide-based training, Morph, staged reveals | [Presentation motion](skills/animated-motion-technical-diagrams/references/tier-2-powerpoint.md) |
| 3 | Figma | Vector assets, packet motion, prototypes | [Vector and UI motion](skills/animated-motion-technical-diagrams/references/tier-3-figma.md) |
| 4 | After Effects | Precise timing, data graphics, routes, compositing | [Advanced motion graphics](skills/animated-motion-technical-diagrams/references/tier-4-after-effects.md) |
| 5 | Autodesk Fusion / Blender | CAD assembly and exploded views | [3D production](skills/animated-motion-technical-diagrams/references/tier-5-3d.md) |
| 6 | Optional image/video generators | Supporting assets and illustrative motion | [Generative prompts](skills/animated-motion-technical-diagrams/references/tier-6-generative.md) |

Tool features, plugins, plans, and export formats change. Each guide separates practical recipes from version-dependent or unverified features.

## Install in your AI assistant

The portable skill lives at:

```text
skills/
  animated-motion-technical-diagrams/
    SKILL.md
    LICENSE
    references/
```

Download this repository using **Code > Download ZIP**, extract it, and copy the **whole** `animated-motion-technical-diagrams` directory into your host's skills location. The repository's `skills` directory is packaging, not an automatic installation.

| Host | Project installation | Personal installation |
| --- | --- | --- |
| GitHub Copilot | `.github/skills/animated-motion-technical-diagrams` | `~/.copilot/skills/animated-motion-technical-diagrams` for local hosts that support personal skills |
| Claude Code | `.claude/skills/animated-motion-technical-diagrams` | `~/.claude/skills/animated-motion-technical-diagrams` |
| Claude.ai | Upload a ZIP containing the skill directory through its Skills UI | Account feature and organization policy dependent |

`~` means your home directory. Project paths are relative to the project where you want to use the skill. Copilot cloud sessions cannot read a skills folder on your laptop. Read the [installation guide](docs/installation.md) for copy commands, Claude.ai packaging, activation, and troubleshooting.

## Examples you can build from

| Example | Technical focus | Selected production path |
| --- | --- | --- |
| [Browser, API, database](examples/web-request.md) | Request/response direction and a readable first explainer | 12-second PowerPoint storyboard |
| [Microsoft Intune SCEP](examples/intune-scep.md) | Policy, challenge validation, NDES/CA issuance, delivery, reporting | 20-second After Effects storyboard |

These are authored reference outputs, not recordings of live host evaluations. All storyboard durations are editorial choices, not measured system latency.

## Compatibility, accuracy, and limits

The package follows the [Agent Skills format](https://agentskills.io/specification). Its creator reports using the original instructions in GitHub Copilot and Claude; this publication does **not** claim independent end-to-end testing in those hosts or in the listed motion applications. See [sources and validation scope](docs/sources-and-validation.md).

An AI assistant with skill support is needed for installation. No runtime, API key, or plugin is required by the skill itself. Building an animation requires access to the chosen software and any relevant license. Researching current features may require internet access.

Review generated diagrams against official product documentation and your actual architecture. Mermaid is a static preview here, not a video format. Generative video can corrupt labels, arrows, and topology. Never upload secrets, private infrastructure details, or customer data without authorization. Use shape, labels, and captions in addition to color; provide a static or reduced-motion alternative.

## Help improve it

Found an inaccurate flow or a changed menu? [Open an issue](https://github.com/Sudip8981/animated-technical-diagrams/issues/new/choose) with the source, tool version, and a sanitized example. Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

If this helps you explain a system, sharing a useful example or starring the repository helps others discover it. No star or adoption guarantees.

Created by [Sudip8981](https://github.com/Sudip8981). Released under the [MIT License](LICENSE). Product names identify optional tools; no affiliation or endorsement is implied. Third-party assets and services retain their own licenses and terms.
