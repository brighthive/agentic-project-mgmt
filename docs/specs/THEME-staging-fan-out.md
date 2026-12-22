---
title: "One staging release deploys AWS and Azure, for all three apps"
epic: "TBD"
owner: "drchinca"
status: "Draft"
created: "2026-12-04"
supersedes: []
---

# One staging release deploys AWS and Azure

> Theme spec: one engineer reads it once and starts. Fan-out is workflow code that lives in
> each repo and keeps working for every future release and merge.

## The goal

Cutting a staging release for an app (or merging into its `staging` branch) deploys that
app to Amazon Web Services (AWS) staging and to Azure Brighthive-Basic, with no one pushing to a special branch or
running a workflow by hand. The three apps are platform-core, brightbot and the webapp. One
place shows whether each cloud succeeded, and a failure on one cloud never stops the other.

## Why now

Staging is AWS-only today; Azure deploys hang off feature branches that are already merged
or that only one person remembers. On 2026-12-04 the upstream quality gate reached AWS
staging by hand and could not reach Azure at all (BH-1664 follow-up).

## What exists today (checked in the repos, 2026-12-04)

| App | AWS staging | Azure |
|---|---|---|
| platform-core | `deploy-staging.yml`: runs on a prerelease, `cdk deploy "Staging-BPC-*"` | `deploy-azure-k8s.yml`: push to `feature/multi-cloud-runtime-complete`, or manual run. Targets resource group `bh-demo` through the `azure-bh-demo` environment. |
| webapp | `deploy.yml`: runs on a published release, Amplify (prerelease means Staging) | `deploy-azure-k8s.yml`: push to `feature/azure-k8s-webapp`, or manual run. Same `bh-demo` target. |
| brightbot | no deploy workflow. A push to `staging` only runs the live evals (`evals.yaml`); `build-prod.yaml` builds the image on push to `main`. The LangGraph revision update is a separate manual step with owner approval, outside `.github/workflows`. | none in `.github/workflows`; the Azure install is the `brightagent-selfhost` chart |

## What to build

1. Trigger, same in all three repos: a published prerelease, and a merge into `staging`.
   Both start one run that calls the AWS deploy and the Azure deploy as two parallel jobs.
2. `brighthive-platform-core`, `brighthive-webapp` — turn the existing Azure workflow into a
   reusable one that the staging run calls. Remove the push-to-feature-branch trigger.
3. `brightbot` — add the Azure deploy job, calling the `brightagent-selfhost` chart install.
   Keep the LangGraph revision update as its own step that waits for a named approval.
4. All three — the Azure target (subscription, resource group, cluster) comes from one
   environment variable per repo, not a literal such as `bh-demo` in the workflow.
5. All three — a final job writes one summary: AWS result, Azure result, release tag, image
   tag. Each cloud's job runs even if the other fails, and the run is red if either failed.
6. `brighthive-e2e` — after a staging run, one health check per app per cloud against the
   real endpoints, run from the same workflow.

## Done when

- [ ] Publishing a prerelease in each of the three repos starts both clouds' deploys and
      shows one summary with two results.
- [ ] Merging a trivial change into `staging` does the same, with no branch push.
- [ ] Breaking the Azure job on purpose still lets the AWS job finish, and the run is red.
- [ ] No workflow contains a resource group, subscription or cluster name as a literal.
- [ ] The health check fails if either cloud serves a different version than the release tag.
- [ ] One deploy per cloud runs at a time per app; a second release waits, never overlaps.

## Don't do

- Do not read, create or rotate any credential. Azure sign-in stays on the existing
  `azure-bh-demo` environment's federated identity; if it must change, the owner confirms
  the exact name and target first.
- Do not run `terraform apply` from the staging run. Infrastructure drift stays a manual,
  reviewed step (`brighthive-deploy`).
- Do not touch production releases; this covers prereleases and `staging` only.
- Do not change what `staging` means for brightbot's LangGraph revision; approval stays.

## Open decisions

- **Merge-triggered deploys.** Until now, merging into `staging` deployed nothing, so
  approval-gated code could be staged without shipping. Making a merge deploy removes that.
  Recommendation: keep both triggers as asked, and give each repo a variable that turns the
  merge trigger off for a hold.
- **Azure target.** Decided: Brighthive-Basic is the only Azure subscription, so there is no
  second Azure environment to choose. Still open: the resource group and cluster inside it.
  Today's Azure workflows deploy to the `bh-demo` resource group, which `brighthive-deploy`
  treats as legacy and forbids modifying. Confirm whether staging on Azure uses `bh-demo` for
  now or a new group planned in `brighthive-deploy`.

## Where it lives

| Repo | What changes |
|---|---|
| `brighthive-platform-core` | staging run calls AWS and Azure deploys; Azure workflow made reusable |
| `brighthive-webapp` | same |
| `brightbot` | Azure deploy job added; LangGraph step stays approval-gated |
| `brighthive-e2e` | per-app, per-cloud health check |
| `brighthive-deploy` | owns the Azure target and infrastructure; unchanged by this spec |

**Tickets:** to be created, one per repo (all `issueType: Task`).
