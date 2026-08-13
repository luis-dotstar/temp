# SOC 2 Type 2 — automated patching: what we can evidence, and one gap

**Compiled 2026-08-13** from the actual infrastructure code. Written to be
*accurate* rather than favourable: one layer has no automated patching today,
and that is stated plainly below. Do not submit the favourable half alone.

The auditor asks for two things: **which production systems are patched**, and
**at what frequency**. Answer layer by layer, because the answer differs per
layer and a single blanket claim would be wrong.

---

## ⚠️ Read this before answering: is there a production environment?

Every control below is evidenced in **non-production**. Confirm what
`production` means for this audit period before submitting anything — if no
production tenant has been deployed, saying "our production systems are
patched weekly" is a misrepresentation, even though every underlying control
is real.

If production does not yet exist, the correct answer is that the controls are
implemented and evidenced in the environments that exist, and the auditor
should be told which those are.

---

## The layers, and who patches each

| # | Layer | Patched by | Automated? | Frequency |
|---|---|---|---|---|
| 1 | Fargate host OS, kernel, container runtime | AWS | ✅ Yes | AWS-managed |
| 2 | RDS engine minor versions | AWS | ✅ Yes | Weekly maintenance window |
| 3 | RDS underlying OS | AWS | ✅ Yes | AWS-managed |
| 4 | Lambda managed runtime | AWS | ✅ Yes | AWS-managed |
| 5 | Application npm dependencies | Dependabot | ✅ Yes | **Weekly** |
| 6 | GitHub Actions versions | Dependabot | ✅ Yes | **Weekly** |
| 7 | **PostgREST container image** | **us** | ❌ **No** | **Manual only** |

Layers 1–4 fall under the AWS **shared responsibility model**; the customary
evidence is AWS's own SOC 2 report plus configuration proof that we are on the
managed/auto-update path. Layers 5–7 are ours.

---

## Evidence artifacts, and how to produce each

Auditors want artifacts, not prose. These are the commands; run them against
the environment in scope and attach the output or a console screenshot.

### Layers 1, 3 — AWS-managed infrastructure

- **Artifact:** AWS SOC 2 Type 2 report, downloadable from **AWS Artifact**.
- Cite the shared responsibility model. Add the ECS platform-version proof:

```bash
aws ecs describe-services --cluster <cluster> --services <service> \
  --query "services[].{platformVersion:platformVersion,taskDef:taskDefinition}"
```

We set no `platformVersion`, so it resolves to `LATEST` — AWS applies platform
patches, and new tasks start on the patched platform.

> **State this precisely.** A long-running Fargate service does not restart
> itself, so *running* tasks keep the platform version they started on until
> the service is redeployed. "AWS patches the platform, and tasks adopt it on
> next deployment" is accurate; "our containers are continuously patched" is
> not.

### Layer 2 — RDS minor version auto-upgrade

```bash
aws rds describe-db-instances \
  --query "DBInstances[].{id:DBInstanceIdentifier,engine:Engine,version:EngineVersion,\
autoMinorVersionUpgrade:AutoMinorVersionUpgrade,\
maintenanceWindow:PreferredMaintenanceWindow,\
pendingActions:PendingModifiedValues}"
```

Expect `AutoMinorVersionUpgrade: true` and a weekly 30-minute
`PreferredMaintenanceWindow`. That is the **frequency** answer for the
database: minor engine patches are applied automatically in that weekly
window.

> **Caveat to disclose internally, not necessarily to the auditor:** our CDK
> does not set `autoMinorVersionUpgrade` explicitly — it is `true` because
> that is the CDK/RDS default. The deployed state is genuinely correct and
> evidenced by the command above, but the control is *inherited* rather than
> *declared*. See "Recommended before the next audit" below.

### Layer 4 — Lambda runtimes

- **Artifact:** the function list showing a supported, managed runtime.

```bash
aws lambda list-functions \
  --query "Functions[].{name:FunctionName,runtime:Runtime}" --output table
```

AWS patches managed runtimes automatically. We pin the major version
(`nodejs20.x`); AWS applies patch-level updates underneath it.

### Layers 5, 6 — Dependabot

- **Artifact A — configuration:** `.github/dependabot.yml`, which declares
  two ecosystems, **both on a weekly schedule**:
  - `npm` (application dependencies), `open-pull-requests-limit: 10`
  - `github-actions`
- **Artifact B — operating evidence:** the *history* of Dependabot PRs over
  the audit period. A Type 2 audit tests that a control **operated**, not just
  that it was configured. Export with:

```bash
gh pr list --author "app/dependabot" --state all \
  --limit 300 --json number,title,createdAt,mergedAt,state
```

That list is the strongest single artifact in this response: it shows both the
systems patched and the real cadence.

> The config's `ignore:` block lists specific advisories with no resolvable
> fix. **Disclose it.** It is defensible — each entry is dev/build-only or
> upstream-blocked, and the reasoning is recorded in
> `docs/reference/dependency-security-posture` — but an auditor who finds a
> suppression list you did not mention will discount the whole response.

---

## Layer 7 — the gap: the PostgREST container image

**There is no automated patching of the PostgREST container image.**

`postgrest.construct.ts` pins it:

```ts
const imageUri = props.image ?? 'postgrest/postgrest:v12.2.12';
image: ecs.ContainerImage.fromRegistry(imageUri),
```

That is a fixed tag pulled from Docker Hub. It changes only when a human edits
that line. This is the **only long-running container in the platform**, so it
is precisely the workload an auditor means by "systems being patched".

**Dependabot does not cover it, and adding `package-ecosystem: "docker"` would
not fix it.** Dependabot's docker ecosystem scans Dockerfiles and compose
files; this version lives in a TypeScript string default, which it cannot see.
Do not claim this is covered.

### Options, in the order we would pick them

1. **Renovate with a regex manager** — can match the version inside the TS
   string and open PRs on a schedule. The most direct fix, and it produces the
   same PR-history evidence Dependabot does for layers 5–6.
2. **Move the pin into a file Dependabot understands** (a Dockerfile or a
   dedicated versions manifest the construct reads), then add the docker
   ecosystem.
3. **Scheduled CI job** that queries the upstream registry and opens a PR when
   the pinned tag falls behind.
4. **ECR pull-through cache with scan-on-push** — pairs well with any of the
   above and adds vulnerability-scan evidence. We already owe a GHCR→ECR
   mirror for the dx-db image, so this may be cheap to combine.

Note the construct creates **no ECR repository** — images are pulled by
registry URI — so there is no image scanning today either. If the auditor asks
about container vulnerability scanning, that is the same gap.

---

## Recommended before the next audit

1. **Close layer 7.** It is the one honest "no" in this response, and it is on
   the only always-on compute we run.
2. **Declare `autoMinorVersionUpgrade: true` and an explicit
   `preferredMaintenanceWindow`** in the construct, so the control is
   intentional and visible in a code review rather than inherited from a
   framework default that could change.
3. **Add container image scanning** alongside whichever option closes layer 7.

## How we would summarise it to the auditor

> Patching is automated at every layer except one, which is disclosed below.
> AWS-managed layers — the Fargate platform, the RDS engine and host OS, and
> Lambda runtimes — are patched by AWS under the shared responsibility model;
> RDS minor versions apply automatically during a weekly maintenance window.
> Application dependencies and CI action versions are patched via Dependabot
> on a weekly schedule, evidenced by pull-request history across the audit
> period. The PostgREST container image is currently pinned to a fixed version
> and updated manually; remediation is planned and tracked.
