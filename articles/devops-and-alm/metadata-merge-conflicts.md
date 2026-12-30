---
id: kt:metadata-merge-conflicts
type: Concept
title: Metadata Merge Conflicts
aliases: [Salesforce merge conflicts, Git merge conflicts in Salesforce metadata, metadata XML merge conflicts, resolving merge conflicts]
domain: devops-and-alm
summary: >-
  Conflicts that Git cannot resolve on its own when two branches change the same part of the same Salesforce
  metadata file, such as one large custom object, permission set or labels XML file. They must be fixed by hand
  before a merge or pull request completes, and source format decomposition makes them less likely.
release: "Winter '27"
status: current
broader: [kt:version-control-for-salesforce, kt:branching-strategy]
related: [kt:decomposed-metadata-types, kt:deployment-conflict-detection, kt:salesforce-dx, kt:peer-code-review, kt:pull-request-validation-builds]
relations:
  - {predicate: contrastsWith, object: kt:deployment-conflict-detection}
  - {predicate: dependsOn, object: kt:salesforce-dx}
sources:
  - id: s1
    title: "Collaborative Teamwork with GitHub Branching (Work with Teams in GitHub, Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub
    type: official-learning
    accessed: 2026-12-30
  - id: s2
    title: "gitmergeconflicts Documentation"
    publisher: The Git Project
    url: https://git-scm.com/docs/gitmergeconflicts
    type: textbook
    accessed: 2026-12-30
  - id: s3
    title: "Salesforce DX Project Structure and Source Format (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-file-format.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Decomposed Metadata Types (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-decomposed-md-types.html
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Explore Source-Driven Development for Salesforce Projects"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_sdd
    type: official-learning
    accessed: 2026-12-30
  - id: s6
    title: "A guide to merging Salesforce metadata"
    publisher: Gearset Help Center
    url: https://docs.gearset.com/en/articles/685459-a-guide-to-merging-salesforce-metadata
    type: partner
    accessed: 2026-12-30
created: 2026-12-30
---

# Metadata Merge Conflicts

A **merge conflict** happens when commits on separate branches change the same section of the same file, so Git cannot decide which version to keep.[^s1] In a Salesforce project the files are metadata, mostly XML, kept in a Salesforce DX project under version control. A conflict has to be resolved before the merge, or the pull request that carries it, can finish.[^s6] Teams hit them most when several people edit commonly shared components, such as an Apex class or a custom object.[^s6]

## How Git presents a conflict

Conflicts are not limited to `git merge`: they can also appear during a rebase, cherry-pick, pull or revert.[^s2] Git stages every file it merged cleanly. A conflicted file is left in the working tree holding both versions between markers: `<<<<<<<`, then the current side ("ours"), `=======`, the incoming side ("theirs"), and `>>>>>>>`.[^s2] `git status` lists these files under unmerged paths.[^s1]

Behind the scenes, the index keeps three copies of each conflicted file: stage 1 is the common ancestor, stage 2 is ours and stage 3 is theirs, and `git show :1:<file>` (or `:2:`, `:3:`) prints each one.[^s2] Setting `merge.conflictstyle` to `diff3` or `zdiff3` adds the ancestor's text to the markers. With the ancestor visible, you can see what each side actually changed, not just how the two sides differ. That matters for long XML blocks.[^s2]

## Resolving one

The basic loop is the same for any file:[^s1][^s2]

1. Run `git status` to find the unmerged files.[^s1]
2. Edit each file to the correct combined content and delete all the markers.[^s1][^s2]
3. Stage it with `git add <file>`.[^s1]
4. Finish with the matching `--continue` (for example `git merge --continue`), or back out with `--abort`.[^s2]

Trailhead's GitHub module also shows the same fix done in GitHub's browser editor, followed by a commit that records the resolution.[^s1] `git mergetool` opens a visual merge tool, `git log --merge --patch <file>` shows the commits on each side that touched the file, and `git diff --check` catches markers left behind by mistake.[^s2] Gearset's guide describes the same two routes for Salesforce metadata: a manual merge in a diff tool, or a merge done inside version control as part of a pull request.[^s6]

A clean merge is not proof of a correct one. Git's documentation warns about **semantic conflicts**, such as one branch renaming a function while another adds a call to the old name. The text merges, but the result fails.[^s2] For Salesforce, that is a reason to validate the merged branch against an org and to keep tests in the loop before deploying. Gearset argues that code has too much meaning to merge files fully automatically.[^s6]

## Why Salesforce metadata conflicts, and how source format helps

The Metadata API's native format keeps some components in one large file. When several team members update that file, someone has to merge all of their changes into it.[^s3] Salesforce DX **source format** reduces this by **decomposing** large files into smaller ones. Salesforce's guide says a change is less likely to overwrite a teammate's work when the file is decomposed.[^s3] Trailhead makes the same point: smaller files in source control mean fewer merge conflicts.[^s5]

- **Decomposed by default.** Custom objects and custom object translations are split into folders such as `fields`, `recordTypes`, `validationRules` and `listViews`. Anything left over stays in `<Object>.object-meta.xml`.[^s4]
- **Optional decomposition.** Permission sets, custom labels, sharing rules, workflows and External Service registrations can also be split. Salesforce labels these options as pilot or beta services.[^s4]
- **How to opt in.** Run `sf project convert source-behavior` with a behavior such as `decomposePermissionSetBeta2` (try `--dry-run` first). Commit all project files beforehand, and don't edit `sfdx-project.json` by hand to do this.[^s4]
- **Resulting layout.** A decomposed permission set gets one `objectSettings` file per object, and each custom label gets its own `.label-meta.xml` file instead of sharing one `CustomLabels` file.[^s4]

## Keeping conflicts rare

The cheapest conflict is the one that never happens. Trailhead recommends short-lived branches, each made for one purpose and deleted once merged. Long-running branches cause needless conflicts, mainly because their developers aren't working from the latest version.[^s1] Commit to version control often, and run tests before you commit.[^s5] Comparing environments early, before the pull request, shows conflicts while they are still small.[^s6]

## Connections

Merge conflicts are a core concern of **version control for Salesforce** and a main input to choosing a **branching strategy**, because how long branches live and how often they merge decide how often conflicts appear.[^s1] They depend on the **Salesforce DX** source format, whose layout determines how big and how shared each file is, and **decomposed metadata types** are the platform's main lever for shrinking them.[^s3][^s4] They contrast with **Detect Conflicts on Deploy**, which compares a local project with the org rather than one Git branch with another. Trailhead's `sf project deploy preview` likewise reports conflicts with an org, not between branches.[^s5] **Peer code review** and **pull-request validation builds** are where a resolved conflict gets checked, which catches the semantic conflicts Git cannot see.[^s2][^s6]

## Sources

[^s1]: Trailhead, "Collaborative Teamwork with GitHub Branching" (Git and GitHub Basics). https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub (accessed 2026-12-30)
[^s2]: The Git Project, "gitmergeconflicts Documentation". https://git-scm.com/docs/gitmergeconflicts (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Salesforce DX Project Structure and Source Format". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-file-format.html (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Decomposed Metadata Types". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-decomposed-md-types.html (accessed 2026-12-30)
[^s5]: Trailhead, "Explore Source-Driven Development for Salesforce Projects". https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_sdd (accessed 2026-12-30)
[^s6]: Gearset Help Center, "A guide to merging Salesforce metadata". https://docs.gearset.com/en/articles/685459-a-guide-to-merging-salesforce-metadata (accessed 2026-12-30)
