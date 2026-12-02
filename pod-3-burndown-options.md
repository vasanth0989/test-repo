# Chesapeake on the Status & Burndown page: what moves the 21%

Figures are from the page as pulled from Jira on 2026-12-01.

## 1. How the number is made

The page shows story points accepted divided by story points ticketed. Canceled stories do not count. Stories in progress count as zero until they are accepted.

| Row | Accepted | Ticketed | Share |
|---|---|---|---|
| Team setup and shared work | 15 | 38 | 37% on the page |
| Cap 2, OPF API Integration | 6 | 31 | 19% |
| Cap 3, Wire Rail to OPF Fulfillment | 0 | 29 | 0% |
| Cap 10, Wire II | 45 | 130 | 35% |
| Cap 22, VPN Appliance Replacement | 0 | 32 | 0% |
| Cap 23, Okta to Capital One SSO | 6 | 35 | 17% |
| Cap 25, Reports to OneLake | 0 | 42 | 0% |
| **Chesapeake** | **72** | **337** | **21%** |

Erie shows 30% and Lawrence 31%.

Three of the seven rows are at zero and hold 103 of the 337 points. Two of them, VPN and reports, are work the team has not been asked to start.

## 2. Two rules of thumb

- Taking 10 points out of the total adds about 0.65 of a percentage point.
- Getting a 5-point story accepted adds about 1.5 percentage points.

So an accepted story is worth more than four times a cut of the same size. To reach 30% by cutting alone, the total would have to fall from 337 to 240, which is not credible. To reach 30% by delivery alone, 29 more points have to be accepted.

## 3. What each change gains

| Change | Accepted / ticketed | Share |
|---|---|---|
| Today | 72 / 337 | 21.4% |
| Reports to OneLake shown as not a Phase 1 build item (42 points out) | 72 / 295 | 24.4% |
| The same, and VPN re-pointed to the team's part (32 becomes 19) | 72 / 282 | 25.5% |
| The same, and Okta re-pointed (35 becomes 29) and two setup stories corrected (5 points out) | 72 / 271 | 26.6% |
| No scope change; the five stories now in progress are accepted (17 points) | 89 / 337 | 26.4% |
| No scope change; the eight stories of the current sprint are accepted (29 points) | 101 / 337 | 30.0% |
| Reports out, and the five stories in progress accepted | 89 / 295 | 30.2% |
| Reports out, and the sprint's eight stories accepted | 101 / 295 | 34.2% |
| All scope changes, and the sprint's eight stories accepted | 101 / 271 | 37.3% |

At program level, taking the reports capability out moves the page's overall figure from 24% to about 25% (167 of 659).

## 4. Recommendation, in this order

### 4.1 Get finished and nearly finished work accepted

This is the largest lever and needs no explanation to anyone.

| Story | Points | State |
|---|---|---|
| ENTPMTS-146773, pain.001 V9 output in the mapping library | 5 | In Progress. The code is committed and the pipeline is green; it needs the merge. |
| ENTPMTS-145515, field-level validation in the Wire II API contract | 5 | In Progress |
| ENTPMTS-145619, Submitter onboarding to DevExchange and deploy to dev | 3 | In Progress. The Submitter is no longer registered in DevExchange, so the story is smaller than written: deploy to dev with a health check. Rewrite and close it on that. |
| ENTPMTS-146048, follow-up on architect approval and data share | 2 | In Progress |
| ENTPMTS-146768, Submitter repository from the Fargate template | 2 | In Progress |

Also check two setup stories that still show Backlog although the work appears to exist. Each one accepted is worth about 1.5 percentage points:

- ENTPMTS-143505, pipelines for the mapper library and the Wire II API repositories (5). The mapper pipeline runs and publishes today.
- ENTPMTS-143504, dev environment and secrets for the Wire II service (5).

The rest of the current sprint (ENTPMTS-143560, 143564, 146757, 146767, 146769) brings the sprint's total on the page to 29 points. If the sprint closes as planned, the team is at 30% with no scope change.

### 4.2 Show Reports to OneLake as not a Phase 1 build item

- 14 stories, 42 points, all Backlog.
- The position already taken in the program: the OPF reports stay in CMOD until OPF is decommissioned, and moving data to OneLake is Phase 2.
- The page already has this treatment for Cap 21 and Cap 24: greyed, "Not a Phase 1 build item", not scored.
- Ask for the same for Cap 25. The stories stay in Jira; nothing is canceled.
- Gain: 21.4% to 24.4%.
- Open point to close first: the written confirmation that the reports may stay in CMOD until OPF is decommissioned.

### 4.3 Re-point VPN to the team's part

The page itself says the scope is smaller than first assumed (one of the two account types). Network engineering, FIS and the data centre teams do the changes; the team inventories, coordinates, validates and tracks. Proposal for the story owners, 32 points becomes 19:

| Story | Now | Proposed | Why |
|---|---|---|---|
| ENTPMTS-146339, inventory connectivity requirements | 3 | 2 | One account type |
| ENTPMTS-146340, spike on the order of SSO and SD-WAN | 2 | 2 | |
| ENTPMTS-146341, confirm the FIS-side changes | 3 | 2 | A confirmation, not a build |
| ENTPMTS-146342, identify the user population | 3 | 2 | One account type |
| ENTPMTS-146343, track the network design and TDD update | 2 | 1 | Tracking another team's ticket |
| ENTPMTS-146344, change control milestone | 1 | 1 | |
| ENTPMTS-146345, validate in non-prod and with a pilot group | 5 | 3 | One account type |
| ENTPMTS-146346, cutover plan, runbook, communications | 3 | 2 | |
| ENTPMTS-146347, production cutover and hypercare | 5 | 2 | Network engineering performs the cutover |
| ENTPMTS-146348, verify the VPN devices are no longer used | 2 | 1 | |
| ENTPMTS-146349, decommission the VPN devices | 3 | 1 | Done by the data centre and FIS; the team tracks it |

Gain on its own: about 0.9 of a percentage point.

### 4.4 Re-point Okta the same way, and correct two setup stories

Okta, 35 points becomes 29:

| Story | Now | Proposed | Why |
|---|---|---|---|
| ENTPMTS-145958, migrate PO and OVA authentication | 5 | 3 | The SSO team and FIS configure it; one account type |
| ENTPMTS-146353, configure and validate in UAT | 5 | 3 | One account type |
| ENTPMTS-145960, audit logging and retention | 2 | 1 | Provided by the SSO platform; the team confirms it |
| ENTPMTS-146355, retire the DFS Okta apps and the FIS trust | 2 | 1 | Done by the identity team; the team tracks it |

Setup:

- ENTPMTS-143523, complete the FIS SOW and paperwork (3). It is with supplier management, legal and leadership, not with the team. Move it out of the team's epic.
- ENTPMTS-143506, confirm test data and UAT sandbox access (5). The cleanup of this epic sized it at 3.

Gain of 4.4 on its own: about 0.7 of a percentage point.

## 5. What not to do

- Do not lower points on Wire II stories to move the number. The page lists every story with its points, and the same stories were sized in sprint planning.
- Do not cancel the resilience stories (circuit breaker, regional takeover, second region). They can be sequenced after the first release, but they are still Phase 1 work and would come back.

## 6. Three things to raise with whoever maintains the page

- The Cap 10 text says "3 of its non-canceled stories are Accepted" and that all engineering work sits with one engineer. The table under it shows 11 accepted, and three engineers hold stories.
- The Cap 3 text says 34 points; the stories listed add up to 29.
- Stories in progress count as zero. A team in the middle of a sprint reads lower than a team that has just closed one. Ask which date the other pods' sprints closed on before comparing 21% with 30%.

The "Behind pace, 14 wks late" badge is a separate calculation. None of the changes above is known to move it; ask how it is computed.
