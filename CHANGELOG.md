# Changelog

## 0.2.0 — 2026-12-22

- Operator Connections: on installs that support them, every Code Mode read and write of Google Ads, LinkedIn Ads, and Meta Ads runs on the signed-in person's own connection to that ad platform. When Loop refuses a call and asks you to connect a provider in Loop admin, connect it there once. sql_query still reads synced data without one.
- Code Mode is the only path to live ad data and ad changes: codemode_search finds a method, codemode_execute reads, and codemode_execute_write makes a change where writes are on. A write runs at once, with no approval step in Loop, so the skill now has the agent confirm each change with you first.
- Retired Google Ads tools: google_ads_report_run, google_ads_research_run, google_ads_action_plan, and google_ads_action_get.
- Retired Meta Ads tools: meta_ads_report_run, meta_ads_research_run, meta_ads_action_plan, and meta_ads_action_get.
- Retired LinkedIn Ads tools, added and withdrawn since 0.1.2: linkedin_ads_report_run, linkedin_ads_action_plan, and linkedin_ads_action_get.
- Retired shared action tools: provider_actions_decide and provider_actions_execute. Earlier actions stay readable through provider_actions_list and provider_actions_get.
- Retired Project selection tools: projects_current and projects_select. Every project-scoped call now names its Project with projectId, an id from projects_list.
- Retired administration tools, added and withdrawn since 0.1.2 and now done in Loop admin: admin_members_add, admin_members_list, admin_members_remove, admin_members_update_role, owner_grant, owner_list, owner_revoke, owner_tenant_create, owner_tenant_list, owner_tenant_update, owner_feedback_list, owner_feedback_update, and ads_sync_connections_enroll.
- Renamed before this release: feedback_submit and feedback_get are now submit_feedback and get_feedback.
- Codex requests only offline_access during initial authorization; Loop grants its own scopes on the server.
