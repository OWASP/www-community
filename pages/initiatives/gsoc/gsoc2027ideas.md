---
layout: full-width
title: GSoC 2027 Ideas
tags: gsoc
permalink: /initiatives/gsoc/gsoc2027ideas
---

# {{page.title}}

**Note for 2027:** Super detailed project idea descriptions are no longer required or recommended. 2–3 sentences are often sufficient. Google will not use description length/robustness as a factor in org selection.

Tips to get you started in no particular order:

- Read the [Student Guidelines](gsoc2027).
- Check our [GitHub organization](https://github.com/OWASP).
- Contact one of the project mentors (once listed below).
- Review the [AI and LLM Usage Guidelines](gsoc_ai_usage_guidelines).

## How to submit a project idea

Project leaders and mentors: please submit your ideas by opening a Pull Request against the [OWASP/www-community repository](https://github.com/OWASP/www-community). Add your idea below **List of Project Ideas**, using the template below. Replace the placeholders and remove any sections or size recommendations that do not apply.

## Project idea template

Copy this Markdown template into your Pull Request:

```markdown
### [Project Name]

#### Explanation of Ideas

Briefly describe the project idea in 2–3 sentences.

<!-- Add the relevant size recommendation badges, if known:
![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Not recommended for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-not%20recommended-red)

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-possible-yellow)
![Not recommended for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-not%20recommended-red)

Add one difficulty badge if useful:
![Difficulty: Easy](https://img.shields.io/badge/difficulty-easy-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)
![Difficulty: Hard](https://img.shields.io/badge/difficulty-hard-red)
-->

#### Expected Results

Describe the expected outcome or deliverables.

#### Getting Started

Add useful links, setup instructions, or pointers for contributors.

#### Mentors

List confirmed mentors and their relevant contact or profile links.
```

## List of Project Ideas

*Ideas for GSoC 2027 are currently being collected. Project leaders and mentors: please submit your ideas via Pull Request using the template above.*

<!-- Add project ideas below this line -->

### [OWASP Precogly](https://owasp.org/projects/precogly)

#### Explanation of Ideas

![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

OWASP Precogly is an open-source threat modeling platform that aims to accelerate threat modeling with AI without losing the journey of understanding for humans. Its DFD editor needs to turn CycloneDX TM-BOM files into data flow diagrams that are easy for humans to read. This project involves applying and refining layout algorithms such as TALA, ELK and Dagre in Precogly's DFD editor. A stretch goal is real-time collaboration, so that several users (and AI agents) can work on the same DFD at once.

#### Expected Results

- Diagrams created from imported CycloneDX TM-BOM files are laid out automatically and are easy to read: zones and boundaries are respected, nodes don't overlap and flows are routed cleanly
- Stretch goal: real-time collaboration on a DFD between humans and AI agents

#### Getting Started

- Install Precogly locally by following the [README](https://github.com/precogly/precogly)
- Review the [documentation](https://precogly.github.io/precogly/)
- Review the [open DFD Editor issues](https://github.com/precogly/precogly/issues?q=state%3Aopen%20label%3A%22DFD%20Editor%22), especially [#682](https://github.com/precogly/precogly/issues/682) and [#624](https://github.com/precogly/precogly/issues/624)
- Say hello in [#project-precogly](https://owasp.slack.com/archives/C0C1HV90L5P) on OWASP Slack

#### Mentors

- [Alvin Kuruvilla](https://github.com/AlvinKuruvilla)
- [Vikramaditya Narayan](https://github.com/vikram-s-narayan) or email vikramsnarayan@gmail.com

### OWASP CVE Lite CLI: VS Code extension

#### Explanation of Ideas

[CVE Lite CLI](https://github.com/OWASP/cve-lite-cli) is an OWASP Lab project that scans JavaScript, TypeScript and Python lockfiles for known vulnerabilities and prints the exact command that fixes each one. This project builds a VS Code extension that shows those findings in the editor, on the dependency that brings them in, with the fix command one click away.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- An extension that runs the CLI on the open workspace, on demand and when a manifest or lockfile is saved, and reads its `--json` report. The JSON report is the stable interface the GitHub Action and GitHub App already use, so the extension needs no library API and runs whichever CLI version the project has installed.
- Inline diagnostics with severity, advisory links and a quick action that copies or runs the suggested fix. A finding for a direct dependency appears on its line in `package.json`. A transitive finding, for a package not declared there, is mapped through the dependency paths in the JSON report: it appears on the line of the direct dependency that brings it in, and on the package's entry in the lockfile.
- A findings panel with the full report, including every transitive finding and the path that brings it in.
- Support for multi-folder workspaces and monorepos, tests, documentation, and a release on the VS Code Marketplace.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- Documentation: https://owasp.org/cve-lite-cli/
- Run `npx cve-lite-cli . --json` on a project of your own and study the output; it is the extension's data source.
- **Project prerequisite** (set by CVE Lite CLI, not a general GSoC requirement): at least two merged pull requests to CVE Lite CLI before you submit a proposal. A qualifying pull request is linked to an issue and fixes a bug, adds a feature or tests, or improves the documentation; typo-only or formatting-only changes do not count. Start with issues labelled [good first issue](https://github.com/OWASP/cve-lite-cli/labels/good%20first%20issue), and open your pull requests early so there is time for review feedback before the deadline.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))

### OWASP CVE Lite CLI: interactive dependency graph in the HTML report

#### Explanation of Ideas

The CVE Lite CLI HTML report lists every finding with its dependency path and suggested fix. This project adds an interactive graph view, so a developer can see how a vulnerable package reaches the project and which single upgrade clears the most findings.

![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- A graph view in the self-contained HTML report (no server, no external network requests), built from the dependency data the scanner already collects.
- Vulnerable packages and their paths highlighted, with filtering by severity and by direct or transitive dependency.
- Keyboard and screen-reader support from the first version, so the graph is usable without a mouse.
- Acceptable performance on large monorepos (several thousand packages), for example by collapsing unaffected branches.
- Tests and documentation.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- HTML report documentation: https://owasp.org/cve-lite-cli/docs/html-report
- Status: [issue #236](https://github.com/OWASP/cve-lite-cli/issues/236) holds the design discussion for this view. No implementation has started; this project builds on that discussion rather than alongside other work.
- **Project prerequisite** (set by CVE Lite CLI, not a general GSoC requirement): at least two merged pull requests to CVE Lite CLI before you submit a proposal. A qualifying pull request is linked to an issue and fixes a bug, adds a feature or tests, or improves the documentation; typo-only or formatting-only changes do not count. Start with issues labelled [good first issue](https://github.com/OWASP/cve-lite-cli/labels/good%20first%20issue), and open your pull requests early so there is time for review feedback before the deadline.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))
- Muhammad Salman ([@SalmanDeveloperz](https://github.com/SalmanDeveloperz))

### OWASP CVE Lite CLI: Go modules support

#### Explanation of Ideas

[CVE Lite CLI](https://github.com/OWASP/cve-lite-cli) scans JavaScript, TypeScript and Python lockfiles for known vulnerabilities and prints the exact command that fixes each one. This project adds Go: reading `go.mod` and `go.sum` without building the project, matching module versions against OSV, and giving the same exact fix advice (`go get module@version`, then `go mod tidy`). It builds on the research in [issue #1463](https://github.com/OWASP/cve-lite-cli/issues/1463).

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- A parser that builds the module graph from `go.mod` and `go.sum`, resolving indirect edges from each dependency's own `go.mod` through the module proxy (no build needed), and selecting versions the way Go does (Minimal Version Selection).
- Correct version handling for pseudo-versions (`v0.0.0-20230101120000-abcdef123456`) and `+incompatible` versions, so they compare correctly against OSV ranges.
- OSV queries using the exact, case-sensitive ecosystem name `Go`, with findings in the existing text, JSON, SARIF and HTML outputs.
- `replace` and `exclude` directives and multi-module workspaces (`go.work`) handled, with a replaced module matched as its replacement.
- Fix advice that names the direct dependency to upgrade when the vulnerable module is indirect, and `--fix` support where it is safe.
- An honest limit on the standard library: repository files only state the minimum Go version (the `go` and `toolchain` lines), not the toolchain a binary was built with, so standard-library findings are reported as based on that declared version.
- Tests on real-world fixture repositories, and documentation.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- Research issue: https://github.com/OWASP/cve-lite-cli/issues/1463
- **Project prerequisite** (set by CVE Lite CLI, not a general GSoC requirement): at least two merged pull requests to CVE Lite CLI before you submit a proposal. A qualifying pull request is linked to an issue and fixes a bug, adds a feature or tests, or improves the documentation; typo-only or formatting-only changes do not count. Start with issues labelled [good first issue](https://github.com/OWASP/cve-lite-cli/labels/good%20first%20issue), and open your pull requests early so there is time for review feedback before the deadline.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))
- Darshan Rajput ([@Darshan3690](https://github.com/Darshan3690))
