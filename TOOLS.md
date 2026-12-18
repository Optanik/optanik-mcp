# Optanik MCP tools

The 121 tools on `https://app.optanik.com/mcp`, generated from the live public catalog (`https://app.optanik.com/api/public/mcp-catalog`). **Read** tools work with a Read-only key; **Full** tools need a Full access key.
Behind the tools, the same keys reach 457 documented workspace operations.

## Devices

| Tool | Access | What it does |
|---|---|---|
| `list_devices` | Read | List workspace devices. Optional status, search, and limit. Short summaries by default. |
| `get_device` | Read | Read one device by name or id, e.g. TCC-AXBot. Short summary by default. |
| `device_summary` | Read | Workspace device counts plus short device rows. |
| `optanik_devices` | Read | Search devices and inspect inventory, online status, and metrics. Prefer list_devices, get_device, or device_summary first. Calling a write path from this tool (reboot, scripts, Remote Control) requires Full access. |
| `get_device_event_log` | Read | Read a device's latest Event ID, source, and message from the last heartbeat. |

## Health

| Tool | Access | What it does |
|---|---|---|
| `optanik_health` | Read | Inspect fleet health, utilization, and per-device CPU, memory, and disk. |

## Notifications

| Tool | Access | What it does |
|---|---|---|
| `optanik_notifications` | Read | Read workspace alerts and notification settings. Changing Telegram, email, or alert rules requires Full access. |
| `list_notifications` | Read | List unread Optanik notifications for this workspace. |
| `clear_notifications` | Full | Clear every unread Optanik notification for this workspace. Same as Clear all unread. Full access. |
| `dismiss_notification` | Full | Dismiss one workspace notification by alert id or ticket_number. Full access. |

## Reports

| Tool | Access | What it does |
|---|---|---|
| `optanik_reports` | Read | Read dashboards, device health, patch compliance, inventory, and availability. Creating or emailing a scheduled report requires Full access. |

## Logs

| Tool | Access | What it does |
|---|---|---|
| `optanik_logs` | Read | Read task, agent, and activity logs for the workspace. |

## Patches

| Tool | Access | What it does |
|---|---|---|
| `optanik_patches` | Read | Inspect OS and third-party patch status. Scanning or installing patches requires Full access. |

## Security

| Tool | Access | What it does |
|---|---|---|
| `optanik_security` | Read | Read security posture and policies. Changing a policy or running a device security action requires Full access. |

## Groups

| Tool | Access | What it does |
|---|---|---|
| `optanik_groups` | Read | List built-in and custom device groups. Creating, updating, or changing membership requires Full access. |

## Software

| Tool | Access | What it does |
|---|---|---|
| `optanik_software` | Read | Browse installed software and packages. Creating, updating, or deploying a package requires Full access. |
| `create_software_package` | Full | Create a PowerShell, shell, or URL-backed installer package and optionally deploy it. Full access only. |

## Device configuration

| Tool | Access | What it does |
|---|---|---|
| `optanik_device_config` | Read | Device Configuration (GPO-like policies for Windows, macOS, Linux): read the catalog, policies, assignments and compliance, and queue checks. Creating, editing, assigning or applying policies requires Full access. |
| `search_device_config_catalog` | Read | Search the Device Configuration catalog by name, description or tags with optional OS, category and risk filters. |
| `list_device_config_policies` | Read | List configuration policies with the operating systems their settings cover, assignment counts and compliance summary. |
| `get_device_config_compliance` | Read | Effective policies and per-setting compliance (status, current value, errors) for one endpoint. |
| `device_config_check_now` | Read | Queue a compliance check (no changes) for a device, a policy's devices or a group. |
| `device_config_apply_now` | Full | Re-apply drifted or missing configuration now for a device, a policy's devices or a group. |

## Optanik Domain

| Tool | Access | What it does |
|---|---|---|
| `optanik_domain` | Read | Endpoints → Optanik Domain: read the workspace's Optanik-hosted Active Directory domain and every PC's join state, validate names. Creating the domain or joining/unjoining PCs requires Full access. |
| `get_domain_status` | Read | Domain status, domain controller health and backups, and every endpoint's join state and eligibility. |
| `domain_refresh_status` | Read | Ask Windows endpoints to report their domain join state now (no changes). |
| `create_domain` | Full | Create the workspace's Optanik-hosted Active Directory domain (DNS and NetBIOS name, time zone, optionally set on joined PCs). |
| `domain_join_devices` | Full | Join workgroup Windows PCs or a group to the workspace domain, with a restart now, scheduled or later. |
| `domain_unjoin_devices` | Full | Move PCs from the workspace domain back to a workgroup, with a restart. |

## DNS

| Tool | Access | What it does |
|---|---|---|
| `optanik_dns` | Read | Endpoints → Optanik Domain → Optanik DNS: list split DNS zones, records and per-device rule status, validate zone names. Creating or deleting zones, changing records, CSV import and overlay publishing require Full access. |
| `get_dns_overview` | Read | Optanik DNS zones, the domain controller DNS server (split-only check), overlay publishing and every device's split DNS rule status. |
| `list_dns_records` | Read | Records of one Optanik DNS zone, filtered by text and type. |
| `change_dns_records` | Full | Add, update or delete A, AAAA, CNAME, TXT, SRV, MX and PTR records (with TTL) in an Optanik DNS zone. |

## Domain users

| Tool | Access | What it does |
|---|---|---|
| `optanik_domain_users` | Read | Endpoints → Optanik Domain → Domain Users: users, groups, password policy and sign-in history. Creating, changing or deleting users and groups, password resets and policy changes require Full access. |
| `get_domain_users` | Read | Domain users with status, admin on all domain PCs, last sign-in, password expiry and groups; groups and sign-in help. |
| `list_domain_sign_ins` | Read | Sign-in history of domain users (time, PC, result and reason), filtered by user, result, text and time. |
| `create_domain_user` | Full | Create a domain user; a generated password is returned once and never stored. |
| `update_domain_user` | Full | Change a domain user's names, email, groups, admin on all domain PCs, enable/disable or unlock. |
| `reset_domain_user_password` | Full | Reset a domain user's password (generated value returned once) and unlock the account. |
| `delete_domain_user` | Full | Delete a domain user (confirm_name must equal the username). |

## Automations

| Tool | Access | What it does |
|---|---|---|
| `optanik_automations` | Read | List IF/THEN automations and recent runs. Creating, editing, enabling, resetting, or running one requires Full access. System automations cannot be deleted. |

## Networking and LAN sharing

| Tool | Access | What it does |
|---|---|---|
| `optanik_networking` | Read | Inspect Optanik Network status, policies, IPs, and LAN shares. Turning Networking on/off or changing LAN shares requires Full access. |
| `get_networking_status` | Read | Read whether Optanik Network is on for this workspace. Same as GET /api/networking/{tenant_id}/enabled. |
| `set_networking_enabled` | Full | Turn Optanik Network on or off. Off isolates endpoints without wiping saved policies or LAN shares. Requires Full access. |
| `list_lan_shares` | Read | List LAN Sharing rules, gateway options, and overlap warnings. Read-only. |
| `get_lan_share` | Read | Read one LAN Sharing rule by share_id. Read-only. |
| `create_lan_share` | Full | Create a LAN share (gateway endpoint + CIDR/hosts + consumers). Requires Full access and Networking on. |
| `update_lan_share` | Full | Update or enable/disable a LAN share. Requires Full access. |
| `delete_lan_share` | Full | Delete a LAN share. Requires Full access. |
| `push_lan_share` | Full | Re-push a LAN share to affected endpoints. Requires Full access. |

## Agent updates

| Tool | Access | What it does |
|---|---|---|
| `optanik_update_status` | Read | Check agent and host update or reboot progress. Starting an update or reboot requires Full access. |

## Files

| Tool | Access | What it does |
|---|---|---|
| `optanik_files` | Read | Browse File Management, upload with multipart POST /upload/, or put/content JSON. Uploading requires Full access. Do not use PowerShell to copy files. |
| `estimate_reclaimable_space` | Read | Start a reclaimable-space estimate (temp, caches, old logs, crash dumps, package caches) for one drive. Returns reclaim_job_id at once. |
| `reestimate_reclaimable_space` | Read | Force a fresh reclaimable-space estimate for a drive, ignoring one from the last 15 minutes. |
| `get_reclaim_job` | Read | Progress %, ETA and bytes of an estimate or purge; freed bytes per category and skipped counts when finished. |
| `get_reclaimable_estimate` | Read | Latest estimate for a drive: totals, per-category bytes and folders, timestamp, agent version. |
| `list_purge_candidates` | Read | Categories with their folders and the largest files (path, size, age), paged with limit and cursor. |
| `plan_reclaim_purge` | Read | Preview categories plus exclusions; returns plan_id and expected bytes. Deletes nothing. Paths can only be excluded, never added. |
| `purge_reclaimable_space` | Full | Delete the planned reclaimable files. Full access only, confirm=true required; refused when the estimate is over 6 hours old or the plan changed. Rescans the drive afterwards. |
| `cancel_reclaim_job` | Full | Cancel a running estimate or purge. Full access only. |

## Ticketing System

| Tool | Access | What it does |
|---|---|---|
| `list_tickets` | Read | List and search Ticketing System tickets for this workspace. |
| `get_ticket` | Read | Read one Ticketing System ticket by id or ticket_number, including messages, requester, assigned technician, and assigned device. |
| `create_ticket` | Full | Create a Ticketing System ticket. Optional priority, category, assignee, team, and device. With requester_email (emails a customer) it previews first; call again with confirm=true. Full access. |
| `reply_ticket` | Full | Public reply emailed to the requester and auto-Cc'd to sticky ticket participants (opening-email Cc + workspace auto-CC) unless cc_emails overrides. Previews recipient and text first; call again with confirm=true. Full access. |
| `add_ticket_note` | Full | Add a technician-only internal note to a Ticketing System ticket (not emailed, runs at once). Optional hours + billable logs time on it. Full access. |
| `post_ticket_message` | Full | Post a ticket message with explicit visibility: internal (runs at once) or public (emailed; previews first). The response echoes the stored visibility. Full access. |
| `update_ticket` | Full | Change status, priority, assignee, team, category, device, subject, company or contract on a Ticketing System ticket. Full access. |
| `delete_ticket` | Full | Soft-delete a Ticketing System ticket. Workspace owners and platform super-admins only. Previews first; call again with confirm=true. Full access. |
| `list_ticket_lookups` | Read | List Ticketing System statuses, priorities, categories, and teams. |
| `list_device_tickets` | Read | List Ticketing System tickets associated with a device_id. |
| `list_ticket_events` | Read | List audit events for a Ticketing System ticket. |
| `watch_ticket` | Full | Watch or unwatch a Ticketing System ticket. Full access. |
| `get_companies_time_settings` | Read | Whether Companies and Time tracking are on for this workspace. |
| `set_companies_time_settings` | Full | Turn Companies and/or Time tracking on or off. Workspace owner. Full access. |
| `list_companies` | Read | List this workspace's client companies; search by name, account #, domain or email. |
| `get_company` | Read | Read a company: profile, domains, specific emails, contacts, routing, contracts with hours used, this month's tickets and time. |
| `create_company` | Full | Create a client company with domains, specific emails, contacts, routing and contracts. Workspace owner. Full access. |
| `update_company` | Full | Change any part of a company (only what you pass); status inactive disables it. Workspace owner. Full access. |
| `delete_company` | Full | Delete a company; its tickets and time stay. Previews first; confirm=true. Workspace owner. Full access. |
| `list_company_people` | Read | Everyone at a company: primary contact, escalation contacts, approvers, addresses that open tickets, and requesters. |
| `add_company_person` | Full | Add a user to a company with roles (primary contact, escalation, approver, opens tickets). Workspace owner. Full access. |
| `update_company_person` | Full | Edit a company user's name, email, title, phone and roles. Workspace owner. Full access. |
| `remove_company_person` | Full | Remove a user from a company (past tickets stay). Previews first; confirm=true. Workspace owner. Full access. |
| `add_company_contract` | Full | Add a contract (type, included hours, approval limit, rate, dates, default). Workspace owner. Full access. |
| `update_company_contract` | Full | Change a company's contract. Workspace owner. Full access. |
| `delete_company_contract` | Full | Delete a contract; its tickets and time move to the standard contract. Previews first; confirm=true. Workspace owner. Full access. |
| `set_ticket_company` | Full | Set or clear a ticket's company and contract; logged time moves with it. Full access. |
| `list_ticket_time` | Read | Time on a ticket: entries, billable / non-billable totals, company, contract, over-approved-time state. |
| `add_ticket_time` | Full | Log time on a ticket (0.25-hour steps, billable or non-billable). Full access. |
| `update_ticket_time` | Full | Change hours, billing, date, note or approver on logged time; hours 0 removes it. Full access. |
| `delete_ticket_time` | Full | Remove a time entry. Previews first; confirm=true. Full access. |
| `time_report` | Read | Agent, company, contract, contract-type and time-entry reports for any period. Workspace owner. |
| `team_time_board` | Read | Every technician's billable and non-billable hours for one day. Workspace owner. |
| `bulk_update_tickets` | Full | Change status, priority, assignee, team, or category on many Ticketing System tickets. Previews the count first; call again with confirm=true and the confirm_token. Full access. |
| `list_ticket_notifications` | Read | List Ticketing System page notifications for this workspace. Same inbox as the Ticketing System Notifications page. |
| `clear_ticket_notifications` | Full | Mark every unread Ticketing System notification as read. Previews the count first; call again with confirm=true and the confirm_token. Full access. |
| `mark_ticket_notification_read` | Full | Mark one Ticketing System notification as read. Full access. |
| `optanik_tickets` | Read | Search Ticketing System workspace APIs, then call a returned operation. |

## Keyring vault

| Tool | Access | What it does |
|---|---|---|
| `list_keyring_vault` | Read | List Keyring folders, entries, and shares for this workspace. |
| `get_keyring_record` | Read | Read one Keyring vault entry by record_id. Passwords, notes and TOTP are masked (present/absent); reveal=true with reveal_fields and a reason needs the key's secrets:read scope and is audit-logged. |
| `match_keyring_logins` | Read | Find Keyring login entries whose website matches a page URL. Returns titles and usernames only. |
| `list_keyring_types` | Read | List Keyring record types (login, bank card, SSH keys, Wi-Fi, and the rest). |
| `create_keyring_record` | Full | Create a Keyring vault entry. Requires Full access and a paid Keymaster seat. |
| `update_keyring_record` | Full | Change title, folder, kind, fields, TOTP, or notes on a Keyring entry (fields merge). Previews first; call again with confirm=true. Requires Full access and a paid Keymaster seat. |
| `delete_keyring_record` | Full | Delete a manual Keyring entry. Previews first; call again with confirm=true and confirm_name equal to the title. Requires Full access and a paid Keymaster seat. |
| `create_keyring_folder` | Full | Create a custom Keyring folder. Requires Full access and a paid Keymaster seat. |
| `share_keyring` | Full | Share a Keyring folder or entry with a workspace user or Optanik email. Previews who gets what; call again with confirm=true. Requires Full access and a paid Keymaster seat. |
| `delete_keyring_share` | Full | Stop sharing a Keyring folder or entry. Previews first; call again with confirm=true. Requires Full access and a paid Keymaster seat. |
| `rename_keyring_folder` | Full | Rename a custom Keyring folder. Requires Full access and a paid Keymaster seat. |
| `delete_keyring_folder` | Full | Delete a custom Keyring folder. Previews its contents first; call again with confirm=true, confirm_name equal to the folder name and the confirm_token. Requires Full access and a paid Keymaster seat. |
| `update_keyring_share` | Full | Change an existing Keyring share between view and edit. Previews first; call again with confirm=true. Requires Full access and a paid Keymaster seat. |
| `generate_keyring_password` | Full | Generate a password using the same rules as the Keyring page. Requires Full access and a paid Keymaster seat. |
| `list_keyring_versions` | Read | List version history for one Keyring entry. |
| `restore_keyring_version` | Full | Restore a previous Keyring entry version. Previews which version replaces the current entry; call again with confirm=true. Requires Full access and a paid Keymaster seat. |
| `list_keyring_audit` | Read | Who viewed or changed Keyring entries, plus secret reveals by API keys (never the value). |
| `optanik_keyring` | Read | Search Keyring vault APIs, then call a returned operation. Writes require Full access and a paid Keymaster seat. |

## Device management

| Tool | Access | What it does |
|---|---|---|
| `optanik_api_catalog` | Read | Search the documented workspace APIs by intent keywords when no convenience tool is a fit. |
| `optanik_api_call` | Full | Call a catalogued operation_id or method/path. Read-only keys can only GET or HEAD (plus read-only actions such as estimate, plan, check and refresh). Gated operations (destructive, credentials, outbound, code-running, bulk) return a preview until repeated with confirm=true and, for multi-object changes, the preview's confirm_token. |
| `whoami` | Read | The key's workspace (tenant_id and name), key label, access type, scopes and the signed-in user. Every tool also accepts an optional tenant_id that must match. |
| `list_secret_reveals` | Read | Audit of secret reveals (key, user, target, fields, reason, time; never the value) for Keyring entries and devices. |
| `optanik_workspaces` | Read | Search workspace, user-workspace membership, apps and tasks APIs, then call a returned operation. |
