> 🌐 Language: [日本語](../ja/2027-keywords-and-fsx-for-ontap.md) | **English**

# 2027 keywords, and where Amazon FSx for NetApp ONTAP can solve a problem
> Last verified: 2027-01-02
This document collects the keywords expected to be discussed in 2027 from public sources. For manufacturing and automotive sites that collect data from the edge to the cloud, it sets out **under which conditions Amazon FSx for NetApp ONTAP (FSx for ONTAP) can solve which problem**. It is material for a decision, not a proposal template. **Conditions where another option fits better** are in the same tables.

## Conclusion
- **The 2027 discussion has moved from model capability to the data and environments an agent can touch.** Gartner's 2027 strategic technology trends list AI context platforms, AI agent identity, world models and sovereign tech. AWS's Werner Vogels names sovereignty as a non-functional requirement and agent-driven adversarial testing in every phase of development.
- **FSx for ONTAP fits when four conditions overlap.** (1) The source data already exists as NFS / SMB files at a plant or edge site. (2) You want to fix the data per version and branch it per experiment. (3) You want to limit what an agent reads by both file permissions and agent identity. (4) You want to keep the data's location movable across Regions and on-premises.
- **When the conditions do not overlap, another option fits.** If the source data is already Amazon S3 objects, S3 versioning or Amazon S3 Tables need fewer parts. If training read throughput is the main concern, a parallel file system such as FSx for Lustre is a candidate.
- **The measured range is limited.** The FSx for ONTAP measurements below are quoted from the sibling repository (Adoption Playbook). This repository adds no new measurements. Preview features are marked as such.

## Scope and sources
Research date: 2027-01-02. I read these public sources in full.

| Source | Published | Used for |
|---|---|---|
| [Gartner, top strategic technology trends for 2027](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027) | 2026-10-20 | Keyword list (10 items) |
| [Werner Vogels, Tech predictions for 2027 and beyond](https://allthingsdistributed.com/2026/11/tech-predictions-for-2027-and-beyond.html) | 2026-11-24 | Keyword list (5 items) |
| [Physical AI at AWS re:Invent 2026: the recap](https://aws.amazon.com/blogs/physical-ai/physical-ai-at-aws-reinvent-2026-the-recap/) | 2026-12 | Availability (generally available, preview) |
| A Zenn article, "2027 will be the first year of Applied AI and Anything Factory" (Japanese) | 2027-01 | One personal view: the layers of an autonomous agent, and the lack of environments to try things in |
| [EU Cyber Resilience Act overview page](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act) | Updated 2026-11-23 | Application dates |

The Zenn article is the personal view of an AWS solutions architect who covers the automotive industry. This document does not treat its claims as fact. It uses only one point: non-software work is not automated yet because there is no environment to try things in.

Availability uses three labels.

| Label | Meaning |
|---|---|
| Supported today | Official documentation or an announcement states general availability |
| Public preview | Officially stated to be in preview |
| Conceptual | A configuration idea with no official backing |

## Keyword list and relevance to this project
This project is a reference architecture that brings data from the edge (Raspberry Pi, SORACOM) to AWS for analytics and AI at manufacturing and automotive sites. Relevance is judged by **whether the keyword affects the layer where data is stored**.

| Keyword | Source | Relevance to this project | Treatment |
|---|---|---|---|
| Environments to try things in (sandbox, simulation), world models | Zenn article, Gartner (World Models), re:Invent Physical AI | Strong. Sensor and video data from the site becomes the input of the test environment | Deep dive 1 |
| AI context platforms | Gartner, AWS Context (generally available) | Strong. Procedures, drawings and reports sit on site file shares | Deep dive 2 |
| AI agent identity | Gartner, IAM for agents (preview), AWS Greenlight (preview) | Strong. Who may see which plant document differs by person | Deep dive 3 |
| Agent memory | Vogels (the memory passage in Computing returns to biology) | Medium. The relation between long-term records and the original data must be decided | Deep dive 4 |
| Sovereignty as a non-functional requirement | Vogels, Gartner (Sovereign Tech), AWS AI Factories | Strong. Plant data is often bound by location rules | Deep dive 5 |
| Every system defends itself (adversarial testing), autonomous exposure remediation | Vogels, Gartner (Autonomous Exposure Remediation) | Medium. It needs copies of data for attack tests, and recovery records | Deep dive 6 |
| Large quantitative models (LQM), speech reasoning models | Gartner | Weak. Does not change where data is stored | Out of scope |
| Agent coding harness, disposable applications | Gartner | Weak. About the development process more than the data layer | Out of scope |
| Biological computing, brain-computer interfaces | Vogels, Gartner (Wetware as a Service) | Weak. Does not affect 2027 storage decisions | Out of scope |
| New compute for training and inference (Trainium4, P7) | re:Invent recap | Weak. A compute topic, separate from the storage choice | Out of scope |

## Selection flow
When a keyword comes up, first check what form the data is in now and where it is.

```mermaid
flowchart TD
    A[There is data to give to an agent or AI] --> B{What form is the data in now}
    B -->|Amazon S3 objects| C[Check whether S3 versioning or S3 Tables is enough]
    B -->|NFS / SMB files| D{Is the problem versions, branching, permissions or location}
    B -->|"Block, LUN"| E[File and S3 APIs cannot read it. Decide the block recovery method first]
    D -->|Versions and branching| F[Consider Snapshot and FlexClone]
    D -->|What is read| G[Consider S3 Access Points policies]
    D -->|Location and movement| H[Consider SnapMirror and backup copies]
    D -->|Training read speed| I[Compare with other options such as a parallel file system]
```

## Deep dive 1: Environments to try things in (sandbox, simulation, world models)
**The point.** The Zenn article attributes the lack of automation in non-software work to the absence of an environment where you can try things repeatedly and roll back. The re:Invent recap says DoorDash runs regression tests against about 5.5 million scenarios, cutting a two-week validation to about two and a half days. Gartner lists world models as the basis for an agent to predict outcomes before it acts.

**The problem in manufacturing and automotive.** You want to run the same input, taken from site sensors, camera video and inspection images, through AI many times. Copying the data each time costs time and capacity. A test run must not rewrite production data.

| Condition | Problem | What FSx for ONTAP does | When another option fits |
|---|---|---|---|
| Source data is on a plant NFS / SMB share | Fix a version to rerun an experiment on the same input | Take a Snapshot per dataset version and record its name and UUID | Source data is in S3 and versioning is enough |
| Several experiments run in parallel | Each experiment needs its own writable copy | Create a FlexClone per experiment. It can be created from the Amazon FSx API and CloudFormation (announced 2026-11-23) | The number of experiments approaches the volume-count quota |
| The agent runs outside a VPC | Give it the experiment copy only | Attach S3 Access Points to the clone and hand over only the alias | The agent's runtime has a route that mounts files directly |

**Measurements in the Adoption Playbook.** A clone created in the console appeared in the API about 7 seconds after the click, and S3 Access Points became usable about 93 seconds later in one observation (2026-11-22, `ap-northeast-1`, first-generation single-AZ). Created through the API, it appeared in the listing within 1.4 seconds of the request (2026-12-20, six runs). Created with the ONTAP CLI or REST API, observations ranged from several hundred to over a thousand seconds. Details: [the wait before a clone is attached to S3 Access Points](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/a-console-clone-attaches-s3-access-points-in-minutes.md) (Japanese only) and [reproducing research datasets for agents](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/en/domains/data-utilization/notes/reproducible-research-datasets-for-agents.md).

**Constraints (stated symmetrically).** While a clone exists, the parent volume and the source Snapshot cannot be deleted. Splitting a clone from its parent needs capacity for the clone itself. A clone is a volume, so it counts against the per-file-system volume quota. The quota is on the [Quotas page](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/limits.html), and some values change only when S3 Access Points are used.

**Relation to the edge.** Placing ONTAP at the plant and aggregating into FSx for ONTAP with SnapMirror is the data-aggregation layer that [Pattern 07: Digital twin](aws-patterns/07-digital-twin.md) and [Pattern 09: Edge agentic AI](aws-patterns/09-edge-agentic-ai.md) assume. Neither pattern has an implementation in this repository.

## Deep dive 2: Context for agents (AI context platforms)
**The point.** Gartner says that without a context layer, organizations face over-privileged agents, compliance failures and wasted tokens. AWS Context is generally available (Supported today) and brings in metadata from S3, Amazon Redshift, Amazon Aurora and others through the AWS Glue Data Catalog.

**The problem in manufacturing and automotive.** Terms such as asset IDs, fault codes and uptime definitions are scattered across site procedures and spreadsheets. You want agents to share one definition.

| Condition | What FSx for ONTAP does | Range checked | When another option fits |
|---|---|---|---|
| Documents and CSV files are already on FSx for ONTAP | Without copying, build a Glue table on an S3 Access Points alias and let AWS Context read it | 2026-12-04, `us-east-1`, one CSV. `ExecuteSql` and `AgenticRetrieve` returned the correct totals | The data is in an S3 bucket from the start |
| You want documents in AWS Context as knowledge | Send documents and ACLs through a custom connector | 2026-12-23, `us-east-1`. The ACL uses the user's email address, and ONTAP file ACLs are not read | You must carry file ACLs over as they are (it did not work at this point) |

**Constraints.** AWS Context is offered in three Regions, and Tokyo returned "not enabled" (2026-12-04). The S3 connector of a Managed Knowledge Base could not read an S3 Access Points alias. Details: [routes from outside a VPC to the data](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/agent-access-routes-after-reinvent-2026.md) (Japanese only) and [routes from FSx for ONTAP documents into AWS Context](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/ja/domains/data-utilization/notes/aws-context-paths-from-fsx-for-ontap.md) (Japanese only).

## Deep dive 3: Agent identity and permissions
**The point.** Gartner predicts that by 2028, 25% of enterprise security breaches will trace back to AI agent abuse. At re:Invent, IAM for agents (Public preview), which gives each agent its own identity, and AWS Greenlight (Public preview), which checks an agent's action before it runs, were introduced.

**The problem in manufacturing and automotive.** Design drawings and quality records are visible to different people by department and supplier. If an agent searches everything with one credential, that distinction disappears.

| Condition | What FSx for ONTAP does | Range checked | When another option fits |
|---|---|---|---|
| Limit what is readable per agent | Write the agent identity (`aws:OriginIdentity/Subject`) as a condition in the S3 Access Points policy | 2026-12-04, `us-east-1`, once. Allow and deny worked, and the control (a runtime without an identity) was denied. IAM for agents is in Public preview | You need authorization per user (per person) |
| Authorize per user through S3 Access Points | Did not work | S3 Access Grants cannot register an access point as a location, and credentials vended by Lake Formation could not read an access point | With the data in a regular S3 bucket, S3 Access Grants and Lake Formation work (the control in the same study succeeded) |

**Authorization has two layers.** With S3 Access Points, besides the IAM permission, the file system user attached to the access point must have permission on the file. Details: [S3 Access Points compatibility and constraints](s3ap-compatibility-matrix.md).

## Deep dive 4: Agent memory and forgetting
**The point.** Vogels describes agents that keep useful experience without letting old context bury new work, by ranking memories, compressing older records and removing details that no longer help.

**The problem.** Even with memory split into short-term, long-term and original data, a "forget" step that only deletes the original file leaves copies in Snapshots, backups and clones.

**When FSx for ONTAP is involved.** When the original data sits on FSx for ONTAP, a measurement showed a deleted file was still readable through S3 Access Points while a Snapshot remained. A forgetting rule must include the Snapshot retention period and the presence of clones. How to define the rule is in [agent memory in three tiers](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/en/domains/data-utilization/notes/agent-memory-tiers-and-forgetting.md).

**When another option fits.** If most memory fits in a dedicated memory service such as AgentCore Memory and there are few original files, FSx for ONTAP has little role. Section 4 of [Agentic AI on AWS](agentic-ai-on-aws.md) covers the difference between memory and storage.

## Deep dive 5: Sovereignty and rehearsing a move
**The point.** Vogels treats sovereignty as a non-functional requirement decided at design time: where data lives, who holds the keys and which model touches the data. He also says to keep the ability to move between Regions and models and to rehearse that move like failover. At re:Invent, AWS AI Factories were introduced, which run Claude and OpenAI models in a customer's own data center through Amazon Bedrock APIs.

**The problem in manufacturing and automotive.** Vehicle and plant data has its location fixed by national rules or contracts with partners. If sovereignty is set too strictly, you lose cost, resilience and access to new features.

| What to decide | What FSx for ONTAP does | Range checked |
|---|---|---|
| Data location and copy destinations | Copy backups (`CopyBackup`, AWS Backup) to another Region or account. Replicate to another file system with SnapMirror | A backup copy and restore from Tokyo to Osaka was confirmed on real infrastructure in 2026-08 (Adoption Playbook). `CopyBackup` copies only within an AWS partition (AWS documentation). The first SnapMirror transfer from Tokyo to Osaka has not been measured |
| Key management | Choose a customer managed key or an AWS managed key when the file system is created. It cannot be changed later (`KmsKeyId` in CloudFormation is Replacement) | Backups of a file system encrypted with an AWS managed key are not copied to a logically air-gapped vault (AWS documentation). External key store keys and NVE behavior have not been checked |
| Keep data both on-premises and on AWS | Combine ONTAP at the plant with FSx for ONTAP | The [IoT Greengrass and FlexCache integration](iot-greengrass-flexcache-integration.md) in this repository holds the design |

**This section is not a legal, compliance or regulatory judgment.** How to set the sovereignty axes is in [decide sovereignty per workload as a non-functional requirement](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/en/domains/security-governance/notes/sovereignty-as-a-non-functional-requirement.md).

**Dates that can be confirmed.** The main obligations of the EU Cyber Resilience Act apply from 2027-12-11, and the reporting obligations from 2026-09-11 ([EU overview page](https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act), updated 2026-11-23). For the EU AI Act, a deferral agreed in 2026-05 is reported to move high-risk dates to 2027-12-02 and 2028-08-02. For the EU AI Act dates, I read only summaries of search results and did not confirm the full text (reason: time).

## Deep dive 6: Autonomous defense and data protection
**The point.** Vogels says that in 2027, an organization's own agents will attack copies of its whole environment hundreds of times before anything reaches production. Gartner lists Autonomous Exposure Remediation, which automates finding, prioritizing and patching vulnerabilities.

**The problem.** Attack tests need a copy of production-like data. The copy must not rewrite production, and it must be removable with certainty after the test.

**When FSx for ONTAP is involved.** As in deep dive 1, FlexClone gives a writable copy of production-like data that can be deleted after the test. Snapshots for ransomware readiness and recovery-point verification are covered by the sibling repository [Cyber Resilience Patterns](https://github.com/Yoshiki0705/FSx-for-ONTAP-Cyber-Resilience-Patterns).

**Caution.** Irreversible features such as SnapLock and snapshot locking prevent volume deletion until the retention period ends. This document does not propose running them.

## OT/IT security considerations
- Limit the route by which an agent reads plant data to clones and aliases on the IT side, separate from the control network. Network boundaries are in [Security design](security-design.md).
- A sandbox such as Strands Box is a software control on the agent. It does not replace the safety functions of the robot or equipment itself (the re:Invent recap says the same).
- Operations that change equipment settings are irreversible. Do not run them on test copies.

## Staged adoption order
1. Confirm the form of the source data (file, object, block). Use the selection flow above to judge whether FSx for ONTAP remains a candidate.
2. Let one analytics service read existing files through an S3 Access Points alias ([Pattern 01](aws-patterns/01-edge-ai-bedrock.md)).
3. Take a Snapshot per dataset version and record its name and UUID.
4. Create a clone per experiment and hand only the clone's S3 Access Points alias to the agent.
5. Narrow the access point policy by agent identity. Do not make preview features a production prerequisite.
6. When location and movement requirements appear, design copy destinations and move rehearsals.

## Common misunderstandings

| Misunderstanding | What is true |
|---|---|
| A keyword appears, so add FSx for ONTAP | If the data is in S3 from the start, you can leave it out. This document separates when to add it from when not to |
| A clone uses no capacity | While it shares data with the parent, extra capacity is small, but a split needs its own capacity. It also counts against the volume quota |
| With S3 Access Points, S3's authorization mechanisms work as they are | Access Grants and Lake Formation could not target an access point (one check on 2026-12-04) |
| A preview feature can be a production prerequisite | IAM for agents and AWS Greenlight are in Public preview. Specifications may change |

## Not measured

| Item | Reason category |
|---|---|
| Clone creation time for volumes holding a lot of data, second and third generation, Multi-AZ | Budget |
| Attaching S3 Access Points to an NTFS-style clone | Time |
| External key store keys and NVE behavior | Budget |
| Behavior in the AWS European Sovereign Cloud | Out of scope (needs an account in another partition) |
| Full text of primary sources for the EU AI Act after the deferral | Time |
| AWS Context in the Tokyo Region | Out of scope (offered in three Regions; not offered in Tokyo as of 2026-12-04) |

## Related documents
- [Agentic AI on AWS](agentic-ai-on-aws.md): design questions for running agentic processing
- [Flexible AI Data Layer](flexible-ai-data-layer.md): outlook for the data layer
- [S3 Access Points compatibility and constraints](s3ap-compatibility-matrix.md): which services can read, and the two-layer authorization
- [Security design](security-design.md): network boundaries and equipment handling
- [Verification status](verification-status.md): what has been run on real infrastructure
- [Pattern 07: Digital twin](aws-patterns/07-digital-twin.md) / [Pattern 09: Edge agentic AI](aws-patterns/09-edge-agentic-ai.md)
