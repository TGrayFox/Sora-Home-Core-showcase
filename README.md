![Sora Home Core — EKN8XT project cover](assets/preview.svg)

# Sora Home Core

**Local AI assistance with private household data kept private.**

[Overview](#project-overview) · [Architecture](#system-architecture) · [Screenshot](#authentic-application-screenshots) · [Validation](#testing-and-validation) · [Roadmap](#future-roadmap)

## Project overview

Sora Home Core is a private household assistant with profile, reminder and family-media modules, local-model integration and Android-related sources. The current MSI screenshots show the main interface and a memory editor with synthetic notes.

This is a documentation showcase. The original application remains private; no executable application, private source history or production configuration is distributed here.

## Project vision and objectives

Explore household assistance using a local language model while treating profile access, reminders, optional online services and device integration as separate engineering boundaries.

## Key features

| Area | Implemented state and evidence boundary |
| --- | --- |
| Profile and first-run setup | Implemented in the reviewed source; the current MSI capture shows a separate memory-editing workflow. |
| Household reminders and family-media modules | Present in source; no private household content is included. |
| Local-model integration | Ollama integration is present; this showcase does not claim a successful model conversation. |
| Android integration | Capacitor sources are present; device acceptance remains separate. |
| Project path and content-hash checks | Selected lexical path checks and hashes exercised by an isolated synthetic suite. |

## Technology stack

**Next.js** · **TypeScript** · **Ollama** · **Drizzle** · **Capacitor**

These technologies describe the reviewed project, rather than a claim of independent mastery or a list of earned qualifications.

## System architecture

Web and Android-facing modules use application routes with data and model bindings. The reviewed source contains local application storage, Drizzle-related database tooling and a reminder worker. The diagram deliberately distinguishes local-model access from optional online or push services; a local model alone does not make the entire application offline.

![Sora Home Core conceptual component overview](assets/architecture.svg)

```mermaid
flowchart LR
  WEB["Web interface"] --> API["Next.js application routes"]
  ANDROID["Android / Capacitor sources"] -.-> API
  API --> STORE["Private application data"]
  API --> MODEL["Ollama / local model adapter"]
  API -.-> OPTIONAL["Optional online / push services"]
```

[Architecture notes and integration boundaries](docs/architecture.md)

## Authentic application screenshots

![Sora Home Core overview in offline mode](assets/screenshots/1.png)

*Sora Home Core overview in offline mode.*

![Memory editor with synthetic preferences and a sample project](assets/screenshots/2.png)

*Memory editor with synthetic preferences and a sample project.*

Captured on the MSI on 17 December 2026 using original application client assets and synthetic API responses in an isolated offline browser. Connection indicators describe the fixture environment. No live model, tool execution, persistence or delivery was tested. The German application interface remains unchanged.

[Current MSI project update](docs/msi-project-update.md) · [Capture provenance](docs/screenshots.md)

## My role and contributions

I define the private product and presentation goals. I selected Sora as a career reference while requiring family information to remain protected. Implementation contributions to the server, Android wrapper and model integration need specific evidence; tool usage alone does not establish independent mastery.

The application is developed with AI assistance. This presentation does not attribute every line of code to me or infer independent authorship from a commit author name. I discuss implementation contributions through concrete changes, the reasoning behind them and the checks performed.

## AI-assisted development

I use ChatGPT and Codex for planning, implementation support, debugging and test work. The audit runs quoted below and the preparation of this documentation were carried out by Codex. My product decisions, AI-generated implementation work and independently evidenced contributions are described separately.

## Technical challenges and solutions

### Explaining where data can travel

Separate local storage and model paths from optional online integrations rather than claiming universal offline operation.

### Restricting project-file access

Use reviewed lexical path rules and content hashes, while treating symlinks and authorization as additional concerns.

### Presenting household software without household data

Use the current interface with synthetic notes; retain personal profiles, schedules, chats and push subscriptions outside the showcase.

## Testing and validation

The following are recorded results from earlier local reviews, **not new full-application runs for this showcase**. The private implementation is not shipped with this repository, so these results cannot be reproduced from this documentation alone.

| Check | Recorded result | Scope |
| --- | --- | --- |
| Production build | Passed | Earlier private review |
| Contract tests | 7 passed | Earlier private review |
| ESLint | 0 errors; 15 warnings | Earlier private review |
| Path/hash extraction | 4 passed | Phase 3 isolated synthetic tests |

[Validation scope and limitations](docs/validation.md)

## Current development status

The MSI handoff describes a working tree with substantial uncommitted changes. Its HEAD alone does not identify all captured client code. Earlier private-review test results in this README are historical and are not validation of the current MSI working tree.

The application is functional and continuously developed according to Eric’s confirmed report. Technical acceptance and production readiness are separate assessments.

Dependency security findings remain open. Lexical path tests do not provide a complete symlink or authorization boundary. Reminder delivery, push behavior, model interaction and Android workflows have not been independently accepted through this presentation. The MSI capture shows the memory editor; scheduled reminder delivery is a separate workflow.



## Future roadmap

These are proposed next steps, not completed features or release commitments.

- Address dependency findings through focused updates and regression checks.
- Validate reminders across time zones, retries and missed deliveries using synthetic data.
- Accept model, push and Android flows separately.
- Expand path-access review beyond lexical checks.

## About and links

**Eric Klauß — Aspiring Software Engineer | Full-Stack Development & AI Integration**

[Portfolio](https://ekn8xt.com) · [LinkedIn](https://www.linkedin.com/in/eric-klauss) · [GitHub](https://github.com/TGrayFox) · [WBS learning work](https://github.com/lane26independentmovies-gif)

## License and credits

No software or media license has been assigned to this showcase. Public availability alone does not grant reuse rights. Application imagery and any visible third-party marks remain subject to their respective rights. The original application interface is retained; the project cover and architecture graphics were prepared specifically for this presentation.
