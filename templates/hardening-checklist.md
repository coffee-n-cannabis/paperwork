# Hardening checklist

Filled in for each system in a [hardening review](../jobs/blue-team/hardening-review.md). Each line says how to see the answer for yourself. The commands are for a Linux server; other systems get their own way of checking, written in the Notes column.

| Field | Entry |
|---|---|
| System | ____ |
| What it does | ____ |
| Checked by, and when (UTC) | ____ |

Result is one of: **ok**, **fix** (a finding in the report), **n/a** (with the reason).

## Accounts and sign-in

| Check | How to see it | Result | Notes |
|---|---|---|---|
| SSH takes keys only, no passwords | `sshd -T \| grep -iE '^(passwordauthentication\|kbdinteractiveauthentication)'` says `no` for both (older versions: `challengeresponseauthentication`). `sshd -T` ignores `Match` blocks, so if the config has any, check each with `sshd -T -C user=<name>,host=<host>,addr=<address>` | ____ | ____ |
| Root cannot log in over SSH | `sshd -T \| grep -i '^permitrootlogin'` says `no` | ____ | ____ |
| Every account belongs to a person or a service that still needs it | `getent passwd` against your staff list | ____ | ____ |
| Every SSH key belongs to a person or a service that still needs it | Each account's `~/.ssh/authorized_keys`, and any other file `sshd -T` names as `authorizedkeysfile` | ____ | ____ |
| Admin rights only for those who need them | `getent group sudo wheel`, and the files `/etc/sudoers` and `/etc/sudoers.d/*` | ____ | ____ |
| Two-factor sign-in on admin panels, the host, the registrar and the DNS provider | Each account's security settings | ____ | ____ |

## Network

| Check | How to see it | Result | Notes |
|---|---|---|---|
| Only the services that should listen are listening | `ss -tlnp` and `ss -ulnp` | ____ | ____ |
| The firewall drops what is not allowed | `nft list ruleset`, or `ufw status verbose`. Ports that Docker publishes get past ufw, so the outside scan below settles it | ____ | ____ |
| Admin pages and databases are not reachable from the internet | A scan from outside, within scope | ____ | ____ |

## Updates

| Check | How to see it | Result | Notes |
|---|---|---|---|
| Security updates are applied on a schedule, or automatically | Debian and Ubuntu: `apt list --upgradable`, and whether unattended upgrades are on | ____ | ____ |
| No reboot left pending after an update | Ubuntu: does `/var/run/reboot-required` exist? Debian may not create that file at all, so also compare `uname -r` with the newest kernel installed in `/boot` | ____ | ____ |
| Container images are rebuilt or pulled when their base gets a fix | The image dates in `docker images` | ____ | ____ |

## Services and containers

| Check | How to see it | Result | Notes |
|---|---|---|---|
| Services don't run as root unless they must | `ps -eo user,comm` | ____ | ____ |
| No container runs privileged | `docker inspect --format '{{.Name}} {{.HostConfig.Privileged}}' $(docker ps -q)` | ____ | ____ |
| No container has the Docker socket unless it must | `docker inspect --format '{{.Name}} {{range .Mounts}}{{.Source}} {{end}}' $(docker ps -q)`, looking for `docker.sock` | ____ | ____ |
| No passwords or keys in images, compose files or repos | A secret scan of each repo and compose folder | ____ | ____ |

## Data and backups

| Check | How to see it | Result | Notes |
|---|---|---|---|
| Backups run, are encrypted, and a copy is kept somewhere else | The backup tool's own log, and where the copies go | ____ | ____ |
| A backup has been restored at least once | A [restore drill record](restore-drill-record.md) | ____ | ____ |

## Logging and time

| Check | How to see it | Result | Notes |
|---|---|---|---|
| Sign-ins and admin actions are logged, and a copy leaves the machine | Where the logs go, per the [detection plan](detection-plan.md) | ____ | ____ |
| The clock is synchronised | `timedatectl` says `System clock synchronized: yes` | ____ | ____ |

## Web

| Check | How to see it | Result | Notes |
|---|---|---|---|
| HTTPS everywhere, with HSTS | `curl -sI https://<site>` shows `strict-transport-security` | ____ | ____ |
| Admin areas need a login, and are not linked from public pages | Browse it signed out | ____ | ____ |

## DNS and mail

| Check | How to see it | Result | Notes |
|---|---|---|---|
| SPF lists every service that sends your mail, and ends in `-all` or `~all` | `dig +short TXT <domain>` | ____ | ____ |
| DKIM signs your outgoing mail | The headers of a mail you sent; `dig +short TXT <selector>._domainkey.<domain>` | ____ | ____ |
| DMARC is set to `quarantine` or `reject`, with reports going somewhere read | `dig +short TXT _dmarc.<domain>` | ____ | ____ |
| A domain that sends no mail says so (SPF `v=spf1 -all`, DMARC `p=reject`) | The same two lookups | ____ | ____ |
| Exactly one SPF record and one DMARC record | The same lookups. Two SPF records are a permanent error, and with two DMARC records receivers act as if there were none | ____ | ____ |
| No DNS record points at something you no longer own (a takeover risk) | Every CNAME and alias, checked by hand | ____ | ____ |
| The domain is locked at the registrar | The registrar's settings | ____ | ____ |

## Provider accounts and tokens

| Check | How to see it | Result | Notes |
|---|---|---|---|
| API tokens have only the rights they need, and an end date | Each provider's token list | ____ | ____ |
| Tokens nobody uses are revoked | The same list, against what still runs | ____ | ____ |
