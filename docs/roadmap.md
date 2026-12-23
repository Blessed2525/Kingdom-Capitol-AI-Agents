# Azure roadmap

The current workflow uses scheduled ChatGPT tasks, human review and Upload-Post. The ideas below are future engineering work.

| Proposed milestone | How to demonstrate it |
| --- | --- |
| Model review decisions in code | Run the [acceptance scenarios](../examples/lab-01.md) against fictional inputs |
| Prototype an Azure Function with Azure Storage | Replaying the same mock event produces one draft record |
| Add managed identity and Key Vault | Demonstrate access to a test secret without printing its value |
| Add Azure Monitor and Application Insights | Detect a simulated failed handoff without logging private content |
| Define the sandbox with Terraform | Review a plan, deploy in a test environment and verify cleanup |

Keep the prototype disconnected from live publishing until approval and duplicate checks have been tested.

[Project overview](../README.md)
