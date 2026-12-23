# Kingdom Capitol AI Agents

**9 roles · 5 scheduled ChatGPT tasks · 1 human approver**

I built this workflow to turn my [Azure engineering labs](https://github.com/Blessed2525/Azure-Cloud-Engineering-Labs) into technical posts I can stand behind. It also helps me research career opportunities and review how my content performs.

The key design decision was separating drafting from publishing. A scheduled task can prepare a post and flag a missing attachment. Only I can approve the exact caption, attachment and time for scheduling through Upload-Post.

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
