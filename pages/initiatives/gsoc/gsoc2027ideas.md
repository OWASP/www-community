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

#### Go-based Linux Security Labs and Process Isolation

##### Explanation of Ideas

Build a new Go-based vulnerable application from scratch for the OWASP VulnerableApp ecosystem, following the existing VulnerableApp-facade contracts for integration. The application will provide hands-on, LeetCode-style Linux security challenges and implement its own execution and process-isolation engine using Linux primitives such as namespaces, cgroups, seccomp, capabilities, and filesystem isolation.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)

![Difficulty: Hard](https://img.shields.io/badge/difficulty-hard-red)

##### Expected Results

- A new Go-based vulnerable application built from scratch.
- Compatibility with the existing VulnerableApp-facade contracts.
- A Go-based execution and process-isolation engine.
- Practical Linux security challenges with automated tests.
- Resource limits, execution timeouts, process lifecycle management, and reliable cleanup.
- Docker-based deployment and documentation.

##### Getting Started

- [Project discussion](https://github.com/orgs/SasanLabs/discussions/1063)
- [OWASP VulnerableApp](https://github.com/SasanLabs/VulnerableApp)
- [VulnerableApp-facade](https://github.com/SasanLabs/VulnerableApp-facade)
- [Facade Schema](https://github.com/SasanLabs/facade-schema)

##### Mentors

[Karan Preet Singh Sasan](https://github.com/preetkaran20)

#### Standardizing and Extending Security Benchmarking Capabilities

##### Explanation of Ideas

Standardize and extend the existing VulnerableApp security benchmarking capabilities into an independent, reusable platform that can evaluate multiple applications and security-testing tools. The project will improve SAST and DAST execution, support both vulnerable and secure scenarios to measure detection rates and false positives, centralize ground-truth classification, and improve benchmark discovery, execution, analytics, and reporting. The architecture should also support future integration with LLMForge and other security-testing applications without forcing them into traditional SAST/DAST workflows.

![Preferred for "Large" GSoC 2027 project](https://img.shields.io/badge/large%20size%20(~350h)-preferred-green)

![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

##### Expected Results

- An independent, extensible benchmarking repository with standardized benchmark and finding schemas.
- Reusable execution and integration workflows for SAST and DAST tools across multiple applications.
- Support for evaluating both vulnerable and secure scenarios, including false-positive measurement.
- Centralized ground truth, vulnerability classification, and equivalence handling.
- Improved endpoint discovery and scenario preparation, including authentication and session prerequisites.
- Enhanced analytics and reporting for detection rates, false positives, vulnerability coverage, and execution time.
- An extensible architecture that can accommodate LLMForge and other security-testing applications.

##### Getting Started

- [Project discussion and architectural questions](https://github.com/orgs/SasanLabs/discussions/1062)
- [OWASP VulnerableApp](https://github.com/SasanLabs/VulnerableApp)
- [OWASP LLMForge](https://github.com/SasanLabs/LLMForge)

Contributors should start by understanding the existing benchmark implementation and its limitations, then work with mentors to prioritize the initial platform architecture and migration strategy.

##### Mentors

- [Viko Andri Bastian Manurung](https://www.linkedin.com/in/vikoabastian/) ([vianbas](https://github.com/vianbas))
- [Karan Preet Singh Sasan](https://github.com/preetkaran20)

#### Intentionally Vulnerable Models and Model-Level Security Research

##### Explanation of Ideas

Develop intentionally vulnerable small language models to demonstrate and evaluate security weaknesses originating from training data, fine-tuning, and model artifacts. The initial focus will be on training-data memorization and PII leakage, using synthetic datasets and lightweight fine-tuning techniques. The resulting model variants and experiments will complement LLMForge by enabling reproducible evaluation of model-level vulnerabilities.

![Preferred for "Medium" GSoC 2027 project](https://img.shields.io/badge/medium%20size%20(~175h)-preferred-green)

![Difficulty: Medium](https://img.shields.io/badge/difficulty-medium-orange)

##### Expected Results

- A lightweight and reproducible pipeline for fine-tuning small open-weight language models.
- Synthetic datasets containing fictional personal information and deliberately poisoned examples.
- Clean and intentionally vulnerable model variants demonstrating PII memorization and training-data backdoors.
- Evaluation scripts to measure PII extraction, memorization, and trigger-based backdoor behavior.
- Comparative evaluation of clean and vulnerable models under different attack conditions.
- Documentation covering experiment setup, hardware requirements, results, limitations, and possible mitigations.
- Integration points for registering and evaluating model variants through LLMForge.

##### Getting Started

- [Project discussion](https://github.com/orgs/SasanLabs/discussions/1064)
- [OWASP LLMForge](https://github.com/SasanLabs/LLMForge)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index)
- [Hugging Face PEFT (LoRA and parameter-efficient fine-tuning)](https://huggingface.co/docs/peft/index)
- [Hugging Face Datasets](https://huggingface.co/docs/datasets/index)
- [PyTorch documentation](https://pytorch.org/docs/stable/index.html)

**Hardware Requirements**

The experiments should be designed to run on commonly available personal computers rather than requiring high-end hardware.

- **RAM:** Target a maximum memory requirement of 16 GB for the core experiments.
- **GPU:** GPU acceleration may be used where available, but the core experiments should be designed to work on resource-constrained systems. Contributors may use Apple Silicon or compatible NVIDIA GPUs.
- **Storage:** Allow approximately 30–50 GB for model files, datasets, checkpoints, and experiment artifacts.

Use small open-weight models, quantization, and parameter-efficient fine-tuning techniques such as LoRA/PEFT to keep resource requirements manageable. Training large foundation models from scratch and requiring high-end GPUs are out of scope.

Contributors should start by exploring small open-weight models and lightweight fine-tuning techniques, then implement controlled experiments using synthetic data. The initial implementation should prioritize PII leakage and training-data backdoors; other model-level vulnerabilities can be explored as extensions.

##### Mentors

[Karan Preet Singh Sasan](https://github.com/preetkaran20)

*Note: We expect to take on at most two of these three ideas, depending on proposals and mentor availability.*
