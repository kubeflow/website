+++
title = "Contributing"
description = "Guidelines for contributing to Kubeflow"
weight = 20
aliases = ["/docs/contributing/"]
+++

This document is the single source of truth for how to contribute to Kubeflow.
We'd love to accept your patches and contributions to this project.
There are just a few small guidelines you need to follow.

## Getting Started

### Sign off your commits

Kubeflow uses Developer Certificate of Origin ([DCO](https://github.com/apps/dco/)).

Check [this page](https://github.com/kubeflow/community/tree/master/dco-signoff-hook#signing-off-commits)
to learn how to sign off your contributions.

### Follow the code of conduct

Please make sure to read and observe our [Code of Conduct](https://github.com/kubeflow/community/blob/master/CODE_OF_CONDUCT.md)
and [inclusivity document](https://github.com/kubeflow/community/blob/master/INCLUSIVITY.md).

## Membership

Details about the different types of Kubeflow members as well as membership requirements and privileges
can be found at [the community membership document](https://github.com/kubeflow/community/blob/master/community-membership.md).

**Note**: Anyone can contribute to Kubeflow, joining the Kubeflow organization is not a mandatory step.

### Companies/organizations

If your company has adopted Kubeflow internally, we encourage you to add
yourself to [ADOPTERS.md](https://github.com/kubeflow/community/blob/master/ADOPTERS.md)!

If you want your employee's GitHub contributions to be attributed to your company,
please ask them to set the company field in their GitHub profile.

## Your first contribution

### Find something to work on

Help is always welcome!
For example, documentation (like the text you are reading now) can always use improvement.
There's always code that can be clarified and variables or functions that can be renamed or commented.
There's always a need for more test coverage.
You get the idea - if you ever see something you think should be fixed, you should own it.
Here is how you get started.

### Starter issues

To find Kubeflow issues that make good entry points:

- Start with issues labeled **good first issue** that are not already assigned. For documentation updates, see the [kubeflow/website issues](https://github.com/kubeflow/website/issues).
- If you're looking for code contributions, check out the issues in some of the following repositories:
  - [kubeflow/pipelines](https://github.com/kubeflow/pipelines/issues)
  - [kubeflow/trainer](https://github.com/kubeflow/trainer/issues)
  - [kubeflow/hub](https://github.com/kubeflow/hub/issues)
  - [kubeflow/notebooks](https://github.com/kubeflow/notebooks/issues)
- For issues that require deeper knowledge of one or more technical aspects, look at issues labeled **help wanted**.
- Examine the issues in any of the [Kubeflow repositories](https://github.com/kubeflow).

### Issue assignment and PR etiquette

To ensure smooth collaboration and avoid duplicate work, please follow these guidelines when working on issues:

#### Before starting work on an issue

- **Discuss on an issue first**: Before starting work, search open issues and PRs so you do not duplicate effort already in flight. If no issue exists, open one to discuss the proposed change. If you want to share prototype code during discussion, link to a branch or diff on your fork instead of opening a PR, to avoid unnecessary CI and review costs.
- **Wait for the `ready-for-pr` label**: Before opening a PR, ensure the associated issue has the `ready-for-pr` label applied by a Kubeflow organization member or maintainer (by commenting `/ready-for-pr` on the issue). Applying this label indicates consensus on direction and that maintainers are ready to review a PR. Please let maintainers triage issues as bandwidth allows instead of pinging individual maintainers.
- **Check if the issue is already assigned**: If an issue already has someone assigned to it, that person is actively working on it. Do not assign yourself to that issue or create a PR for it without coordination.
- **Self-assign before starting work**: When you decide to work on an issue, assign yourself to it first by commenting `/assign` or manually assigning yourself. This signals to others that you're working on it and prevents duplicate efforts.
  - If multiple people have commented expressing interest but no one has self-assigned yet, the first person to actually self-assign gets the issue
  - Simply commenting "I'd like to work on this" without self-assigning doesn't reserve the issue
- **Communicate before taking over**: If you want to work on an assigned issue:
  - Check the activity on the issue - has the assignee been active recently?
  - If the assignee has been inactive for more than 2-3 weeks, you can politely ask in a comment if they're still working on it
  - Wait for a response before assigning yourself or starting work
  - Maintainers can help reassign stale issues if needed
- **One issue, one assignee**: Issues should generally have only one person assigned at a time. If you'd like to collaborate, coordinate with the current assignee first.

#### When creating a pull request

- **Ensure the issue has the `ready-for-pr` label**: In repositories where the PR admission gate is enabled, pull requests (both *Draft* and *Ready for review*) from contributors outside the Kubeflow organization must close an issue in that repository that a maintainer has labeled `ready-for-pr`. PRs without a linked `ready-for-pr` issue will be automatically closed without review.
  - If your PR was closed by the admission bot, open or find an issue describing the change, ask a maintainer to comment `/ready-for-pr` on it, add `Fixes #<issue-number>` on its own line in your PR description, and reopen the PR.
- **Link your PR to the issue**: Always reference the issue number on its own line in your PR description (e.g., `Fixes #123` or `Closes #456` when the PR fully resolves the issue, or `Part of #123` / `Related: #123` when an agreed issue takes multiple PRs). This tracks progress, satisfies the admission check, and prevents duplicate PRs.
- **Keep PRs small and focused**: Small PRs focused on a single issue are easier to review, test, and keep up to date. For typo or documentation cleanups, review the whole file and group related fixes into a single issue and PR rather than opening multiple small PRs.
- **Check for existing PRs**: Before creating a PR, check if there's already an open PR addressing the same issue. If there is:
  - Review the existing PR first
  - If you have improvements or a different approach, consider commenting on the existing PR or coordinating with its author
  - Avoid creating duplicate PRs unless coordinated with maintainers
  - If it is agreed that you are taking over an existing PR, address the remaining review comments clearly in the newly created PR.

- **Respect the assignment**: Don't create a PR for an issue that's assigned to someone else unless:
  - You've coordinated with them
  - The issue has been reassigned to you
  - A maintainer has explicitly asked for additional contributions

#### Requesting pull request reviews

Maintainers have limited availability and a large queue of PRs to review.
Reviewers are notified of new PRs through GitHub, and your PR will be reviewed as capacity allows.

Please do not reach out to maintainers directly (DMs, email, Slack, or repeated `@`-mentions)
to ask for a review. Keep all discussion on the PR, and be patient.

To help your PR get reviewed sooner:

- Make sure CI passes.
- Explain the what and why in the PR description.
- Respond promptly to review feedback.
- Address the `@coderabbitai` comments (where enabled).
- Attend [public calls](community.md#kubeflow-community-meetings) to increase the visibility and awareness of your PRs.

Following these guidelines helps maintain a collaborative and efficient community, reduces wasted effort, and ensures everyone's contributions are valued.

### Contributions outside the Kubeflow components (including non-technical contributions)

- **Documentation**: Contribute to technical documentation by improving the accuracy and clarity of Kubeflow technical documentation and/or fixing stale information and ensuring all new content follows the standards set in the [Kubeflow Documentation Style Guide](style-guide.md).
- **Blog posts**: Write about Kubeflow for the Kubeflow blog or CNCF publications to help the community learn more about the project. Topics can include lessons from real-world use cases, Kubeflow integrations, release news, contribution stories, or practical guidance.
- **Event outreach**: Raise awareness of Kubeflow by speaking at events, representing Kubeflow at community booths or tables, helping organize events, or serving on program committees or as a program chair.
- **Community engagement**: Engage with end users and contributors in the Kubeflow community by participating in or leading community meetings, managing or promoting social media, and discussing ways to enrich the Kubeflow ecosystem.
- **Technical content**: Create webinars, demos, tutorials, publications, e-books, books, and white papers that showcase Kubeflow use cases, integrations, and solution architectures.
- **Website contributions**: Contribute to website design, create new content, maintain the website, or review PRs.

## Owners files and PR workflow

Our PR workflow is nearly identical to Kubernetes'.
Most of these instructions are a modified version of Kubernetes' [contributors](https://github.com/kubernetes/community/blob/master/contributors/guide/README.md)
and [owners](https://github.com/kubernetes/community/blob/master/contributors/guide/owners.md#code-review-using-owners-files) guides.

### Overview of OWNERS files

OWNERS files are used to designate responsibility over different parts of the Kubeflow codebase.
Today, we use them to assign the **reviewer** and **approver** roles used in our two-phase code review process.
Our OWNERS files were inspired by [Chromium OWNERS files](https://chromium.googlesource.com/chromium/src/+/master/docs/code_reviews.md),
which in turn inspired [GitHub's CODEOWNERS files](https://help.github.com/articles/about-codeowners/).

The velocity of a project that uses code review is limited by the number of people capable of reviewing code.
The quality of a person's code review is limited by their familiarity with the code under review.
Our goal is to address both of these concerns through the prudent use and maintenance of OWNERS files

<a name="owners-1"></a>

### OWNERS

Each directory that contains a unit of independent code or content may also contain an OWNERS file.
This file applies to everything within the directory, including the OWNERS file itself, sibling files, and child directories.

OWNERS files are in YAML format and support the following keys:

- `approvers`: a list of GitHub usernames or aliases that can `/approve` a PR
- `labels`: a list of GitHub labels to automatically apply to a PR
- `options`: a map of options for how to interpret this OWNERS file, currently only one:
  - `no_parent_owners`: defaults to `false` if not present; if `true`, exclude parent OWNERS files.
    Allows the use case where `a/deep/nested/OWNERS` file prevents `a/OWNERS` file from having any
    effect on `a/deep/nested/bit/of/code`
- `reviewers`: a list of GitHub usernames or aliases that are good candidates to `/lgtm` a PR
- `emeritus_approvers` a list of GitHub usernames of folks who were previously in the `approvers`
  section, but are no longer actively approving code. Please see [below](#emeritus) for more details.

All users are expected to be assignable.
In GitHub terms, this means they are either collaborators of the repo, or members of the organization to which the repo belongs.

A typical OWNERS file looks like:

```yaml
approvers:
  - alice
  - bob # this is a comment
reviewers:
  - alice
  - carol # this is another comment
  - sig-foo # this is an alias
```

#### Emeritus

It is inevitable, but there are times when someone may shift focuses, change jobs or step away from
a specific area in the project for a time. These people may be domain experts over certain areas of
the codebase, but can no longer dedicate the time needed to handle the responsibilities of
reviewing and approving changes. They are encouraged to add themselves as an “emeritus”
approver under the `emeritus_approvers` key.

GitHub usernames listed under the `emeritus_approvers` key can no longer approve code
(use the /approve command) and will be ignored by prow for assignment. However, it can still be
referenced by a person looking at the OWNERS file for a possible second or more informed opinion.

When a contributor returns to being more active in that area, they may be promoted back to a
regular approver at the discretion of the current approvers.

```yaml
emeritus_approvers:
  - david
  - emily
```

#### OWNERS_ALIASES

Each repo may contain at its root an OWNERS_ALIAS file.

OWNERS_ALIAS files are in YAML format and support the following keys:

- `aliases`: a mapping of alias name to a list of GitHub usernames

We use aliases for groups instead of GitHub Teams, because changes to GitHub Teams are not publicly auditable.

A sample OWNERS_ALIASES file looks like:

```yaml
aliases:
  sig-foo:
    - david
    - erin
  sig-bar:
    - bob
    - frank
```

GitHub usernames and aliases listed in OWNERS files are case-insensitive.

### The code review process

- The **author** submits a PR
- Phase 0: Automation suggests **reviewers** and **approvers** for the PR
  - Determine the set of OWNERS files nearest to the code being changed
  - Choose at least two suggested **reviewers**, trying to find a unique reviewer for every leaf
    OWNERS file, and request their reviews on the PR
  - Choose suggested **approvers**, one from each OWNERS file, and list them in a comment on the PR
- Phase 1: Humans review the PR
  - **Reviewers** look for general code quality, correctness, sane software engineering, style, etc.
  - Anyone in the organization can act as a **reviewer** with the exception of the individual who
    opened the PR
  - If the code changes look good to them, a **reviewer** types `/lgtm` in a PR comment or review;
    if they change their mind, they `/lgtm cancel`
  - Once a **reviewer** has `/lgtm`'ed, [prow](https://prow.k8s.io)
    ([@google-oss-prow](https://github.com/apps/google-oss-prow)) applies an `lgtm` label to the PR
- Phase 2: Humans approve the PR
  - The PR **author** `/assign`'s all suggested **approvers** to the PR, and optionally notifies
    them (eg: "pinging @foo for approval")
  - Only people listed in the relevant OWNERS files, either directly or through an alias, can act
    as **approvers**, including the individual who opened the PR
  - **Approvers** look for holistic acceptance criteria, including dependencies with other features,
    forwards/backwards compatibility, API and flag definitions, etc
  - If the code changes look good to them, an **approver** types `/approve` in a PR comment or
    review; if they change their mind, they `/approve cancel`
  - [prow](https://prow.k8s.io) ([@google-oss-prow](https://github.com/apps/google-oss-prow)) updates its
    comment in the PR to indicate which **approvers** still need to approve
  - Once all **approvers** (one from each of the previously identified OWNERS files) have approved,
    [prow](https://prow.k8s.io) ([@google-oss-prow](https://github.com/apps/google-oss-prow)) applies an
    `approved` label
- Phase 3: Automation merges the PR:
  - If all of the following are true:
    - All required labels are present (eg: `lgtm`, `approved`)
    - Any blocking labels are missing (eg: there is no `do-not-merge/hold`, `needs-rebase`)

  - And if any of the following are true:
    - there are no presubmit prow jobs configured for this repo
    - there are presubmit prow jobs configured for this repo, and they all pass after automatically
      being re-run one last time

  - Then the PR will automatically be merged

### Quirks of the process

There are a number of behaviors we've observed that while _possible_ are discouraged, as they go
against the intent of this review process. Some of these could be prevented in the future, but this
is the state of today.

- An **approver**'s `/lgtm` is simultaneously interpreted as an `/approve`
  - While a convenient shortcut for some, it can be surprising that the same command is interpreted
    in one of two ways depending on who the commenter is
  - Instead, explicitly write out `/lgtm` and `/approve` to help observers, or save the `/lgtm` for
    a **reviewer**
  - This goes against the idea of having at least two sets of eyes on a PR, and may be a sign that
    there are too few **reviewers** (who aren't also **approver**)
- Technically, anyone who is a member of the Kubeflow GitHub organization can drive-by `/lgtm` a
  PR
  - Drive-by reviews from non-members are encouraged as a way of demonstrating experience and
    intent to become a collaborator or reviewer
  - Drive-by `/lgtm`'s from members may be a sign that our OWNERS files are too small, or that the
    existing **reviewers** are too unresponsive
  - This goes against the idea of specifying **reviewers** in the first place, to ensure that
    **author** is getting actionable feedback from people knowledgeable with the code
- **Reviewers**, and **approvers** are unresponsive
  - This causes a lot of frustration for **authors** who often have little visibility into why their
    PR is being ignored
  - Many **reviewers** and **approvers** are so overloaded by GitHub notifications that @mention'ing
    is unlikely to get a quick response
  - If an **author** `/assign`'s a PR, **reviewers** and **approvers** will be made aware of it on
    their [PR dashboard](https://k8s-gubernator.appspot.com/pr)
  - An **author** can work around this by manually reading the relevant OWNERS files,
    `/unassign`'ing unresponsive individuals, and `/assign`'ing others
  - This is a sign that our OWNERS files are stale; pruning the **reviewers** and **approvers** lists
    would help with this
  - It is the PR **authors** responsibility to drive a PR to resolution. This means if the PR **reviewers** are unresponsive they should escalate as noted below
    - e.g ping **reviewers** in a timely manner to get it reviewed
    - If the **reviewers** don't respond look at the OWNERs file in root and ping **approvers** listed there
- **Authors** are unresponsive
  - This costs a tremendous amount of attention as context for an individual PR is lost over time
  - This hurts the project in general as its general noise level increases over time
  - Instead, close PR's that are untouched after too long (we currently have a bot do this after 90 days)

## Automation using OWNERS files

### [`prow`](https://github.com/kubernetes-sigs/prow)

Prow receives events from GitHub, and reacts to them. It is effectively stateless. The following
pieces of prow are used to implement the code review process above.

- [cmd: tide](https://github.com/kubernetes-sigs/prow/tree/main/cmd/tide)
  - per-repo configuration:
    - `labels`: list of labels required to be present for merge (eg: `lgtm`)
    - `missingLabels`: list of labels required to be missing for merge (eg: `do-not-merge/hold`)
    - `reviewApprovedRequired`: defaults to `false`; when true, require that there must be at least
      one [approved pull request review](https://help.github.com/articles/about-pull-request-reviews/)
      present for merge
    - `merge_method`: defaults to `merge`; when `squash` or `rebase`, use that merge method instead
      when clicking a PR's merge button
  - merges PR's once they meet the appropriate criteria as configured above
  - if there are any presubmit prow jobs for the repo the PR is against, they will be re-run one
    final time just prior to merge
- [plugin: assign](https://prow.k8s.io/command-help#assign)
  - assigns GitHub users in response to `/assign` comments on a PR
  - unassigns GitHub users in response to `/unassign` comments on a PR
- [plugin: approve](https://prow.k8s.io/command-help#approve)
  - per-repo configuration:
    - `issue_required`: defaults to `false`; when `true`, require that the PR description link to
      an issue, or that at least one **approver** issues a `/approve no-issue`
    - `implicit_self_approve`: defaults to `false`; when `true`, if the PR author is in relevant
      OWNERS files, act as if they have implicitly `/approve`'d
  - adds the `approved` label once an **approver** for each of the required
    OWNERS files has `/approve`'d
  - comments as required OWNERS files are satisfied
  - removes outdated approval status comments
- [plugin: blunderbuss](https://github.com/kubernetes-sigs/prow/tree/main/pkg/plugins/blunderbuss)
  - determines **reviewers** and requests their reviews on PR's
- [plugin: lgtm](https://prow.k8s.io/command-help#lgtm)
  - adds the `lgtm` label when a **reviewer** comments `/lgtm` on a PR
  - the **PR author** may not `/lgtm` their own PR
- [pkg: k8s.io/test-infra/prow/repoowners](https://github.com/kubernetes-sigs/prow/tree/main/pkg/repoowners)
  - parses OWNERS and OWNERS_ALIAS files
  - if the `no_parent_owners` option is encountered, parent owners are excluded from having
    any influence over files adjacent to or underneath of the current OWNERS file

## Maintaining OWNERS files

OWNERS files should be regularly maintained.

We encourage people to self-nominate or self-remove from OWNERS files via PR's. Ideally in the future
we could use metrics-driven automation to assist in this process.

We should strive to:

- grow the number of OWNERS files
- add new people to OWNERS files
- ensure OWNERS files only contain org members and repo collaborators
- ensure OWNERS files only contain people are actively contributing to or reviewing the code they own
- remove inactive people from OWNERS files

Bad examples of OWNERS usage:

- directories that lack OWNERS files, resulting in too many hitting root OWNERS
- OWNERS files that have a single person as both approver and reviewer
- OWNERS files that haven't been touched in over 6 months
- OWNERS files that have non-collaborators present

Good examples of OWNERS usage:

- there are more `reviewers` than `approvers`
- the `approvers` are not in the `reviewers` section
- OWNERS files that are regularly updated (at least once per release)
