---
title: Migrating Wazuh 4.14 to 5.0 in place
description: In-place migration on the same machine (export, reinstall, import) and what 5.0 no longer does
published: true
date: 2026-12-21T07:00:39.071Z
tags: wazuh, siem
editor: markdown
dateCreated: 2026-12-18T15:23:13.712Z
---

# Migrating Wazuh 4.14 to 5.0 in place

The procedure actually followed on 17 December 2026 on an all-in-one Wazuh 4.14.11 (manager, indexer, dashboard, Filebeat) on Ubuntu 24.04, with 9 agents (Debian, Windows Server 2025, FreeBSD 15).

Detailed documentation, a preflight tool and replacements for what 5.0 removes: [Wazuh-4-to-5-Migration](https://github.com/stylersnico/Wazuh-4-to-5-Migration).

> 5.0 is not an upgrade of 4.x: it is a new architecture. There is no package upgrade. "In place" means export, uninstall 4.14, fresh 5.0 install, then import, on the same machine.
{.is-warning}

## Before you start

- **Downtime**: collection stops from the export until the import is done (about 35 minutes here). Events received in the meantime are lost.
- **Rollback**: a VM snapshot. The official method needs the `wazuh-install-files.tar` file from the original install.
- **OS**: 5.0 recommends Ubuntu 24.04 and 26.04, Amazon Linux 2023, RHEL 9 and 10. **22.04 is not supported**: move to 24.04 or 26.04 before migrating.
- **RAM**: 8 GB required for the all-in-one.
- **4.x agents**: accepted on the legacy ports 1514/1515, with their logs and FIM events. A 5.0 manager refuses their inventory, vulnerability and FIM state data, and sends them no active response.

### What 5.0 removes

| 4.x | 5.0 |
|---|---|
| Filebeat | removed |
| `wazuh-alerts-4.x-*` | `wazuh-events-v5-*` and `wazuh-findings-v5-*` |
| `wazuh-maild`, `<reports>` | nothing: mail and daily report must be rebuilt |
| `wazuh-logtest` | an API |
| manager syslog listener | nothing: rsyslog + the server's own agent |
| agent 000 | `/var/ossec` becomes a separate agent; the manager lives in `/var/wazuh-manager` and `/etc/wazuh-manager` |
| level 0 rules | an engine post-filter |
| frequency rules | OpenSearch Alerting monitors |
| XML decoders and rules, levels 0 to 15 | decoders in the engine, Sigma-like rules in the indexer (Security Analytics); alerts become findings, from informational to critical |

### Architecture 4.14 and 5.0

```mermaid
graph TD
  subgraph W4["Wazuh 4.14"]
    A4["4.x agents: ports 1514/1515"] --> M4["Manager analysisd: XML decoders and rules"]
    S4["Syslog"] --> M4
    M4 --> F4["Filebeat"]
    F4 --> I4["Indexer: wazuh-alerts-4.x-*"]
    I4 --> D4["Dashboard"]
    M4 --> ML4["wazuh-maild: mail and report"]
    M4 -.-> AR4["Active response to agents"]
  end
  subgraph W5["Wazuh 5.0"]
    A5["5.0 agents: port 1517, 4.x agents: 1514/1515"] --> E5["Engine: decoders and post-filter"]
    S5["Syslog: rsyslog then the server's agent"] --> E5
    E5 --> I5["Indexer: wazuh-events-v5-*"]
    I5 --> SA5["Security Analytics: Sigma-like rules"]
    SA5 --> FD5["Findings: wazuh-findings-v5-*"]
    FD5 --> D5["Dashboard"]
    FD5 -.-> R5["To rebuild: mail by cron, scan triggering"]
  end
```

## Preparation (no downtime)

1. **VM snapshot**, VM powered off.
2. **Inventory**: `wazuh4-preflight.py` (repository above) reads a 4.x `etc/` and lists what blocks 5.0 from starting, the features to rebuild and the rules to redo by hand.
3. **Secrets the tool asks for**, in root-only files, never on the command line:
   - the indexer `admin` password;
   - the API `wazuh` user password (the name is hard-coded, `wazuh-wui` does not work; if unknown, reset it through the API, authenticated as `wazuh-wui`);
   - a passphrase of at least 12 characters, which encrypts the export (GPG). Store it in a password manager first: without it, the export is unreadable.
4. **Off-server backup**: `/var/ossec/etc`, active response scripts, `/var/ossec/var/db`, the API config, `/etc/wazuh-indexer`, `/etc/wazuh-dashboard`, `/etc/filebeat`, the dashboard saved objects (ndjson export), custom scripts and the crontab.
5. **Clean the 4.14 config**, or the 5.0 manager refuses to start: remove `agents_disconnection_alert_time` and the cis-cat and osquery wodles.
6. **Download and check the migration tool**:

```bash
curl -fO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-migrate-5.0.0.sh
curl -fO https://packages.wazuh.com/production/5.x/checksums/wazuh/5.0.0/wazuh-migrate-5.0.0.sh.sha512
echo "$(cut -d' ' -f1 wazuh-migrate-5.0.0.sh.sha512)  wazuh-migrate-5.0.0.sh" | sha512sum -c -
mv wazuh-migrate-5.0.0.sh wazuh-migrate.sh && chmod +x wazuh-migrate.sh
./wazuh-migrate.sh --self-test
```

Same for `wazuh-install-5.0.0.sh`. The 4.14 assistant, for the uninstall: `https://packages.wazuh.com/4.14/wazuh-install.sh`.

## Switchover (about 35 minutes of downtime)

```mermaid
graph LR
  P["Preparation: snapshot, preflight, secrets, backups"] --> E["1. Export: 4.14 manager stops"]
  E --> U["2. Uninstall 4.14"]
  U --> I["3. Install 5.0 with -as"]
  I --> IM1["4a. Import without rules: collection back"]
  IM1 --> IM2["4b. Import rules"]
  IM2 --> H["5. 4.x history"]
  H --> R["Rebuild"]
  R --> AG["Upgrade agents to 5.0"]
  E -.- C["Collection down: about 35 min"]
  IM1 -.- C
```

### 1. Export

The export stops the 4.14 manager. The 4.x passwords go through `V4_INDEXER_ADMIN_PASSWORD` and `V4_API_PASSWORD`, read from a root-only file.

```bash
./wazuh-migrate.sh export --no-prompt --passphrase-file /root/secrets/passphrase -o /root/wazuh-export.tar.gz.gpg
```

Copy the archive off the server and check its checksum.

### 2. Uninstall 4.14

```bash
bash wazuh-install.sh -u
```

### 3. Install 5.0

```bash
bash wazuh-install-5.0.0.sh -a -as SERVER_IP
```

> `-as` (`--agent-san`) puts the address agents connect to in the agent listener certificate. Without it, the certificate only holds localhost and no 5.0 agent can verify it.
{.is-danger}

- Passwords: `/etc/wazuh-indexer/export/credentials.env` (admin) and `/etc/wazuh-manager/export/credentials.env` (API).
- The install log holds them in clear text: `shred` it once they are stored.
- The API now listens on localhost only (all interfaces in 4.x).

### 4. Two-pass import

The tool asks its questions in `decisions.json` (unknown 4.x options, field mapping). First everything but the rules, to restore collection:

```bash
./wazuh-migrate.sh import /root/wazuh-export.tar.gz.gpg --no-prompt --passphrase-file /root/secrets/passphrase --only agents,users,settings,dashboards,alerts
```

Then the rules, once `decisions.json` is filled in (for example: map the FIM fields `file` and `uname` to `file.path` and `file.owner`, omit the rootcheck settings):

```bash
./wazuh-migrate.sh import /root/wazuh-export.tar.gz.gpg --no-prompt --passphrase-file /root/secrets/passphrase --only ruleset
```

Result here: agents back with the same IDs and keys (still 4.14, port 1514), 45 of 58 dashboards migrated (the others relied on indices that no longer exist).

### 5. 4.x history

Loaded separately by the tool, which pauses when indexer memory goes above 85%. Here: 1,476,229 alerts in 36 minutes, nothing lost, in `wazuh-legacy-4x-alerts-*`, kept 90 days. Then delete the passphrase and the archive.

## After the import: what to rebuild

| Problem | Fix |
|---|---|
| Imported rules trigger nothing | they land in the "test" space: run them through logtest (API), then promote them |
| nginx/Naxsi events not indexed | the stock nginx integration is disabled by default, and an undecoded event is not indexed: enable the integration |
| Decoder extending a stock decoder | the tool cannot recreate it: rewrite it by hand |
| Rules hanging from the `windows_defender` group | the group is gone: redo the rules |
| Level 0 rules | terms of **one single** post-filter (the engine runs one per policy) |
| Frequency rules | OpenSearch Alerting monitors, with a notification channel for mail |
| Mail and daily report | a cron script (a replacement is in the repository) |
| Syslog | rsyslog receives UDP 514 and writes files read by the server's agent |
| Agent 000 | install a 5.0 agent on the server |
| Active response to 4.x agents | nothing is sent: trigger it another way (here, a service that reads findings and runs the scan over SSH) |
| Dashboards | rebuild them on the new indices; the old ones stay as "(4.x history)" |

Pitfalls:

- Rule titles must be unique within a space, otherwise the API answers 409.
- The post-filter drops the whole **event** before indexing, not only the alert.
- The 5.0 pfSense/OPNsense firewall decoder expects **RFC 5424** syslog: write `filterlog` to a separate file in that format.
- Scheduled FIM on 5.0 agents no longer produces findings, only the FIM state. Only realtime directories raise findings.
- OpenSearch allows **10 detectors** by default (14 needed here). The content sync timeout (60 s by default) was too short for over 600 rules: raised to 900 s.
- A newline in an alert title crashed the mail script.

### Noise 4.x never had

After the migration: about 220,000 findings a day, against about 36,000 in 4.x, mostly from 5.0 stock rules that did not exist in 4.x. After cleanup: about 32,000 a day.

| Source | Volume | Handling |
|---|---|---|
| Vulnerabilities (`wazuh-vd`): one finding per CVE and package at every scan | ~50,000/day | detector disabled through the Security Analytics API (the integration is protected). Stored in the content manager "user overrides", survives syncs. Vulnerabilities stay in the state index (dashboard and CVE mail unchanged) |
| Sysmon 13: every registry write (svchost, Veeam, lsass/SAM, W32Time) | | targeted filters |
| journald systemd units (one per CheckMK agent connection), root temp files from mkinitramfs, CheckMK local SSH, AppArmor on `who` | | targeted filters |
| FIM duplicates (stock rule + migrated 4.x rule) | | kept on purpose |
| Naxsi blocks (100201 to 100206) | | lowered to informational; 100208 stays high, monitor 100207 still mails |

> A rule level change only applies to new findings after a `wazuh-indexer` restart (Security Analytics rule cache).
{.is-warning}

## Upgrading agents to 5.0

- `agent_upgrade -a <ID>` (WPK packages). The manager dispatches the tasks every 15 minutes. 5.0 agents connect on port **1517**.
- Start with a test agent to check events and findings.

> Upgrading an agent to 5.x is **irreversible**.
{.is-warning}

- **FreeBSD**: no 5.x agent, it stays on 4.14. Inventory, vulnerability and FIM state data must be replaced by scripts (here: system directory hashes every 6 h, `pkg audit` once a day).
- **Agent config**: the package keeps the old `<client>` block, most of whose options 5.0 ignores. Write an `<agent>` block and check it with `wazuh-agentd -t`.
- **Windows**: `client_buffer` is ignored. The send buffer is 4 times `<agent><batch><size>`, with no events-per-second pacing (set to 4 MB here). Delayed service start and event channels read from a bookmark, otherwise the agent can miss the Defender channel at boot (error 15007, never retried).
- **Rules 202 to 204** (agent flooded, events dropped): gone in 5.0, recreate them.

## Ubuntu upgrade afterwards

24.04 to 26.04.1 the same evening. Wazuh packages are local .deb files with no apt repository: they do not change during `do-release-upgrade`.

- Check the GRUB debconf (disk identifier) before rebooting.
- The upgrade installs kdump-tools, which reserves 512 MB for crashkernel.

> After a reboot, wait for the indexer to be **green** before starting `wazuh-manager`: otherwise events are lost (2,587 here).
{.is-info}

## Time spent

About 35 minutes of downtime for the switchover, and one day to get everything back to the 4.14 level.
