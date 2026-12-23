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

[CVE Lite CLI](https://github.com/OWASP/cve-lite-cli) is an OWASP Lab project that scans JavaScript, TypeScript and Python lockfiles for known vulnerabilities and prints the exact command that fixes each one. This project brings those results into the editor: a VS Code extension that runs the scanner, highlights vulnerable dependencies where they are declared in `package.json`, and offers the fix command right there, so developers see the problem while they are working instead of in a CI log later.

The extension runs the CLI and reads its `--json` report rather than importing the scanner as a library. The package exposes no library API, and the JSON report is the stable interface the GitHub Action, the GitHub App and CI pipelines already rely on. This also lets the extension use whichever CLI version the project has installed and keeps scans out of the editor's own process.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- An extension that runs the scanner on the open workspace, on demand and on save of a manifest or lockfile, using the CLI's JSON output.
- Inline diagnostics on the affected dependency lines, with severity, advisory links and a quick action that copies or runs the suggested fix.
- A panel listing all findings, including transitive ones and the parent package that brings each one in.
- Support for multi-folder workspaces and monorepos, tests, and documentation.
- A release published to the VS Code Marketplace.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- Documentation: https://owasp.org/cve-lite-cli/
- Read [CONTRIBUTING.md](https://github.com/OWASP/cve-lite-cli/blob/main/CONTRIBUTING.md) and get at least two pull requests merged before submitting a proposal.
- Run `npx cve-lite-cli . --json` on a project of your own and study the output; it is the extension's data source.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))

### OWASP CVE Lite CLI: interactive dependency graph in the HTML report

#### Explanation of Ideas

The CVE Lite CLI HTML report already lists every finding with its dependency paths and the suggested fix. This project adds an interactive graph view, so a developer can see how a vulnerable package reaches the project, which parent packages bring it in, and which single upgrade clears the most findings.

![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- A graph view in the self-contained HTML report (no server, no external network requests), built from the dependency data the scanner already collects.
- Vulnerable packages and their paths highlighted, with filtering by severity and by direct or transitive dependency.
- Acceptable performance on large monorepos (several thousand packages), for example by collapsing unaffected branches.
- Tests and documentation.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- HTML report documentation: https://owasp.org/cve-lite-cli/docs/html-report
- Background discussion: https://github.com/OWASP/cve-lite-cli/issues/236
- Read [CONTRIBUTING.md](https://github.com/OWASP/cve-lite-cli/blob/main/CONTRIBUTING.md) and get at least two pull requests merged before submitting a proposal.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))

### OWASP CVE Lite CLI: Go modules support

#### Explanation of Ideas

[CVE Lite CLI](https://github.com/OWASP/cve-lite-cli) scans JavaScript, TypeScript and Python lockfiles for known vulnerabilities and prints the exact command that fixes each one. This project adds Go: reading `go.mod` and `go.sum` without building the project, matching every module version against OSV, and giving the same kind of exact fix advice (`go get module@version`, then `go mod tidy`) that the npm and Python paths give today. Background research: https://github.com/OWASP/cve-lite-cli/issues/1463

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)
![Possible for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-possible-yellow)
![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

#### Expected Results

- A Go parser for `go.mod` and `go.sum` that builds the module graph, including indirect dependencies (edges resolved from each dependency's own `go.mod` via the module proxy, no build needed), `replace` and `exclude` directives, and multi-module repositories (`go.work`).
- OSV matching for the Go ecosystem, with findings in the existing text, JSON, SARIF and HTML outputs.
- Fix advice that names the direct dependency to upgrade when the vulnerable module is indirect, and respects `replace` directives.
- `--fix` support for Go where it is safe, with tests on real-world fixture repositories, and documentation.

#### Getting Started

- Repository: https://github.com/OWASP/cve-lite-cli
- Research issue: https://github.com/OWASP/cve-lite-cli/issues/1463
- Read [CONTRIBUTING.md](https://github.com/OWASP/cve-lite-cli/blob/main/CONTRIBUTING.md) and get at least two pull requests merged before submitting a proposal.
- Join `#project-cve-lite-cli` on [OWASP Slack](https://owasp.org/slack/invite).

#### Mentors

- Sonu Kapoor ([@sonukapoor](https://github.com/sonukapoor)), project leader
- Vian Mangal ([@vianmangal](https://github.com/vianmangal))
- Darshan Rajput ([@Darshan3690](https://github.com/Darshan3690))
