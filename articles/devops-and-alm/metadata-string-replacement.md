---
id: kt:metadata-string-replacement
type: Feature
title: Metadata String Replacement
aliases: [Salesforce DX string replacement, sfdx-project.json replacements, replaceWithEnv, replace strings before deploying]
domain: devops-and-alm
summary: >-
  A Salesforce CLI feature that swaps strings in metadata source files for environment-variable values or file
  contents just before a deployment or package version build, without changing the files in the project.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:salesforce-dx]
related: [kt:continuous-integration-for-salesforce, kt:forceignore-file, kt:named-credentials, kt:agentforce-dx]
relations:
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: consumedBy, object: kt:unlocked-packages}
  - {predicate: consumedBy, object: kt:second-generation-managed-packages}
  - {predicate: dependsOn, object: kt:metadata-api}
sources:
  - id: s1
    title: "Replace Strings in Code Before Deploying or Packaging (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-string-replace.html
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Salesforce DX Project Configuration (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-config.html
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Salesforce CLI Environment Variables (Salesforce CLI Setup Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-setup/guide/sfdx-dev-cli-env-variables.html
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Example - Configure String Replacement for Agent Username (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/string-replace-example.html
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Developer Tooling Updates: Learn MOAR Spring '23"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/01/developer-tooling-updates-learn-moar-spring-23
    type: official-blog
    accessed: 2026-12-15
created: 2026-12-15
---

# Metadata String Replacement

Metadata string replacement lets one copy of source serve several orgs. Salesforce CLI finds chosen strings in a project's files and swaps in other values right before it deploys the files or creates a package version.[^s1] The swap is temporary: the new values go only into the deployed files, and the project source stays as it was.[^s1][^s5] Typical targets are values that differ by environment, such as an endpoint URL or a running user's username.[^s4][^s5]

## How it works

The rules live in an optional `replacements` array in `sfdx-project.json`, the file that marks a directory as a Salesforce DX project and that Salesforce recommends checking into source control.[^s2] When `sf project deploy start` runs, the CLI converts source format to metadata format, zips the result and deploys it, with the replacements applied on the way. `sf package version create` applies them too.[^s1]

Each entry needs one key from each of three groups:[^s1]

- **Where to look:** `filename` for a single file, or `glob` for a pattern such as `**/classes/*.cls`.[^s1]
- **What to find:** `stringToReplace` for literal text, or `regexToReplace` for a regular expression.[^s1]
- **What to insert:** `replaceWithEnv` for an environment variable's value, or `replaceWithFile` for a file's contents.[^s1]

Two optional keys refine an entry:

- `replaceWhenEnv` lists `env` and `value` pairs, so the replacement runs only when the variable has that value, for example `DEPLOY_DESTINATION` equal to `PROD`.[^s1]
- `allowUnsetEnvVariable` works with `replaceWithEnv` and defaults to `false`, which makes an unset variable an error. Set to `true`, an unset variable removes the string instead.[^s1]

A minimal entry looks like this:

```json
"replacements": [
  {
    "filename": "force-app/main/default/classes/Endpoint.cls",
    "stringToReplace": "{API_HOST}",
    "replaceWithEnv": "API_HOST"
  }
]
```
The file, token and variable names here are placeholders; the keys are the ones the guide defines.[^s1]

Variables can be exported for a session or, on macOS and Linux, placed in front of a single command.[^s1][^s3]

## Common uses

- **Endpoints per environment.** Salesforce's blog example replaces a token in a named credential's endpoint, choosing the value by a destination variable set to production or UAT.[^s5]
- **Agent users.** An agent's `default_agent_user` differs between orgs. The Agentforce guide replaces the source org's username in both the bot metadata and the `.agent` files with a `TARGET_AGENT_USER` variable supplied at deploy time.[^s4]
- **Namespaces.** Salesforce's guide shows `allowUnsetEnvVariable` on a `myNS__` prefix, so the prefix is dropped when no namespace variable is set.[^s1]
- **API version trials.** A regular expression can swap every `apiVersion` value for a newer one read from a file, which tests the code without editing it.[^s1]

## Testing a rule

Set `SF_APPLY_REPLACEMENTS_ON_CONVERT` to `true`, run `sf project convert source`, and inspect the converted output to see what would be deployed.[^s1][^s3] This writes real values to disk, so Salesforce warns about secrets and advises resetting the variables afterward.[^s1] For an actual deployment, `--verbose` prints the replacements, and `--json` returns them in a `replacements` property unless `--concise` is also used.[^s1]

## Limits and gotchas

- **Source format only.** Replacements don't work when deploying metadata-format files with `project deploy start --metadata-dir`.[^s1]
- **Speed.** Many replacements across many files slow a deployment. Prefer `filename`, or narrow a `glob` to one directory or metadata type.[^s1]
- **Static resources.** The CLI normally zips these as they are. A rule covering a large static resource directory forces it to inspect far more files.[^s1]
- **Asynchronous runs.** After a timeout or `--async`, the deployed files still carry the replacements, but `project deploy resume` and `project deploy report` don't list them.[^s1]
- **Paths and escaping.** Use forward slashes even on Windows, and escape backslashes in regular expressions because the file is JSON; a literal dot is written `\\.`.[^s1]
- **Secrets.** Values typed in front of a command stay in terminal history, and `.env` files that hold secrets must not be committed.[^s1]

## When to use it (and when not)

Use it when metadata itself must contain a different value in each org and the deployment runs from a DX project. A pipeline can set the variables per stage while the repository keeps one neutral version.[^s1][^s5] Be careful with secrets, because the inserted text becomes part of the deployed files.[^s5] Because the rules don't apply to metadata-format deployments, a team that deploys a converted directory needs another approach.[^s1]

## Connections

String replacement is a project-level feature of **Salesforce DX**, declared in `sfdx-project.json` and carried out by the **Salesforce CLI**.[^s2] It **depends on** the conversion to the format the **Metadata API** accepts, since that is when values are swapped.[^s1] **Unlocked packages** and **second-generation managed packages** consume it through `package version create`.[^s1] It suits **continuous integration**, where each stage supplies its own variables, and sits beside the **.forceignore file**: one changes what a file contains on deploy, the other decides whether the file goes at all.[^s1] **Named credentials** and agents built with **Agentforce DX** are two documented uses.[^s4][^s5]

## Sources

[^s1]: Salesforce Developers, "Replace Strings in Code Before Deploying or Packaging (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-string-replace.html (accessed 2026-12-15)
[^s2]: Salesforce Developers, "Salesforce DX Project Configuration (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-config.html (accessed 2026-12-15)
[^s3]: Salesforce Developers, "Salesforce CLI Environment Variables (Salesforce CLI Setup Guide)". https://developer.salesforce.com/docs/platform/sfdx-setup/guide/sfdx-dev-cli-env-variables.html (accessed 2026-12-15)
[^s4]: Salesforce Developers, "Example - Configure String Replacement for Agent Username (Agentforce Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce/guide/string-replace-example.html (accessed 2026-12-15)
[^s5]: Salesforce Developers Blog, "Developer Tooling Updates: Learn MOAR Spring '23". https://developer.salesforce.com/blogs/2023/01/developer-tooling-updates-learn-moar-spring-23 (accessed 2026-12-15)
