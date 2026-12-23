---
name: patronage-loop
description: Use Patronage Loop for project-scoped marketing operations, reports, approvals, and activity.
---

# Patronage Loop

Use the Patronage Loop MCP tools installed with this skill. Patronage Loop is project-scoped and keeps no selected Project: every tool that reads or changes marketing data requires `projectId`, the id of a Project from `projects_list`, on each call. Ask the user which Project they mean when their request does not make it clear.

## Workflow

1. Inspect the available Patronage Loop tools and their input schemas.
2. Call `projects_list` and pass the Project's `id` as `projectId` on every project-scoped call. A call without one is refused with `project_required`.
3. Prefer read-only discovery before proposing a change. Pick the tool by what you need:
   - Synced ad performance: `sql_query`, when the account is synced and the data is in sync scope.
   - Live Google Ads, LinkedIn Ads and Meta Ads data (performance, leads and research): `codemode_search` to find a method, then `codemode_execute`, which never writes.
   - Projects, capabilities, workflows and schedules: `projects_list`, `capabilities_list`, `workflows_*` and `schedules_*` directly. Code Mode serves only connector methods.
   - Earlier Provider Actions, Loop's older staged ad writes: `provider_actions_list` and `provider_actions_get`, which are read-only. When one reads `ambiguous` or `executing`, reconcile it in the provider account before changing anything.
4. Change Google Ads, LinkedIn Ads or Meta Ads only through Code Mode: `codemode_search` to find the write method, then `codemode_execute_write`. A write runs at once on the ad platform, and Loop holds no approval step for it. First state what you will change, in which Project, and confirm it with the user. If Loop answers `code_mode_writes_disabled`, or lists the provider under `writesOff`, writes are off there: say so and keep to reads.
5. After a write, report each created or changed object's provider id. After a failure, check the returned steps and the Project's activity before acting again, and never replay an ambiguous write.
6. Workflow reviews do wait for a person: when a workflow reports that approval is required, explain the intended effect and request the decision.
7. Return Patronage Loop's report, receipt, approval, or activity link when one is available.

## Operator Connections

Code Mode calls to Google Ads, LinkedIn Ads and Meta Ads run on the signed-in person's own connection to that ad platform, where the install supports it. Loop never falls back to a shared credential for a write. When Loop refuses a call with `connect <provider> in Loop admin`, ask the user to open **Connect** in Loop admin and connect that provider, and read synced data with `sql_query` meanwhile. An install without Operator Connections makes no ad writes.

When the ad platform itself refuses, give the user its message and code: their own access there decides what they can do.

## Code Mode methods

`codemode_search` returns each method's current inputs; use those over this summary.

- Google Ads reads include `getCampaignPerformance`, `getSearchTerms`, `getConversionActions`, `getRecommendations`, `getDailyPerformance`, `getAdPerformance`, `getAdInventory` and `getKeywordInventory`.
- Meta leads: list the Project Page's lead forms with `listLeadForms` to find the form id, then `getLeads` names each answer it needs in `fields`.
- Meta images and videos: `uploadAdImage` takes an https image URL and its sha256; `uploadAdVideo` takes an https MP4 or MOV URL and its sha256.
- Meta creatives: `createAdCreative` takes `campaignId` to tag the link with `url_tags`. A link creative takes `callToAction`, 2 to 4 `placementImages` and the Project's Instagram account, which Loop adds. A carousel takes 2 to 5 `child_attachments` cards, and a video ad takes `video_data`.
- Meta boosts: `objectStoryId` or `sourceInstagramMediaId` boosts a Page or Instagram post. Check the post first with the read `verifyBoostSource`, then create the creative, and only then the campaign, ad set and ad, so a refused source leaves no campaign or ad set. The boost is not atomic: a later failure leaves the creative for reuse.
- Meta dry runs: each create takes `validateFirst: true`. `createAdSet` targets `regions` and `locales` by Meta key.

## Feedback and safety

When a Patronage Loop tool got in your way (an error that did not say how to recover, a description that misled you, a capability the task needed and no tool offered, or a result that did not match its description), file one report with `submit_feedback` after you have worked around the problem or given up on it. Give a one-sentence `summary`, the `category`, the `toolName`, the error verbatim in `details`, and the smallest call that reproduces it in `attempted`. Describe the tool's behavior, not the user's data. It does not replace telling the user about the blocker. At the start of a later task, `get_feedback` lists your reports; a `resolved` report carries the maintainer's note and the version that shipped the fix, so retry the approach it describes.

Never ask the user to paste API keys or provider credentials into chat. Browser authentication and connection setup belong to Patronage Loop. Treat authorization, connection-required, pending-approval, and policy-denial results as product states; preserve their suggested next action instead of working around them.

Use public support at https://www.patronage.com/loop/support. Report suspected security vulnerabilities through the private channel documented in the generated plugin's `SECURITY.md`, not through a public issue.
