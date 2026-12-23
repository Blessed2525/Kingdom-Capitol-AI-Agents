![Kingdom Capitol AI Agents](kingdom-banner.png)

![ChatGPT scheduled tasks](https://img.shields.io/badge/ChatGPT-scheduled_tasks-075647?style=flat-square) ![Upload-Post](https://img.shields.io/badge/Upload--Post-LinkedIn-075647?style=flat-square) ![Human approval required](https://img.shields.io/badge/Publishing-human_approval-E1BD72?style=flat-square)

# Kingdom Capitol AI Agents

**9 roles · 5 scheduled ChatGPT tasks · 1 human approver**

I built this workflow to turn my [Azure engineering labs](https://github.com/Blessed2525/Azure-Cloud-Engineering-Labs) into technical walkthroughs, architecture notes and troubleshooting stories. It also helps me research career opportunities and review engagement.

I keep publishing separate from drafting. I review the exact caption, attachment and time before scheduling a post through Upload-Post. If a submission times out, I check the queue before retrying to avoid posting twice.

## Who does what

Each box below represents one scheduled task. The lines group responsibilities under my review. The tasks run on timers and may need a manual handoff.

```mermaid
flowchart TB
    J["Justin · Final approval"] --- K["King’s Hand · Morning brief<br/>Chancellor · Analytics<br/>Strategist · Weekly plan"]
    K --- A["Archivist · Lab evidence<br/>Scout · Open roles<br/>Ambassador · Contacts"]
    K --- S["Scribe<br/>Draft captions"]
    K --- T["Sentinel<br/>Check technical claims"]
    K --- H["Herald<br/>Prepare approval package"]
    classDef owner fill:#E4C174,color:#102D25,stroke:#BB903A
    classDef task fill:#073D32,color:#FFFFFF,stroke:#C8A868
    class J owner
    class K,A,S,T,H task
```

## How a lab becomes four posts

```mermaid
flowchart TD
    A[Lab notes and GitHub evidence] --> B[Scribe drafts four posts]
    B --> C[Sentinel checks technical claims]
    C --> D[Herald assembles review package]
    D --> E{Human review}
    E -->|Revise| B
    E -->|Hold| F[Wait for evidence]
    F --> C
    E -->|Approve| G[Check account and duplicates]
    G --> H[Schedule through Upload-Post]
    H --> I[Verify queue entries]
    I --> J[Check LinkedIn publication after launch]
```

The arrows show the intended review process. Tasks run on timers and may need a manual handoff if earlier results are unavailable.

## First use case

An Azure static website returned `PublicAccessNotPermitted`. Switching from the blob URL to the website endpoint resolved that error. A blank page then exposed a second problem, a zero-byte HTML file. The workflow separates those observations from a proposed future improvement, checking the file in GitHub Actions before deployment.

I verified four distinct entries in the scheduling queue for this lab. Publication and engagement require separate evidence.

## Explore the project

| Guide | What it covers |
| --- | --- |
| [Role directory](agents/README.md) | How nine responsibilities fit into five tasks |
| [Operating workflow](docs/workflow.md) | Timing, handoffs and recovery |
| [Security and privacy](docs/security.md) | Approval boundaries and media checks |
| [Lab 01 example](examples/lab-01.md) | Evidence, review decisions and acceptance tests |
| [Roadmap](docs/roadmap.md) | Proposed Azure implementation |

## Implementation status

This repository documents a working ChatGPT and Upload-Post configuration. The scheduled tasks run outside GitHub. Cloning this repository does not activate them or connect a social account. Private instructions, credentials and operational records are excluded.
