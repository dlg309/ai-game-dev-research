# Review 2: Creative SPEC — Echo Mountain

**Later source update, December 2, 2026.** The main-branch review snapshot below is preserved for course evidence. A separate [published experimental branch](https://github.com/dlg309/EchoMountainGame/tree/0734794de0ae6575e9740eca744ea3f13a6f6080) contains a local account prototype and free roam. Its [QA record](https://github.com/dlg309/EchoMountainGame/blob/0734794de0ae6575e9740eca744ea3f13a6f6080/docs/QA.md) leaves the manual account journey open. See the [V3 reuse plan](/research/v3-unity-reuse) for what may carry into the fresh project.

**Status: proposed account extension; existing Unity gameplay remains the baseline.** This page specifies a reviewable player journey, not a claim that accounts, an API, or remote saves exist. The [game repository](https://github.com/dlg309/EchoMountainGame) owns implementation; this VitePress site documents the plan. Source check: [README](https://github.com/dlg309/EchoMountainGame/blob/main/README.md), [status](https://github.com/dlg309/EchoMountainGame/blob/main/docs/STATUS.md), [QA](https://github.com/dlg309/EchoMountainGame/blob/main/docs/QA.md), and [milestones](https://github.com/dlg309/EchoMountainGame/blob/main/PLANS.md), accessed **November 26, 2026**.

## Purpose and audience

Echo Mountain asks players to find a line down Glacier Pass, land tricks, compare results, and improve on a short retry. **[Assumption]** IS218 classmates and casual desktop players will value a clear first run and a private record of progress; classmate review and playtesting must test that assumption. The immediate target is a Windows desktop Unity game. The site should also explain the design clearly on a phone; phone gameplay is not a current target.

| Status | Scope |
| --- | --- |
| **Current [Fact]** | Unity Glacier Pass has Pine and Summit lines, Jump practice, downhill riding, steering/carving and braking, marked rollers, pop/spin/grab tricks, landing-based scoring, results, retry, local records, and current-attempt replay. [README](https://github.com/dlg309/EchoMountainGame/blob/main/README.md) and [status](https://github.com/dlg309/EchoMountainGame/blob/main/docs/STATUS.md) describe these features. The latest status reports 41/41 PlayMode tests and a Windows build; it also leaves manual feel and reported restart-persistence concerns open. |
| **Proposed for Review 2** | Optional sign-up/sign-in, remote run saving, a private history, and account settings. These require an account service and are **not implemented** in the Unity project. Keep local play available while evaluating them. |
| **Future / unverified** | Free-roam mode, persistent ghosts, authored powder/ice zones, and expanded terrain. The checked game sources do not verify free-roam as a current mode. |

## Player workflow and small stories

**Proposed journey:** sign up/sign in → play a Pine or Summit run → save the completed run → view private history → change account settings. A local-only player can still play the current course; the account steps describe a possible extension.

| Story | Acceptance criteria — **PLANNED**, not run |
| --- | --- |
| **1. Account access.** As a player, I can create an account or sign in to reach my records. | Valid credentials open only my session; invalid credentials show an error without creating a session; sign-out removes access to private history. |
| **2. Ride.** As a player, I can choose a line, carve, use a ramp/roller for a trick, and see my result. | Pine and Summit each reach Results with route, time, speed, and score; retry starts a fresh run. Confirm with a physical keyboard in a Windows build. |
| **3. Save a run.** As a signed-in player, I can save a completed result. | One completed run creates at most one record with route, time, score, timestamp, and rules version; an interrupted request gives a clear retry state without duplicates. Client values are treated as untrusted. |
| **4. Private history.** As a player, I can review my saved runs. | History lists only my records, with an empty state; another account or a signed-out request cannot read them, including by changing a record ID. |
| **5. Settings.** As a player, I can edit my display name and sign out. | Invalid names are rejected; a valid change persists after sign-in; signing out blocks subsequent private requests. No password is stored by the game client. |

## Technology, data flow, and authorization

**Current choices [Fact]:** Unity 6.3 LTS/C# owns gameplay, local JSON records, and replay; VitePress/GitHub Pages publishes these documents. GitHub Pages is a static host and does not provide the proposed game API.

**Candidate extension [Proposed, not selected]:** keep Unity as client; evaluate a small ASP.NET Core HTTPS API, a maintained identity provider, and a server-owned SQLite run store for a single-host prototype. Compare a hosted PostgreSQL store if multi-instance hosting or backup requirements justify it. The simpler alternative is to keep the current local-only records: fewer dependencies and no account data, but no private cross-device history. Confirm hosting, cost, provider, consent, and deletion rules before adopting the extension. See the [engineering plan](/spec/tech-spec) for the current offline architecture.

```text
Unity result → authenticated HTTPS request → API verifies identity and ownership
             → validates fields, completion evidence, and duplicate key
             → server-owned run row → owner-filtered history response
```

**Authorization rule [Proposed]:** the API derives player ID from a verified server-side session/token, never from a client-supplied owner field. It checks that ID on every history, settings, and record request; database queries filter by that ID. Rate-limit writes and keep credentials out of this site and Unity source. A client-reported physics score cannot be proven fair by a hash or authentication alone. Until a trustworthy server validation method is designed and tested, saved scores are **personal, unverified results**, not competitive rankings.

**Pattern choice [Proposed]:** a repository boundary (`RunStore`) between run logic and local or remote storage would isolate serialization, retries, and authorization-aware API calls. A simpler direct call from the Results screen has less code for a local-only prototype, but mixes UI, persistence, and network failures. Add the boundary only when remote saving is approved; it adds an interface and mapping work. Server authorization remains required regardless of client structure.

## Review, checks, and measure

**AI feedback [Attempted, November 26]:** an AI draft review identified two scope risks: presenting accounts as already built and treating a saved client score as verified. **Chosen scope [Proposed]:** document five testable steps and a private, unranked save path; defer leaderboard integrity, free-roam, and a mobile game. This is design feedback, not a Unity test or classmate review.

### Real classmate feedback and resulting revisions — PENDING

**[Planned]** Ask a classmate to follow this page from the home navigation and explain which features exist today, then review the account flow and one privacy criterion. Record reviewer/date, exact feedback or issue link, revision and reason, fixing commit, and reviewer retest in the [peer-review log](/reviews/). **No Review 2 classmate feedback or resulting revision is claimed yet.**

| Planned check | Evidence to record |
| --- | --- |
| **PLANNED — keyboard** | Windows build: line selection, steer/brake, pop/trick, Results, retry, focus loss; device and failures. |
| **PLANNED — phone** | At common phone widths, read this SPEC and navigate the site without clipped tables or inaccessible links. If account screens are later built, check their layout separately. |
| **PLANNED — privacy/authentication** | Signed-out and cross-account reads/writes fail server-side; inspect account data, consent, deletion path, and credential handling. |
| **PLANNED — persistence** | Complete/save/restart/sign in/history, duplicate retry, failed network request, and local record recovery on a named Windows build. |

**Success metric [Proposed]:** at least **4 of 5 first-time classmates** can complete a Pine run, find its result, and correctly identify whether it is saved locally or to an account without coaching. Measure with an observation checklist and task-completion tally in the review log; no participants or result have been recorded. For source and career context, see the [Unity game](https://github.com/dlg309/EchoMountainGame) and the separate [IS218 career research site](https://dlg309.github.io/ai-career-portfolio-plan/).
