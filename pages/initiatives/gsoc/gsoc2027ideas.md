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

### [OWASP VulnerableApp](https://owasp.org/projects/vulnerableapp)

OWASP VulnerableApp is an open-source ecosystem of intentionally vulnerable applications designed for hands-on security learning, security-tool benchmarking, and security research. 

#### Go-based Linux Security Labs and Process Isolation

##### Explanation of Ideas

Build a Go-based application integrated with the existing VulnerableApp ecosystem through the VulnerableApp-facade contracts, providing a LeetCode-style platform for executing arbitrary code and commands in disposable Linux container. The platform will introduce progressively hardened execution levels, starting with a permissive environment within an isolated container and incrementally restricting filesystem access, process visibility and interaction, network connectivity, and resource consumption. Users will be able to experiment with these restrictions and understand how Linux security mechanisms such as namespaces, cgroups, seccomp, capabilities, and filesystem isolation enforce execution boundaries.

The project will also develop a reusable, configurable process-isolation engine that can eventually support safely executing untrusted code, security experiments, and agentic AI workloads within the OWASP VulnerableApp ecosystem, including LLMForge.

**Tech stack:** Go, Linux, Docker, Lua (Small tweaks in VulnerableApp Facade), HTML, JavaScript, and CSS.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)

![Difficulty: Hard](https://img.shields.io/badge/difficulty-hard-red)

##### Expected Results

- A new Go-based application integrated into the OWASP VulnerableApp ecosystem and compatible with the existing VulnerableApp-facade contracts.
- A code-execution environment supporting user-submitted code and commands in Linux environments.
- Multiple progressively hardened security levels, each introducing specific isolation restrictions and demonstrating their impact on code execution.
- A reusable process-isolation engine supporting configurable security policies using Linux namespaces, cgroups, seccomp, capabilities, and filesystem restrictions.
- Isolation between users and execution workloads, including protection of host processes, filesystems, system resources, and the other VulnerableApp containers.
- Resource limits, execution timeouts, process lifecycle management, and reliable cleanup.
- Docker-based deployment, integration documentation, and examples.
- Stretch: Automated tests validating isolation boundaries and enforcement of security restrictions.

##### Getting Started

- [Project discussion](https://github.com/orgs/SasanLabs/discussions/1063)
- [OWASP VulnerableApp](https://github.com/SasanLabs/VulnerableApp)
- [VulnerableApp-facade](https://github.com/SasanLabs/VulnerableApp-facade)
- [Facade Schema](https://github.com/SasanLabs/facade-schema)
- Say hello in our [OWASP Slack channel](https://owasp.slack.com/archives/C010GGUT7M1)

##### Mentors

- [Karan Preet Singh Sasan](https://github.com/preetkaran20) - Project Lead


#### Standardizing and Extending Security Benchmarking Capabilities

##### Explanation of Ideas

Standardize and extend the existing VulnerableApp security benchmarking capabilities into an independent, reusable platform that can evaluate multiple applications and security-testing tools. The project will improve SAST and DAST execution, support both vulnerable and secure scenarios to measure detection rates and false positives, centralize ground-truth classification, and improve benchmark discovery, execution, analytics, and reporting. The architecture should also support future integration with LLMForge and other security-testing applications without forcing them into traditional SAST/DAST workflows.

**Tech stack:** Java (Benchmarking platform), Docker, Python (Scripting in Github Actions), HTML, JavaScript and CSS.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)

![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

##### Expected Results

- An independent, extensible benchmarking platform with standardized benchmark, ground-truth, and finding schemas.
- Reusable execution and integration workflows for SAST and DAST tools across multiple applications, including LLMForge.
- Improved endpoint discovery to expose benchmark metadata in greater depth and Scenario preparation that explicitly defines and handles step-by-step authentication and session prerequisites.
- Support for evaluating both vulnerable and secure scenarios to measure detection rates alongside false positives.
- Reproducible benchmark runs that capture application, scanner, ruleset, and configuration versions.
- Stretch: Analytics and reporting views to track coverage, missed findings, false positives, and trends across versions, plus updated workflows using the new schema.
- Stretch: Rewrite or migrate legacy benchmarking components into a unified, standalone service architecture.

##### Getting Started

- [Project discussion and architectural questions](https://github.com/orgs/SasanLabs/discussions/1062)
- [OWASP VulnerableApp](https://github.com/SasanLabs/VulnerableApp)
- [OWASP LLMForge](https://github.com/SasanLabs/LLMForge)
- [Existing benchmarks](https://github.com/SasanLabs/VulnerableApp/tree/master/benchmarks) and [AnalyticalEngine](https://github.com/SasanLabs/AnalyticalEngine), which turns their results into a dataset
- Say hello in our [OWASP Slack channel](https://owasp.slack.com/archives/C010GGUT7M1)

Contributors should start by understanding the existing benchmark implementation and its limitations, then work with mentors to prioritize the initial platform architecture and migration strategy.

##### Mentors

- [Viko Andri Bastian Manurung](https://github.com/vianbas)
- [Karan Preet Singh Sasan](https://github.com/preetkaran20) - Project Lead

