# Changelog

All notable changes to Agent Monitor for BES Clients are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/).

For full release notes (upgrade instructions, assets, checksums) see the
[Releases page](https://github.com/mxc0bbn/agent-monitor-besclients/releases).

## [v2.9.5] - 2026-12-22

Dashboard 2.9.5. The Health Agent stays at 2.9.0.3 and the DMZ Forwarder at
2.8.0.

### Added
- **Troubleshooting page.** Administration > Logs > Troubleshooting shows the
  Server Status checks, why each service last stopped, and shortcuts to the
  pages that explain a problem.
- **Support bundle.** One zip file with recent logs, service starts and stops,
  operating settings and system details. Passwords, tokens, keys and BigFix
  server addresses are removed.
- **Automatic backups.** Every day, every week or every month, with a number
  of automatic backups to keep.
- **Summary email.** A daily, weekly or monthly summary of endpoint health,
  alerts and server health, and a Send Now button.
- **Check for Update.** The About page asks GitHub for the newest public
  release when you click Check Now, or every 30 days if you turn that on.
  Nothing about your installation is sent.
- **Application Log shows both services, with a date range** and an option to
  hide routine web requests.
- **Memory and Report storage lines in Server Status.**

### Changed
- **A restore builds a new database, checks it, and only then puts it in
  place.** A file that cannot be restored leaves the current database as it
  was.
- **A backup file is read as data.** Only table rows and sequence values are
  taken from it.
- **Backups and migration files from earlier versions restore into the
  current schema.**
- **One backup or restore at a time.**

### Fixed
- **Storage for heartbeats and diagnostic reports is prepared automatically.**
  Earlier versions prepared 12 months at install or upgrade and nothing
  afterwards.
- **The Audit Log PDF export works with any text in the log.**
- **Replace Certificate accepts EC certificates,** and gives clear messages for
  a key with a password and for an expired certificate.
- **A date filter that is not a date gets a clear message.**
- **Tenant names in the OS Distribution pop-up wrap between words.**
- **Interface hints name the pages and actions that exist.**
- **More Audit Log filter entries** for tenant moves, tenant removals and
  failed password confirmations.

### Security
- **Backups, restores and migration imports run with the dashboard's own
  database account.** The sudo rule for database tools is removed.
- **The dashboard and scheduler services run with operating system limits.**
- **The schema file is part of the integrity check.**
- **Content Security Policy** on the web interface.
- **Migration export asks for your account password.**
- **Changing the mail server or the database server needs its password typed
  again.**
- **Settings refuse line breaks and control characters.**
- **Certificate replacement checks the pair first** and keeps copies of
  replaced certificates in a folder that only root can read.
- **Notification emails and CSV exports treat all text as text.**

## [v2.9.2] - 2026-12-15

Dashboard 2.9.2 and Health Agent 2.9.0.3. The DMZ Forwarder stays at 2.8.0.

### Added
- **Choose the dashboard's web port.** The installer asks for the port and
  suggests a free one when 443 is taken. Administration > System Settings >
  Dashboard Port changes it later. The dashboard answers on both ports until
  you confirm from the new one. Agents and forwarders still report on
  TCP/31313.
- **Move endpoints to another tenant.** Administrators can move one endpoint
  or many at once. With Health Agent 2.9.0.3, nothing has to be done on the
  endpoint.
- **Endpoints follow their BES Client to a new BigFix environment.** The agent
  asks for the move with a signed request. Previously the endpoint stopped
  reporting.
- **Remove empty tenants.** Administrators can remove a tenant that has no
  endpoints and no forwarders. The dashboard also removes tenants that stay
  empty for 30 days. Set Remove Empty Tenants After to 0 to turn this off.

### Fixed
- **BES Client version is correct right after an upgrade (Windows).** The
  dashboard showed the old version until the next day.
- **Endpoints without a masthead keep reporting.** They went silent before and
  now report as unhealthy.
- **A refused enrollment no longer creates an empty tenant.**
- **Endpoints moved between tenants earlier are in the right groups.** The
  upgrade corrects their group memberships.
- **The agent package import window shows the release packages** (`.zip` and
  `.tar.gz`).

## [v2.9.1] - 2026-11-19

Dashboard 2.9.1 and Health Agent 2.9.0.1. The DMZ Forwarder stays at 2.8.0.

### Added
- **Forwarder deploy Fixlet template.**
  `fixlet/AgentMonitor-Deploy-Forwarder-TEMPLATE.bes` installs or upgrades the
  DMZ Forwarder from the BigFix Console. It asks for the dashboard URL,
  forwarder key, and forwarder name when you take the action.

### Changed
- **Server Status light shows overall health.** The header light now reflects
  the database, every configured BigFix server, disk space, and database load,
  with one plain line for each in its popover. Any signed-in user can see it.
- **Email subjects use the product name.** Alert and notification subjects now
  start with `[Agent Monitor]` (previously `[BFH]` and
  `[BigFix Health Dashboard]`), and the default sender name is "Agent Monitor".
  Update any mail rule that matches the old prefix.
- **Back button moves between views.** Changing tab, Endpoints subtab, or
  administration page adds a browser history entry.
- **Columns menus have up and down buttons** as an alternative to dragging.
- **The filter panel shows how many filters are active**, including while it
  is collapsed.
- **Esc closes the open dialog.** The idle-timeout warning is the exception.

### Fixed
- **New and reset users can change their password.** A user created by an
  administrator, or one whose password an administrator reset, was refused
  when submitting the required new password and could never reach the
  dashboard.
- **Dashboard starts on SQLAlchemy 2.1.** A fresh install that took the newest
  library versions failed at startup with `No module named 'psycopg'`.
- **Exporting a large audit log as PDF no longer stalls the dashboard.** The
  PDF now holds the most recent 5,000 matching entries and says how many there
  are in total. The CSV export still returns everything.
- **Importing an agent package no longer fails after endpoints have
  reported** that version.
- **Linux Health Agent package installs when extracted by root.** The 2.9.0.0
  Linux package recorded a group-writable top folder, so an install run by a
  Fixlet stopped with "Refusing to install from an insecure staging location".
- **Linux Health Agent keeps reporting on slow-booting hosts.** On a host that
  took more than two minutes to start its timers, the agent's self-check timer
  never fired again until the next reboot and the endpoint showed Silent.

## [v2.9.0] - 2026-09-10

### Added
- **Multi-factor authentication.** Authenticator-app (TOTP) sign-in for the
  dashboard, working with any standard authenticator app and needing no
  third-party service. Users enroll under My Account; an administrator can
  require it for everyone under Administration > System Settings > Security.
  Includes recovery codes, trusted browsers for a set number of days, and
  administrator reset of a user's MFA.
- **Signed Windows downloads are self-contained.** A signed agent package
  downloaded from the dashboard carries your signing certificate and the
  dashboard's Root CA beside the installer, so a manual install needs only the
  package and the charter.
- **Dashboard Root CA download.** Administration > System Settings > Agent
  Builds now offers the dashboard's own Root CA beside the Agent Trust Cert, so
  all the files a Fixlet deployment needs come from one place.

### Fixed
- **Upgrades no longer fail on files left by a previous install.** The
  installer's upgrade mode now moves any file the new release no longer ships
  out of the protected tree (into a backup folder, nothing is deleted) before
  the integrity check runs, instead of refusing to start.
- **Agent trust recovery after an upgrade.** An endpoint whose stored trust
  anchor no longer matched the dashboard could stop reporting once strict
  verification was turned on. The installer and the agent's runtime self-repair
  now fall back to the dashboard's own Root CA carried in the package, or
  delivered beside the installer, validating it against the live dashboard
  before use.
- **Ubuntu 24.04 support restored.** The dashboard again ships compiled
  modules for both Python 3.12 (Ubuntu 24.04) and 3.14 (Ubuntu 26.04).
- **Windows scheduled-task cadence.** Applying the dashboard-pushed check-in
  interval to the Windows task failed silently; it now takes effect.

### Changed
- **Alert emails list endpoints in a table.** A bundled alert email now shows
  one row per alert (alert id, hostname, tenant, severity, status, time
  raised, and the verdict reason such as "BESClient service not running"),
  grouped by tenant when a bundle spans more than one, and capped at 100 rows
  with a pointer to the Alerts page. Times are shown in the dashboard's
  display timezone.
- **Health Agent 2.9.0.0**, version-aligned with the dashboard. The resident
  watchdog now polices its own memory and restarts itself if it ever exceeds a
  fixed ceiling; on Linux the service limits were tuned to stop needless
  reclaim throttling.

## [v2.8.1] - 2026-09-01

### Security
- **Dashboard TLS verification on by default.** Agents verify the dashboard's TLS
  certificate out of the box. The dashboard's certificate authority travels
  inside the agent package, so a manual install authenticates the dashboard with
  no extra steps and fails closed if it cannot. The installer also accepts a
  `--ca-cert-path` option to provide the certificate explicitly.
- **Dashboard self-integrity check.** The dashboard verifies the integrity of its
  own code before it starts and refuses to start if anything was altered.
- **Full certificate chain in the Windows agent signature,** so endpoints can
  build the trust path to the signing certificate you own.
- **Additional hardening** across the platform following an independent assessment
  of the source code.

### Added
- **Visibility filter on the Recent Activity view** (Visible, Hidden, or All),
  matching the Registered Endpoints tab, to surface events from endpoints that
  are hidden or were uninstalled.

### Fixed
- Installation reliability improvements for manual installs on Linux and Windows.

## [v2.8.0] - 2026-08-24

### Added
- **Sign the Windows Health Agent with a code-signing certificate your
  organization owns.** The dashboard can generate a signing certificate for you,
  or use one from your existing PKI, and sign the Windows agent so your endpoints
  verify it against a certificate you control. Nothing outside your organization
  holds a key your endpoints trust, and you can replace the certificate at any
  time. The Linux agent is verified through build attestation and needs no
  signing.
- **Forwarder placement and off-network routing.** Each forwarder can be marked
  Internal or DMZ. Agents prefer internal forwarders while on the corporate
  network and DMZ forwarders when off it, and a per-group policy can prevent an
  endpoint group from ever using an external forwarder.
- **Maintenance windows.** Schedule planned work so expected reboots and outages
  do not raise alerts, then resume normal alerting automatically when the window
  ends.
- **On-demand check-in.** Run the agent with the check-in command to make an
  endpoint report to the dashboard right away instead of waiting for its next
  scheduled run.

### Changed
- **Clearer, more consistent agent logs.** The Health Agent log format was
  reworked for easier reading and troubleshooting.
- **Housekeeping now covers more history.** Retention settings prune old ingest
  failure records and audit log entries alongside the existing data.
- **Dashboard refinements.** Attestation history is paged with click-to-copy and
  multi-select delete, the IP rate-limit whitelist accepts network ranges, and
  several labels and tooltips were clarified.

## [v2.7.2.2] - 2026-08-12

### Fixed
- **Windows agents now trust a private-certificate dashboard or forwarder on
  their own, with no manual certificate step.** When a Windows endpoint installs
  against a dashboard or forwarder that uses its own certificate authority, the
  installer captures the complete certificate chain during setup, so certificate
  verification turns on by itself and the agent reports over a verified
  connection. Previously only part of the certificate was captured on Windows,
  so verification could not be enabled without delivering a certificate by hand.
  Windows only; the Linux agent, dashboard, and forwarder are unchanged from the
  previous release.

## [v2.7.2.1] - 2026-08-10

### Fixed
- **Health Agent upgrades no longer risk losing the dashboard trust settings.**
  On dashboards that use a private certificate authority, an earlier build could
  stop reporting (show as Silent) after an upgrade. The agent now preserves its
  established trust across upgrades and never writes an unusable trust setting.

## [v2.7.2] - 2026-08-05

### Changed
- **The agent finds BigFix wherever it is installed.** If the BES Client, Root
  Server, or Relay is on a non-default drive or folder, the agent still locates
  it, so enrollment and Root Server / Relay detection work on any install layout.
  Previously it looked only in the default locations.
- **Connect by name or IP, with full certificate verification and no manual
  certificate steps.** The dashboard's certificate now covers every way an agent
  might address it (the reporting name you choose, the host name, localhost, and
  the IP), so verification passes whether an agent points at a name or an IP.
  Because the certificate is issued by the dashboard's own certificate authority,
  changing or adding a reporting name can be reissued without touching every agent.
- **Path settings accept quotes.** A folder path in the configuration works with
  or without surrounding quotation marks.

### Security
- The dashboard's certificate authority key is stored so only the administrator
  account can read it, and it is constrained to vouch only for that one dashboard.

## [v2.7.1] - 2026-07-30

### Changed
- Maintenance and environment-wide rollout release. No functional changes to the
  Health Agent.

## [v2.7.0] - 2026-07-27

### Changed
- **TLS verification is now on by default.** The Health Agent authenticates the
  dashboard's certificate before sending anything, and holds its reports rather
  than send to an unverified peer.

### Security
- Additional hardening: credentials are never sent across a redirect to another
  host; trust and routing changes are accepted only directly from the dashboard,
  never through a relay; server-pushed timing is capped so the agent cannot be
  told to effectively stop reporting; and key rotations require a signed
  confirmation before taking effect.

## [v2.6.7] - 2026-07-21

Initial public release.

### Added
- **Out-of-band health monitoring** for BigFix (BES) client endpoints. A
  lightweight agent on each endpoint reports independently of the BES client,
  so an unhealthy client is distinguished from one that is merely powered off,
  isolated, or slow to check in.
- **Heartbeat and diagnostic reporting.** Every agent run sends a small
  heartbeat; a richer diagnostic bundle is sent only when the agent's local
  verdict is unhealthy. A missing heartbeat is itself a signal, surfaced as a
  Silent endpoint.
- **Dashboard** with Unhealthy, Silent, and Disagreement views, endpoint
  browsing, and per-endpoint detail with trend history.
- **Alerting** for critical endpoints that turn unhealthy, with per-group
  recipients and per-recipient email bundling.
- **Endpoint groups** with criticality, per-criticality self-check intervals,
  and group-scoped alert routing.
- **Cross-platform Health Agent** for Windows and Linux, deployable through the
  BigFix Console.
- **DMZ forwarder** for relaying agent traffic from isolated network segments to
  the dashboard over a dedicated machine-plane port.
- **Charter-based enrollment.** Endpoints enroll against a signed charter with
  per-endpoint keys; enrollment fails closed if the charter cannot be verified.
- **Post-quantum signing** (FIPS 204 ML-DSA) for build attestation and agent
  report signatures.
- **Role-based access with tenant scoping.** Non-administrative users are scoped
  to their tenant with deny-by-default access.
- **Security hardening.** Password policies, account lockout, encrypted
  credential storage, TLS by default, and a startup integrity manifest over the
  distributed application files.
- **Administration.** Audit log with CSV and PDF export, backup and restore,
  email/SMTP configuration, API key management, and per-page PDF and CSV export.
- **Dark and light themes.**
- **Guided installer** with live validation of the dashboard URL and enrollment
  key.
