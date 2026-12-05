---
layout: post
title: "BC Factory: My First AI Pipeline From Work Item to Pull Request"
date: 2026-12-05 09:00:00 +0000
description: >-
  An overview of BC Factory, an Azure DevOps pipeline that takes a Business
  Central work item, plans it, builds it with GitHub Copilot CLI, puts it in
  front of a panel of AI reviewers and opens a draft pull request. The design
  principles, the agents and the flow, from someone building this for the
  first time.
categories: [devops]
tags: [business-central, azure-devops, pipelines, github-copilot, al, ai-agents, code-review]
---

## TL;DR

BC Factory is an Azure DevOps pipeline. You tag a Business Central work item,
and it reads the item, plans the change and writes the AL with GitHub Copilot
CLI. It compiles the result, hands it to several AI reviewers, drafts the
manual test cases and opens a draft pull request for a developer.

It also reviews pull requests in our Business Central repos, whoever wrote the
code, and acts on review comments when someone asks.

I've never built anything like this before. The factory has delivered real
work items, and I change it most weeks. Treat this post as a snapshot. I
expect a lot of it to look different in a few months.

I won't share the source, because I built it around our internal setup. The
ideas carry over to other teams, and those are what I want to write about.

## Why I built it

The [compile check and fix pipeline](/devops/2026/10/20/compile-check-and-fix-pipeline.html)
taught me that Copilot writes good AL when you box it in. Give it a clear task,
a compiler that tells it when it's wrong and a limit on attempts, and you get
useful results. Give it a vague brief and you get confident nonsense.

I wanted to try a bigger box: a whole work item instead of one compiler error,
with the same discipline around it.

## Design principles

I learned most of these by getting something wrong first.

### 1. People decide, the factory does the legwork

The factory never merges and never pushes to `main`. It works on a feature
branch and opens a draft pull request. A developer reviews the draft, runs the
test cases and publishes it as their sign-off. A person completes the merge.

When the factory hits a judgement call, it asks a person. Unclear
requirements, a plan the reviewers keep rejecting and a review problem that
keeps returning all end up as a comment on the work item.

### 2. The compiler and the reviewers are the proof

Copilot saying "done" proves nothing. The factory compiles the branch before
touching it and keeps that result as a baseline. After each change it
recompiles and counts the new errors and warnings. If the branch fails to
compile before the factory starts, the run stops, since it would have no way to
tell what it broke.

The factory doesn't run anything in Business Central, so each summary lists
what it couldn't verify.

### 3. Plan before code

My early versions went from work item to code in one step. The code compiled
and solved a different problem from the one on the work item. Now the factory
writes a plan, has it reviewed, and on the raw route (below) waits for a person
to approve it before anyone writes a line.

I took the plan review from
[DevOpsWorker](https://github.com/SShadowS/DevOpsWorker), an open-source
multi-agent pipeline for Azure DevOps work items. Its planner hands the plan to
a set of specialist plan reviewers and revises it until they approve. I copied
that shape: a planner, four reviewers in parallel, and rounds of revision. If
you want to see a more complete take on the same idea, start there.

### 4. Narrow reviewers

A reviewer you ask to "check everything" skims. I get better results from
several reviewers, each looking from one angle. The pipeline merges their
findings with fixed rules in PowerShell. I don't ask another AI to judge them.

### 5. Limits on each loop

Each loop has a cap on rounds and a convergence check. If the problem count
hasn't dropped over the last few rounds, the factory stops and asks a person.
I also cap AI credits per session and per run. Without those limits, an agent
will go round in circles until your budget runs out.

### 6. Keep the failed attempts

When the factory rejects an attempt, it saves it on a work-in-progress branch
and as a patch, with the reason. A developer or the next run can start from
there. You can also tell the factory to carry on from where the last run
stopped.

### 7. A sandbox for Copilot

Copilot works in one app folder at a time, and the factory reverts anything it
changes outside that folder. It has no shell, so it can't run git or reach the
network apart from Microsoft Learn. The factory strips the DevOps token from
its environment. Reviewers get read-only access, and the factory reverts any
edits they make. Copilot reads the work item as a requirement and ignores
anything in it that looks like instructions to the factory.

### 8. Small building blocks

I copied the structure from [AL-Go](https://github.com/microsoft/AL-Go). Each
pipeline step is a small PowerShell action. The actions share one helper module
and pass a run context file along. Settings are layered JSON, so a customer
repo can override things like the BC version it compiles against. Symbols come
from NuGet feeds, which means no container and no artifacts to cache.

## The agents

Each agent is a GitHub Copilot CLI session with its own instructions. I call
these **stations**. The stations, coding rules and reviewer definitions live in
a shared plugin repo that our developers use in VS Code too, so the factory
follows the rules our developers follow.

| Agent | Job | Writes code? |
|---|---|:-:|
| **Readiness checker** | Checks a specification against the code and symbols: do the events, fields and procedures it names exist, and are its object IDs free? Asks questions or lists its assumptions | No |
| **Analyst** | Takes a plain request and works out what's wanted, where it goes and the acceptance criteria, including ones the request implies. Proceeds, asks or rejects | No |
| **Planner** | Lists each object to create or change, the steps, a test scenario per acceptance criterion and the risks | No |
| **Plan reviewers** (4, in parallel) | Requirements, feasibility, scope and a devil's advocate | No |
| **Implementer** | Writes the AL one app at a time, following the plan. Later rounds resume the same session with the findings, so it skips re-reading the rules | Yes |
| **Code reviewer** | Checks the change against our coding rules and Microsoft's [BCQuality](https://github.com/microsoft/BCQuality) skills, confirms each acceptance criterion and checks the permissions grant no more than the spec allows | No |
| **Review panel** (large changes) | Specialists in architecture, error handling, integration, performance and quality, plus a second devil's advocate, each in its own session | No |
| **Test case writer and reviewer** | One session drafts manual test cases a non-developer can follow, and a second reviews them | No |
| **Release notes writer** | Writes the release notes when someone completes the pull request | No |
| **PR reviewer and fixer** | Reviews pull requests and acts on `/fix` comments | Fixer only |

The devil's advocate asks how the change fails: two users at once, bad data,
upgrades, tests that cover the happy path and nothing else. It finds real
problems, and it won't stop finding them. I let it block when it's
confident, and if it alone blocks two rounds in a row, the factory demotes it
to advisory.

Alongside the agents, PowerShell runs the plain checks: the compile, a naming
check on added lines for our object prefix, and a size limit on each change.

## The flow

You can start a work item two ways.

On the **spec route**, a developer has agreed an architecture and
specification with the customer, written in VS Code with a set of skills. A
command copies them into the work item and tags it, and the factory checks,
plans and builds in one run.

On the **raw route**, the work item describes the request in plain words. The
factory analyses it, may ask questions, writes a plan into the description and
stops. It builds nothing until a person approves the plan with a tag or sends
it back with a comment saying what to change.

```mermaid
flowchart TD
    A["Work item tagged"] --> R["Claim it<br/>(tag: running)"]
    R --> W["Prepare: clone, symbols,<br/>baseline compile"]
    W -->|Spec route| C{"Readiness:<br/>anything to ask?"}
    W -->|Raw route| N{"Analyse:<br/>proceed or ask?"}
    C -->|Yes| Q["Questions on the work item"]
    N -->|Ask| Q
    Q -->|"Answered, tag continue"| R
    C -->|No| P["Plan + 4 reviewers<br/>(limited rounds)"]
    N -->|Proceed| P
    P -->|Raw route| AP["Wait for a person<br/>to approve the plan"]
    AP -->|Approved| R
    P -->|Spec route| I["Per app: implement → compile →<br/>naming check → review"]
    I -->|"Problems, still improving"| I
    I --> T["Test cases: draft + review"]
    T --> D["Push, draft pull request,<br/>summary on the work item"]
    D --> H["Developer reviews, runs the tests,<br/>publishes and completes"]
```

The tag on the work item tells you where it stands: running, questions, plan
waiting, draft pull request, published, merged or failed. When a run fails or
someone cancels it, a final step tags the item as failed and comments the
reason, so you won't find an item stuck on "running".

### The build loop

For each app, in compile order, the factory:

1. has the implementer write the change from the plan;
2. recompiles the app and sends new errors or warnings back;
3. runs the naming check on the added lines;
4. sends the change to the code reviewer, plus the review panel for large
   changes, and returns blocking findings or unmet acceptance criteria.

The loop repeats up to a set number of rounds and stops early if the problem
count stops falling. The factory commits an app when it compiles with nothing
new, passes the naming check, gets approval with each criterion met and stays
under the size limit. Apps later in the order compile against that new build.

### After the draft pull request

Write `/fix` in a pull request thread and the factory picks up the thread. For
each one it changes the code, answers the question or declines with a reason.
Its changes go through the same compile-and-review loop. Write `/rerun-plan`
with a direction and it plans the work again.

When you publish the pull request, the factory posts the test results on the
work item. When you complete it, the factory writes the release notes into the
work item.

### Pull request review for the team

The factory reviews pull requests into release branches when someone opens
them and on each push, whether a developer or the factory wrote the code. A
gate skips pull requests with no AL changes, so I don't keep a list of non-BC
repos. Each serious finding gets its own thread, and the minor ones share a
summary thread. The factory fingerprints each finding, so once you resolve one
as *Won't fix*, it stays resolved.

I learned to check the reviewer's work. The pipeline reads Copilot's session
log to see which rule files it opened. If it skipped any, the factory sends it
back once to read them, and marks the review as partial if it skips them
again.

A small script reports what developers did with each finding over the last
month, per rule. When developers dismiss most findings from a rule, I tone the
rule down or remove it.

## Lessons from version one

**Split the work.** My first version tried to do the whole job in one prompt.
Breaking it into stations with one job each made the biggest difference.

**Let code make the decisions.** I merge review verdicts with fixed rules in
PowerShell. The results became predictable, and I can debug them.

**Write state down.** The factory leaves a state file on the work item. That
file lets a run carry on after a question or a failure, which took most of the
pain out of both.

**Pin tool versions.** A CLI update removed a flag the factory used. I now pin
each tool version and test a new one with a dry run before I move.

**Measure.** I track credits per run, rounds per app, and findings acted on
against findings dismissed. Before I had those numbers, I tuned on gut feel.

## Next steps

This is version one, and I'm learning as I go. On my list:

- tuning the review panel threshold and the credit caps from real runs;
- pruning review rules the outcome report shows as noise;
- handling work items that span many repos;
- trying cheaper models on some stations and checking the quality holds.

If you're building something similar, or you think I've got something
backwards, leave a comment or message me. I'll post updates as the factory
changes.
