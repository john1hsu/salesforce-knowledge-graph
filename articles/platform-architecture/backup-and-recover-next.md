---
id: kt:backup-and-recover-next
type: Product
title: Salesforce Backup & Recover Next
aliases: [Backup & Recover Next, Backup and Recover Next]
domain: platform-architecture
summary: >-
  Salesforce's platform-native backup add-on, which keeps daily copies of an org's data, files and attachments in a
  separate stack inside the Salesforce trust boundary, outside API governor limits, with built-in compare, restore,
  retention and audit tools. It is a separate product from the API-based Backup & Recover (formerly Own Recover).
release: "Winter '27"
status: current
broader: [kt:salesforce-platform, kt:data-governance]
related: [kt:shared-responsibility-model, kt:data-residency, kt:permission-sets, kt:shield-platform-encryption, kt:salesforce-archive]
relations:
  - {predicate: contrastsWith, object: kt:backup-and-recover}
  - {predicate: contrastsWith, object: kt:disaster-recovery-and-site-switching}
  - {predicate: implements, object: kt:fedramp-high}
  - {predicate: integratesWith, object: kt:salesforce-hosted-mcp-servers}
sources:
  - id: s1
    title: "Back Up and Recover Data with Salesforce Backup & Recover Next"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.backup_recover.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Assign the Salesforce Backup & Recover Next Permissions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.backup_recover_permissions.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Understand Backup Retention"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.backup_recover_retention_policy.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Introducing the Future of Salesforce Data Protection: Backup & Recover Next"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/introducing-salesforce-backup-recover-next/
    type: official-blog
    accessed: 2026-12-16
  - id: s5
    title: "Backup and Recover MCP Server (Salesforce Hosted MCP Servers)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/backup-and-recover.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Summer '26 Release: Top Development & Security Features"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/platform-summer-26-release/
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Salesforce Backup & Recover Next

**Salesforce Backup & Recover Next** is a backup and restore add-on that runs on Salesforce's own infrastructure rather than reading an org from outside. Salesforce announced it in April 2026 as a product that combines the recovery capabilities of Own with the platform's security. Backup data stays in a separate technology stack inside the Salesforce trust boundary.[^s4] Despite the similar name, it is a different product from `kt:backup-and-recover`, which Salesforce calls its "existing" solution and uses as the point of comparison.[^s4]

## How it works

Once an admin enables the product, it takes a full backup of existing data as the base for restores. A daily incremental backup then captures added, changed and deleted records and compares them with the last backup, creating a new backup without overwriting the old one. Each Sunday a fresh full backup becomes the base for the week.[^s1] Coverage includes standard and custom objects, files, attachments and sandboxes.[^s4]

On-demand backups, new compare views, and hierarchy restore tools for files and data were highlighted in the Summer '26 release.[^s6] An on-demand run follows the configured policy, so the caller can't pick individual objects for it.[^s5]

Recovery starts from a **compare**, which diffs two backups for chosen objects or all of them and reports change counts per object. You then mark the changed or deleted records to restore, check the counts and preview, and run the restore. Results are reported per object and per record, including old and new record IDs.[^s5]

## Retention

Retention follows a grandfather-father-son scheme, in which a longer-lived tier takes over from a shorter one.[^s3]

- **Frequent**: when several backups run in a day, they are kept for a configurable period of up to 30 days.[^s3]
- **Daily**: applies to the first scheduled daily backup of each day.[^s3]
- **Weekly**: applies to Saturday's backup, or the closest successful one if Saturday's failed, and overrides the daily policy.[^s3]
- **Monthly**: applies to the backup from the first of the month, or the closest successful one, and overrides both.[^s3]

When a backup's retention period ends, Salesforce deletes it and it can no longer be accessed.[^s3] Shortening retention is therefore a destructive change, which is why the hosted MCP server doesn't expose it.[^s5]

## Access and automation

Assigning the `BackupRecoverSuperAdmin` permission set grants every product permission. Narrower permissions separate duties such as running a backup, running a restore, managing retention or exclusions, downloading backups, and viewing audit logs.[^s2] Giving restore rights to fewer people than backup rights is a sensible default, since the product is built to separate them.[^s4]

A Salesforce-hosted MCP server lets AI agents list backups, start one, compare two, and select records for restore. Calls run as the signed-in user, with object, field and sharing rules applied. It can't execute or retry a restore, or download a backup; the restore itself is run in the product UI or another non-MCP surface.[^s5]

## Limits and gotchas

- **Licensing**: it needs the Backup & Recover Data and Backup & Recover Files add-on licenses, in Professional, Enterprise, Performance or Unlimited Edition.[^s1]
- **Regions**: the launch and Summer '26 posts both say it is available only in select regions, with more to follow, so confirm yours before planning around it.[^s4][^s6]
- **On-demand cap**: three on-demand backups per day, counted across the UI and API as well as MCP.[^s5]
- **Audit history**: downloadable audit events are stored for up to a year, so export them if your policy needs longer.[^s1]
- **Daily rhythm**: changes made and undone between two backups may not be captured, so run an on-demand backup before a risky data load.[^s1][^s5]

## When to use it (and when not)

Next suits orgs that want backups kept inside the trust boundary, or whose API-based backups compete with integrations. Salesforce says it isn't subject to API governor limits and is, conservatively, 200% faster than the existing product, but gives no test method, so measure it on your own data.[^s4] Regulated customers may also value its claim to be the only Salesforce-native backup offering FedRAMP High compliance.[^s6] If your region isn't supported, the existing `kt:backup-and-recover` product is the natural fallback.[^s4]

## Connections

Backup & Recover Next is an add-on to the `kt:salesforce-platform` and a control within `kt:data-governance`.[^s1] It **contrasts with** `kt:backup-and-recover`, the older product it is measured against.[^s4] It also **contrasts with** `kt:disaster-recovery-and-site-switching`: that concerns keeping the service running, while this product repairs corrupted or deleted customer data,[^s6] the customer's side of the `kt:shared-responsibility-model`. Native storage supports `kt:data-residency`, and the product is positioned to meet `kt:fedramp-high`.[^s4] Access is granted through `kt:permission-sets`,[^s2] and agents reach it through `kt:salesforce-hosted-mcp-servers`.[^s5] The help set includes topics on encrypting backups with `kt:shield-platform-encryption`.[^s1] `kt:salesforce-archive` is the companion for moving inactive data out of the org, not for restoring damage.

## Sources
[^s1]: Salesforce Help, "Back Up and Recover Data with Salesforce Backup & Recover Next". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.backup_recover.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Assign the Salesforce Backup & Recover Next Permissions". https://help.salesforce.com/s/articleView?id=xcloud.backup_recover_permissions.htm&type=5 (accessed 2026-12-16)
[^s3]: Salesforce Help, "Understand Backup Retention". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.backup_recover_retention_policy.htm&type=5 (accessed 2026-12-16)
[^s4]: Salesforce Blog, "Introducing the Future of Salesforce Data Protection: Backup & Recover Next". https://www.salesforce.com/blog/introducing-salesforce-backup-recover-next/ (accessed 2026-12-16)
[^s5]: Salesforce Developers, "Backup and Recover MCP Server (Salesforce Hosted MCP Servers)". https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/backup-and-recover.html (accessed 2026-12-16)
[^s6]: Salesforce Blog, "Summer '26 Release: Top Development & Security Features". https://www.salesforce.com/blog/platform-summer-26-release/ (accessed 2026-12-16)
