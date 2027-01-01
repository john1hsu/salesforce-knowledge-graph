# Salesforce Knowledge Graph — run playbook

This repo is a citation-backed knowledge graph of the Salesforce ecosystem. An hourly scheduled run makes **one change** per run: it adds one new, unique article, refreshes a small batch (1–4) of existing articles verified against an older release (2a), fixes the citations of a small batch of older articles (2b), or adds exam links to a small batch (2c). Follow these steps in order. Read `SCHEMA.md` before writing.

## 1. Sync and orient
```bash
git pull --rebase origin main
python3 scripts/kg.py build      # must print OK; fix the repo first if it doesn't
```
`build` may also print **warnings** (uncited bullets in older articles). They don't block the run; they are cleared article by article during refreshes (step 2a).
Read `graph/stats.md`, `graph/frontier.md` and `topics/seeds.yaml`. `graph/index.json` lists every existing node (ids, titles, aliases, release, status, source URLs).

Determine the **current Salesforce release** (e.g. "Winter '27") from the official release notes (help.salesforce.com release notes) or the Salesforce release calendar. Use the release that is generally available in production, not one still in sandbox preview. Every article you write or refresh is stamped with it in `release`.

## 2. Pick the topic (graph-driven)
Use the current UTC hour:
- **Even hour → depth.** Take the highest-ranked node in `graph/frontier.md` (referenced by the most articles but not yet written) that fits a domain in `topics/seeds.yaml`, **skipping any node that would belong to a domain at or over its weighted target** (the `Gap` column in `graph/stats.md`'s "By domain" table is 0 or negative). Targets come from the `weights:` in `topics/seeds.yaml`, which are set for the CTA Review Board. This turns dangling edges into real nodes without letting one domain's dense cross-links snowball into a lopsided graph. `frontier.md` is already in pick order: most referrers first, ties broken by how central the referrers are (PageRank) and then by the referring domain furthest below its weighted target, so take it top-down and don't re-sort it.
- **Odd hour → refresh first, then breadth.** Look up the next release's production GA date on the official Salesforce release calendar or release notes, then run `python3 scripts/kg.py stale --current "<current release>" --next-release-date <YYYY-MM-DD>` (omit the date if you can't confirm it; the script then estimates it). If it lists any stale article, refresh exactly the articles in its **Refresh batch for this run** per step 2a; that is this run's change. The batch size adapts so the backlog clears before the next release (1–4 per run), and it pairs the stalest article with linked or same-domain articles so research overlaps. If it prints a WARNING that the backlog won't clear at the cap, still refresh the batch and mention the warning in the commit body. If nothing is stale, run `python3 scripts/kg.py backlog`. If it prints a **Citation batch**, fix those articles per step 2b; that is this run's change. Otherwise, if it prints an **Exam-link batch** and the current UTC hour leaves remainder 1 when divided by 4 (01, 05, 09, 13, 17, 21), do that batch per step 2c. In every other case, do breadth: take the domain furthest below its weighted target (largest `Gap` in `graph/stats.md`; ties: alphabetical, skipping the domain of the most recent commit) and take its **first** unwritten seed in list order (`python3 scripts/kg.py seeds` lists them per domain, furthest below target first, in list order; anti-pattern and limit seeds sit at the front on purpose), or another important topic in that domain. A seed is a starting point, not a title: confirm the current official name, and skip a seed whose subject already has a node under another name. If that domain has fewer than 3 unwritten seeds left, append 3–5 new, important, unwritten topics for it to `topics/seeds.yaml` in the same commit (run `kg.py similar` on each first), so breadth runs never run out of direction.
- If no frontier node fits, do an odd-hour run (refresh first, then breadth).

After each new release this spends the odd hours refreshing until nothing is stale, while even hours keep adding frontier articles.

For a new article, first check **scope**. The topic must be Salesforce-specific, or an outside standard or concept that a Salesforce architect applies directly when designing on the platform (OAuth, SAML, FedRAMP, event-driven architecture), and you must be able to cite a Salesforce source (docs, Trailhead or a Salesforce blog) showing how it applies on the platform. General fields of study (science, computer science), general management and project-management methods (earned value, vendor selection), and generic IT topics (XML) are out of scope, even when the frontier or a seed points at them. If a frontier node or seed is out of scope, add its id to `out_of_scope` in `topics/seeds.yaml` in this run's commit and pick the next one; `kg.py` drops listed ids from the frontier and the seed lists and rejects new articles with them.

Then prove it is unique (skip this for a refresh picked from `kg.py stale`):
```bash
python3 scripts/kg.py similar "<candidate title>" --current "<current release>"
```
Each match shows its `[release]`; matches verified against an older release than the current one are flagged `STALE`.
- If an existing title or alias names the same thing (or a ≥ 0.5 match is the same subject after review): if that match is flagged `STALE`, **refresh it** (step 2a) instead of writing a new article; otherwise pick a different topic.
- If any score is ≥ 0.5, **review before skipping**: read the summary (and aliases) of each matching node. Proceed only if it is clearly a different subject, and record the reason in the commit message body, one line per match, e.g. `similar: 0.55 vs kt:governor-limits — alias "Apex governor limits" covers limits, not triggers`. If you are unsure, pick a different topic.
- Scores below 0.5 need no note.

Never write a second article on a subject that already has a node — not a rename, a sub-angle that restates it, an old product name (e.g. "Salesforce CDP" vs "Data Cloud"), or a synonym. Salesforce renames products often: record former names as `aliases`. A newer release is never a reason for a second node on the same subject; refresh the existing one.

## 2a. Refresh a stale article (instead of adding one)
Use this for each article in the odd-hour refresh batch from `kg.py stale`, or (as a batch of one) whenever step 2 lands on an existing node whose `release` is older than the current release. The refresh batch is this run's one change. Apply every rule below to each article in the batch; if one article can't be re-verified, leave it out and refresh the rest.
- Keep the file path, `id`, `created` date and existing edges, so links from other articles stay intact. Never rename or delete the node.
- Re-verify the article against the current release: re-open every cited source (search for it first, per step 3), check the current release notes for changes to the feature, and confirm `status` and every stated limit and number.
- Rewrite only what changed. Replace or add sources as needed (same rules as step 3); update every refreshed source's `accessed` date; set `release` to the current release.
- If the product was renamed, update `title` only if Salesforce's official name changed, and add the former name to `aliases`. If the feature was retired or replaced, set `status` and add a `replacedBy` edge; the successor is a different subject and can be written as a new article in a later run.
- If the change is notable, add a short **What changed in <release>** section with citations.
- If nothing changed, still bump `release` and the `accessed` dates of the sources you re-opened.
- Clear the article's warnings while you have its sources open: run `python3 scripts/kg.py check --warnings` and add a footnote citation to each of its long bullets that lacks one, using a source you re-opened that actually supports the bullet. If no source supports it, cut or correct the bullet.
- Add missing `coveredBy` edges under the rule in step 4 (only for exam guides you opened this run). If you read the exam outlines the article could fall under, set `exam_checked` to today's date (and remove any `exam_retry_after`).
- If you cannot open enough sources to re-verify an article, don't refresh it. If no article in the batch can be refreshed, pick a different topic.

## 2b. Fix citations (odd hour, nothing stale)
For each article in the **Citation batch** from `kg.py backlog`:
- Run `python3 scripts/kg.py check --warnings` and find its uncited bullets.
- Re-open the article's cited sources (search for each first, per step 3). Add a footnote citation to each uncited bullet, using a source you opened this run that actually supports it. You may add a new source under the rules of step 3.
- If no source supports a bullet, correct it to what a source says, or cut it.
- Update `accessed` on the sources you re-opened. Change nothing else: keep `release`, `id`, edges and the rest of the body.
- If you can't open enough sources to support an article's bullets, leave that article out.
- Commit as `Fix citations in <Title>[, <Title>…]`, with one line per article in the body (e.g. `kt:data-cloud: cited 9 bullets, cut 1`).
- When `check --warnings` prints no uncited-bullet warnings at all, set `BULLET_CITATIONS_ENFORCED_FROM` in `scripts/kg.py` to `"2000-01-01"` in that commit, so the rule becomes an error for every article.

## 2c. Add exam links (odd hour, nothing stale, no citation batch)
For the **Exam-link batch** from `kg.py backlog`:
- Open the current official exam outline of each certification it lists under "Exam guides to open first". The outline is the exam guide itself: the "Salesforce Certified … Exam Guide" article on help.salesforce.com, or a current exam guide PDF. A Trailhead credential page or cert prep unit that shows only a blurb or section weights is **not** an outline. A guide older than the certification's latest exam revision doesn't count either. Also open the outline of any other certification a topic in the batch clearly belongs to.
- For each article, add a `coveredBy` relation to each certification whose outline, opened this run, lists the topic (by name or as a clearly named objective). Never add one from memory.
- Set `exam_checked: <today's date>` only on an article whose likely certifications' outlines you actually read this run, whether or not you added an edge. `kg.py backlog` brings an article with no link back after 120 days, because outlines change.
- If you could not read any outline that the article could fall under, don't set `exam_checked`. Set `exam_retry_after: <today + 7 days>` instead, so later runs move on to other articles and come back to this one.
- Change nothing else in those articles.
- Commit as `Add exam links to <Title>[, <Title>…]`, with one line per article in the body (e.g. `kt:platform-events: coveredBy integration-architect-certification`, `kt:x: no opened outline lists it` or `kt:y: no outline could be opened, retry after 2027-01-08`). If no outline at all could be opened, still commit the `exam_retry_after` dates, so the batch doesn't repeat every run.

## 3. Research
- Run several web searches; read the actual pages (WebFetch), don't rely on snippets or memory.
- Collect 3–6 credible sources: at least 1 official Salesforce source (docs or Trailhead) unless the node is an `ExternalConcept`, and at least 2 of a strong type (see `SCHEMA.md`). Prefer developer.salesforce.com, help.salesforce.com, architect.salesforce.com, release notes and Trailhead; add standards bodies (IETF, OASIS, NIST) and fedramp.gov where relevant. **Never cite Wikipedia**, content farms, exam-dump sites, or AI-generated pages.
- Every URL you cite must be one you actually opened this run. Never invent or guess a URL. If a docs page won't render, find another official page that does.
- State limits and numbers exactly as the source gives them, and only those you verified this run.
- Paraphrase. No quotation longer than 15 words; at most one quote per source.
- Check the feature's lifecycle (GA, beta, pilot, deprecated, retired) and set `status`. Retired/deprecated features need a `replacedBy` edge to their successor.

## 4. Write the node
- Path `articles/<domain>/<slug>.md`, id `kt:<slug>`. Pick the most specific `type` from the ontology.
- 350–900 words, practitioner level: what it is, how it works, limits and gotchas, when to use it vs. alternatives, and a **Connections** section explaining the edges.
- Every factual paragraph carries footnote citations `[^sN]`, and so does **every list item longer than 80 characters**: a citation on one bullet or on the sentence introducing a list does not cover the other bullets. List all sources in `## Sources`.
- Edges: 1–3 `broader`, 2–6 `related` or typed `relations`. Use typed predicates where they fit (`dependsOn`, `alternativeTo`, `governedBy`, `replacedBy`, `configuredVia`, `queriedWith`, `requiresLicense`, `coveredBy` a certification, …). **Link to existing node ids wherever they fit** (check `graph/index.json`); new target ids are fine and join the frontier.
- Some predicates only accept one kind of target, and `kg.py` rejects the rest: `governedBy` → a `Limit`, `usedBy` → a `Role`, `coveredBy` → a `Certification`, `requiresLicense` → a `Product`, `acquiredBy` → an `Organization`, `introducedIn` → a `Release`. For "used by another product, feature, API or standard" use `consumedBy`; for "subject to" a concept or security control (sharing model, field-level security, order of execution) use `dependsOn`. The check only fires once the target is written, so if your new node makes an existing article's edge invalid, change that edge's predicate in the same commit.
- Exam mapping: add a `coveredBy` edge for each certification whose **official exam guide, opened this run,** lists the topic (cite the guide if the body mentions the exam). Check the guides of the certifications most likely to cover the topic; don't add the edge from memory. If the certification has no node yet, link to its id anyway so it joins the frontier.
- If a needed predicate or class is missing, add it to `ontology/ontology.ttl` (with a label and, if applicable, inverse) in the same commit. Keep the ontology small; reuse before adding.
- Back-links: if the new node is a natural child or relative of an existing article, you may add its id to that article's `related` list. Don't otherwise rewrite existing articles, except through a refresh (2a), a citation fix (2b) or an exam-link batch (2c).

## 5. Validate, build, commit, push
```bash
python3 scripts/kg.py build    # fix every reported problem, then re-run until OK
git add -A
git commit -m "Add <Title> (<domain>)"   # refresh: "Refresh <Title>[, <Title>…] (<old release> → <new release>)"
git pull --rebase origin main && git push origin main
```
In a refresh commit body, list what changed per article, one line each (or `<id>: no content changes; re-verified`). If the push is rejected, pull --rebase, rebuild, and push again (once). Commit generated `graph/` files with the article.

## Don'ts
- Don't add more than one new article per run, refresh or fix more articles than the batch, combine different kinds of change (an addition, a refresh, a citation fix, an exam-link batch) in one run, delete articles, or rewrite history.
- Don't write an out-of-scope article (step 2).
- Don't write a new article on a subject that already has a node just because its node is stale; refresh it.
- Don't commit if validation fails; leave the repo clean.
- Don't cite a source you didn't open, or state a limit you didn't verify.
