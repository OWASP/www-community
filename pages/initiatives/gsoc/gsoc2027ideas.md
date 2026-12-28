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


### OWASP legacy2mcp

#### Explanation of Ideas

OWASP legacy2mcp scans existing codebases and connects legacy systems to AI agents through MCP. It supports 12 technologies: Python, JavaScript, TypeScript, Java, Kotlin, Scala, Elixir, Ruby, Perl, ColdFusion, Classic ASP and Oracle PL/SQL. This project adds a C#/.NET analyzer that finds entry points and flags read and write risk conservatively.

#### Expected Results

- A C# analyzer with ASP.NET entry point detection, conservative risk labels, regression tests and documentation

#### Getting Started

- Read the [README and CONTRIBUTING guide](https://github.com/OWASP/legacy2mcp)
- Say hello in #project-legacy2mcp on OWASP Slack
- You should know Python and the basics of C#/ASP.NET

#### Mentors

- Balaji Venkatasubramaniyar (balaji.venkatasubramaniyar@owasp.org)
