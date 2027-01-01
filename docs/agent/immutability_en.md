# Immutability (WORM) features: never enable one on your own judgement

> Read when a task touches SnapLock, snapshot locking, S3 Object Lock, Glacier Vault Lock, AWS Backup Vault Lock or EBS snapshot lock, or when you are about to write "no record" about one of them.
>
> 日本語: [immutability.md](immutability.md)

On 2026-08-06 a verification of a documented claim created an FSx for ONTAP SnapLock audit log volume of 128 MiB. The volume, its SVM and the whole file system could not be deleted for a minimum of six months. Privileged delete had already been set to `PERMANENTLY_DISABLED`, and the run produced no usable finding. The rule and the full gate are in the Hub: [Immutability (WORM) features](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/AGENTS.md#immutability-worm-features-never-enable-one-on-your-own-judgement).

- **Do not enable** SnapLock (`SnaplockConfiguration`, `AuditLogVolume`, `PrivilegedDelete`, ONTAP `snaplock` commands), snapshot locking, S3 Object Lock, Glacier Vault Lock, AWS Backup Vault Lock or EBS snapshot lock without an instruction that names the retention value and the widest scope (volume, SVM, file system, account). Verification is not an exemption: the incident was verification work.
- **A missing verification record for these features is a decision, not a gap.** They are kept at the documented tier and are not verified on live resources ([why](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/docs/agent/irreversible-features-not-verified.md)). Do not list them as a backlog item, and do not propose running them when a request says not to.
- **Through an FSx for ONTAP S3 access point**, `PutObjectRetention`, `PutObjectLegalHold`, Object Lock and Object Versioning are listed as not supported ([AWS, read 2027-01-01](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/access-points-for-fsxn-object-api-support.html)). Immutability is set on the ONTAP side.
- **Before writing "no record" about any of them**, search beyond this repository: the Hub section above, the sibling repositories and the private notes.
