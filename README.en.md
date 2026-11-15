<p align="center">
  <img src="assets/room-series-banner-six.png" width="960" alt="The six room-series characters aboard a sailing ship">
</p>

# room series

**Learn cybersecurity fundamentals in your browser.**

[日本語](README.md) · English ｜ [BLUE: learn to defend](#blue-series) · [RED: validate weaknesses](#red-series) · [Offline use](#offline) · [Ask a question or report a problem](#support)

Step-by-step practice with Linux commands, logs, networks, and security investigations. These learning tools run in a browser, including in workplaces where installing software is difficult. Save the HTML files to complete the exercises offline.

**BLUE** covers foundations, detection, and investigation. **RED** uses attack techniques to explore weaknesses, verify impact, and report findings. Both emphasize reasoning from observed evidence.

<a name="blue-series"></a>

## BLUE SERIES — Foundations, detection, and investigation

<img src="assets/blue-series.svg" width="960" alt="BLUE SERIES: foundations, detection, and investigation">

Start with reading logs, then explore commands, network traffic, SOC decisions, and threat hunting. These six existing tools form the BLUE series.

### 1. SOCroom-easy — Your first logs and SOC tasks

Practice reading timestamps, accounts, and outcomes, then searching, cross-checking reference material, and writing a short report. **63 challenges** across beginner, intermediate, and advanced levels. No Linux knowledge required. Japanese and English.

[Open the course](https://retiacole.github.io/socroom-easy/) · [About and source](https://github.com/retiacole/socroom-easy)

### 2. Linuxroom — Commands for investigations

Explore file navigation, reading, searching, aggregation, and pipelines through **121 lessons across 3 levels, covering 49 commands**. Connect operations one at a time and inspect the intermediate results. Japanese and English.

[Open the course](https://retiacole.github.io/linuxroom/) · [About and source](https://github.com/retiacole/linuxroom)

### 3. Logroom — Investigate logs with commands

Search, aggregate, and correlate authentication, web, DNS, and other logs. **10 core cases with 104 questions, 4 preparation questions, and 2 evidence-based exit exercises**, using 61 commands. Work out what happened from the evidence. Japanese, English, and Thai.

[Open the course](https://retiacole.github.io/logroom/) · [About and source](https://github.com/retiacole/logroom)

### 4. pcaproom-easy — Read network traffic

Inspect DNS, TCP, HTTP, and other protocols in a Wireshark-style interface. **54 lessons and 101 questions** help you locate evidence in packets and follow the flow of communication. Japanese and English.

[Open the course](https://retiacole.github.io/pcaproom-easy/) · [About and source](https://github.com/retiacole/pcaproom-easy)

### 5. SOCroom — Investigate, decide, respond, and report

An interface tutorial, **6 guided cases including endpoint isolation and result verification, and 15 cases across 3 difficulty levels**. Combine logs, reference material, and inquiries to support your decisions. Optional untimed and two-case practice modes. Japanese and English.

[Open the course](https://retiacole.github.io/socroom/) · [About and source](https://github.com/retiacole/socroom)

### 6. ThreatHunting-room — Start with a hypothesis

**38 core lessons, an interface tutorial, and an optional independent capstone**. Evaluate evidence, counter-evidence, and visibility gaps. Explain what you found and plan the next investigation or improvement. Japanese and English.

[Open the course](https://retiacole.github.io/threathunting-room/) · [About and source](https://github.com/retiacole/threathunting-room)

### Suggested learning order

If you are unsure where to begin: **SOCroom-easy beginner → Linuxroom beginner → SOCroom-easy intermediate and advanced → Logroom → pcaproom-easy → SOCroom → ThreatHunting-room**.

<details>
<summary>What you will practice at each stage</summary>

1. **SOCroom-easy beginner**: read timestamps, accounts, and outcomes in on-screen logs.
2. **Linuxroom beginner**: practice file navigation, reading, searching, and aggregation.
3. **SOCroom-easy intermediate and advanced**: explore more complex logs and investigations.
4. **Logroom**: search, aggregate, and correlate logs; reason about events from the evidence.
5. **pcaproom-easy**: inspect packet details and follow DNS, TCP, and HTTP exchanges.
6. **SOCroom**: start with the interface tutorial, continue with guided cases, and then try low-difficulty cases to connect investigation, decisions, and reporting.
7. **ThreatHunting-room**: compare hypotheses with logs and counter-evidence, then plan the next hunt or improvement.

</details>

You do not need to finish every exercise before moving on. Skip the beginner Linux lessons if you already know the commands, or start with pcaproom-easy if networking interests you most. Logroom and pcaproom-easy can be taken in either order or alongside each other.

### Related BLUE tools

Alongside the main six courses, explore specific tools and everyday IT investigations.

- **[Wazuhroom](https://retiacole.github.io/wazuhroom/)**: basic SOC workflows using Wazuh. An interface tutorial and 6 investigations connect alert review, investigation, decisions, and reporting. [About and source](https://github.com/retiacole/wazuhroom)
- **[WindowsCLIroom](https://retiacole.github.io/windowsCLIroom/)**: everyday IT troubleshooting with Windows commands. 56 lessons across 5 tracks cover files, PCs, networking, workplace AD environments, and recovery. [About and source](https://github.com/retiacole/windowsCLIroom)
- **[PowerShellroom](https://retiacole.github.io/powershellroom/)**: PowerShell objects and pipelines. 50 lessons across 5 tracks cover CSV/JSON, processes, services, DNS/TCP/HTTP checks, and reporting. [About and source](https://github.com/retiacole/powershellroom)

All three support Japanese, English, and offline use.

### BLUE series brochures

Two-page A4 brochures introduce the six main courses, the suggested learning path, and offline setup, with links and QR codes. They do not include the RED series. See each course's README for its latest content.

[Japanese PDF](brochures/logroom-series-brochure-ja.pdf?raw=true) · [English PDF](brochures/logroom-series-brochure-en.pdf?raw=true)

<a name="red-series"></a>

## RED SERIES — Discovery, validation, and reporting

<img src="assets/red-series.svg" width="960" alt="RED SERIES: discovery, validation, and reporting">

Study attack techniques to understand when a weakness is exploitable and what impact you have actually verified. Distinguish initial access, acquired privileges, and exposed data, then report your findings with evidence.

### First course: pentestroom

<a href="https://retiacole.github.io/pentestroom/"><img src="assets/pentestroom-banner.png" width="960" alt="pentestroom introduction: a RED series banner featuring the red-haired warrior at the right of the shared ship image"></a>

**Observe. Verify. Preserve the evidence. Explain the result.**

A beginner-friendly introduction to penetration testing, with explanations to read as you practice. Available in Japanese and English.

- **Your first Pentest**: confirm the scope, scan ports, inspect services, read a PoC, gain access, verify privileges, and report the findings.
- **8 web vulnerability labs**: SQL injection, command injection, IDOR, path traversal, file upload, authentication and identity verification, SSRF, and XSS. Observe HTTP requests and responses, select evidence, and compare vulnerable and fixed behavior.
- **A practical mission and reflection**: bring records together and choose evidence that supports each conclusion in your report.

Completing BLUE first is optional. Start with pentestroom's own interface tutorial. Characters appear only on introduction pages; the exercise interface uses a restrained design suitable for workplace study.

**[See the introduction](https://retiacole.github.io/pentestroom/) · [Open the exercises directly](https://retiacole.github.io/pentestroom/pentestroom.html)**
[About, source, and offline HTML](https://github.com/retiacole/pentestroom)

More RED learning tools will join this series over time.

<a name="offline"></a>

## Use at work or offline

1. Follow each repository's README to save its offline HTML file.
2. Open the saved HTML in a browser with JavaScript enabled.
3. Check that course's instructions for saving and exporting your progress.

Commands, HTTP exchanges, and investigation interfaces are educational simulations. They help explain the basics; they do not reproduce every command, option, or behavior of a real operating system or professional tool.

<a name="support"></a>

## Questions, problems, and suggestions

**[Ask a question or report a problem](https://github.com/retiacole/retiacole/issues/new/choose)**

Share anything that was unclear, a problem with an exercise, or an idea for improvement in Japanese or English. Choose "Question or suggestion" or "Bug report" and fill in what you know.

Each course's README also links to its own help form. Use the shared link above for questions about the whole series or if you are unsure where to post.

Posting requires a GitHub account. Posts and replies are public, so leave out personal or confidential workplace information. Replies appear on the issue you submit.

## Other projects

[Hanabi simulator](https://retiacole.github.io/hanabi-simulator/) — A 3D fireworks simulator with 10 patterns, gravity, aerodynamic drag, wind, and smoke. [About and source](https://github.com/retiacole/hanabi-simulator)

---

Built with the help of AI (OpenAI Codex).
