# 取り消せない保持機能の規則

> SnapLock、Snapshot ロック、S3 Object Lock、Glacier Vault Lock、AWS Backup Vault Lock、EBS スナップショットのロックに触れる作業、またはそれらについて「記録なし」と書こうとするときに読む。
>
> English: [immutability_en.md](immutability_en.md)

2026-08-06 に、文書の主張を確かめる検証で、FSx for ONTAP の SnapLock 監査ログボリューム（128 MiB）を作った。そのボリューム、SVM、ファイルシステム全体が、最低 6 か月削除できなくなった。特権削除はすでに `PERMANENTLY_DISABLED` にしてあり、この作業から使える結論は出ていない。規則とゲートの全文は Hub にある: [Immutability (WORM) features](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/AGENTS.md#immutability-worm-features-never-enable-one-on-your-own-judgement)。

- 次の機能は、保持期間と影響範囲（ボリューム、SVM、ファイルシステム、アカウントのうち最も広いもの）を名指しした指示がなければ、有効にしない。対象は、SnapLock（`SnaplockConfiguration`、`AuditLogVolume`、`PrivilegedDelete`、ONTAP の `snaplock` コマンド）、Snapshot ロック、S3 Object Lock、Glacier Vault Lock、AWS Backup Vault Lock、EBS スナップショットのロックである。検証は例外にならない。事故は検証作業だった
- これらの機能の検証記録がないのは、欠落ではなく方針である。文書に書いてある水準（documented）にとどめ、実機では検証しない（[理由](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/docs/agent/irreversible-features-not-verified.md)）。未了の作業として並べない。依頼に「実行は提案しない」とあるときは、実行を提案しない
- FSx for ONTAP の S3 access point 経由では、`PutObjectRetention`、`PutObjectLegalHold`、Object Lock、Object Versioning が非対応と記載されている（[AWS、2027-01-01 に確認](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/access-points-for-fsxn-object-api-support.html)）。不変化は ONTAP 側で設定する
- これらについて「記録なし」と書く前に、このリポジトリの外を探す。上の Hub の節、兄弟のリポジトリ、非公開のノートである
