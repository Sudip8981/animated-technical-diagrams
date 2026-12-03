# Sources, editorial decisions, and validation scope

[Back to the README](../README.md)

## Packaging and host sources

The following official documentation was consulted on 2026-12-03:

| Source | Used for |
| --- | --- |
| [Agent Skills specification](https://agentskills.io/specification) | Required YAML fields, directory naming, length limits, progressive disclosure |
| [GitHub Copilot skills guide](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) | Project and personal locations; supported host distinctions |
| [Claude Code skills guide](https://code.claude.com/docs/en/skills) | `.claude/skills` locations, discovery, direct invocation |
| [Claude skills help](https://support.claude.com/en/articles/12512180-use-skills-in-claude) | ZIP upload, account UI, feature and policy prerequisites |

Tool-specific sources are linked beside their recipes in the [six-tier skill references](../skills/animated-motion-technical-diagrams/SKILL.md). The [Intune example](../examples/intune-scep.md) links the Microsoft sources supporting its flow.

## Corrections from the original instructions

The original purpose and all six tiers are retained. The publication removes unresolvable numbered citations and unrelated search snippets rather than inventing a bibliography.

| Original ambiguity | Published treatment |
| --- | --- |
| One menu path for every Draw.io edition | Current Mermaid path, older-menu qualification, separate PlantUML workflow |
| Canva Quick Flow means motion | It constructs connected shapes; animation is a separate step |
| Flowyboard or Motion UI capabilities assumed | Exact identity/version/export claims are explicitly unverified; alternatives provided |
| PowerPoint 0.5-second settings define exact exported timing | Transition, advance, animation, and GIF minimum times are separate |
| Transparent/recolored GIFs always work | No blanket guarantee; test exported backgrounds and recolor source shapes |
| CSV `dataValue` takes two positional arguments | Use the documented array syntax and confirm a known cell |
| Copying keyframes backward reverses animation | Use time-reversal controls and inspect the result |
| Camera tracker solves any moving surface | Distinguish static-scene camera solving from surface/object tracking |
| Moving one Empty automatically separates every part | Require distinct weights/axes or per-part directions; zero-neutral control |
| Interactive rig is a rendered animation | Time-based controller animation and an actual render are still needed |
| Connector relays issued SCEP certificate to device | NDES/CA issuance and NDES-to-device delivery are separate from connector validation/reporting |

## What validation does and does not establish

Publication checks cover package metadata, referenced local files, Mermaid syntax, safe fixture copies of the documented directory layout, and repository hygiene. These are structural checks, not a full Agent Skills certification or an evaluation of AI response quality.

Checks performed on 2026-12-03:

| Check | Observed result |
| --- | --- |
| YAML parsing | Skill and both issue-template frontmatter blocks parsed with `yaml` 2.9.1 |
| Skill metadata | Directory/name match; 34-character name, 510-character description, 98-line main file |
| Local Markdown links | 41 relative links resolved across 17 Markdown files |
| Mermaid syntax | All 3 published diagrams parsed with Mermaid 11.17.2 using a jsdom 31.0.1 DOM fixture |
| Storyboard arithmetic | Contiguous intervals ending at 12 and 20 seconds |
| Installation fixtures | Copilot and Claude Code project/personal copies preserved all 8 skill files; existing destinations were refused |
| Claude.ai archive shape | Documented ZIP command produced the skill directory at its root with all 8 files |
| Hygiene | No dangling numbered citations or credential-pattern matches in Markdown; Git whitespace check passed |

Validation dependencies and fixture scripts were kept outside the repository. Fixture directories were removed after the checks. The credential-pattern check is a narrow hygiene check, not a comprehensive security audit.

The creator reports use of the original instructions in GitHub Copilot and Claude. No independent live end-to-end Copilot/Claude host test, tenant deployment, After Effects render, PowerPoint export, Figma animation, or 3D assembly test is claimed here.

Menu documentation was checked for the cited core features, not every possible edition or optional plugin. Flowyboard-specific features and the original Motion UI plugin recipe remain unverified. Figma Motion export documentation describes a beta; availability and limits can change.

The worked examples are editorial reference outputs, not benchmark results, model-run logs, or proof of a rendered asset. Successful Markdown/diagram parsing does not prove product architecture correctness. Review specialized flows against the current official source and the actual environment.

## Reporting a correction

Provide the relevant file/section, a sanitized prompt or diagram, the expected behavior, product/version, and an authoritative URL when available. Never attach credentials, private certificate keys, production identifiers, or confidential customer data.
