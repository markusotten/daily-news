# Citrix Product Updates
*Last 24 hours — 2026-12-12*

## Citrix

### Citrix Experience Insights 9 (formerly uberAgent) — published Dec 11, 2026
- **uberAgent becomes Citrix Experience Insights:** The product is renamed across the Windows service, Programs and Features, the macOS app and installer, the Linux package, the Splunk apps and the Group Policy template. The UXM capability is now called Digital Experience and ESA is now Security. Registry paths, process names and bundle IDs stay the same, but deployment scripts or MDM policies that use the old .app/.pkg names need updating. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html), [Renaming](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new/renaming-to-citrix-experience-insights.html))
- **YAML configuration format:** YAML replaces the old .conf format for all configuration files, though 9.0 still reads .conf. A new Config & Support Tool edits YAML configurations and converts existing .conf files. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Citrix connection failure monitoring:** Session launches that fail are now collected from the Citrix Monitor Service, the same source Director uses, for both DaaS Local and DaaS Cloud. A new dashboard shows the affected users, machines and delivery groups and why the launches failed. The metric is off by default. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Network latency per hop for Citrix sessions:** For sessions that go through NetScaler Gateway or the Citrix Gateway Service, latency is now measured on each leg (endpoint to gateway, gateway to VDA) and shown in a new Session Performance dashboard. This needs the Citrix "Network telemetry" policy, which is off by default. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Find the cause of a low Experience Score:** The overview dashboard now plots each score component over the last 24 hours in half-hour steps. Clicking a half hour opens the matching scores dashboard, already filtered to that component. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Pinned time range across dashboards:** Users can pin a time range in the Splunk time picker, and every dashboard they open afterwards uses it, including dashboards in the other Experience Insights apps. The pin expires after 12 hours. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Modernized Splunk dashboards:** The dashboards have a new look, with collapsible sections and color ranges. On the performance dashboards, clicking a table row shows that item's history as a chart. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Configuration archives without CCFM:** Archives can now be called `configuration.zip` and applied from the local configuration directory, so Central Config File Management is no longer required. Archives can also carry LAS activation files. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Configuration integrity verification (recommended default):** CCFM on Windows and macOS can now be limited to an allow list of SHA-256 hashes of approved archives, so a changed archive on the file share is not applied. The allow list is set through GPO, Intune, the registry or a macOS MDM profile. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Better-protected activation files:** On Windows the activation file, which holds the deployment's private key, moves to a License subfolder that only SYSTEM and Administrators can read. On macOS and Linux it is restricted to root, and files that others can read are locked down with a warning in the log. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Linux browser metrics and application inventory:** The Linux agent now collects browser metrics from Chrome, Chromium and Firefox and reports installed applications. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Homebrew packages on macOS:** Packages installed with Homebrew are now inventoried with name, version and install date, and apps installed this way are identified automatically. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Azure Monitor backend removed:** Microsoft retired the HTTP Data Collector API on September 14, 2026, so Azure Monitor is no longer a supported backend. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))
- **Changed requirements:** The macOS agent now needs macOS 15.6 or later. On Windows, the agent no longer falls back to NTLM when a proxy offers Negotiate and Kerberos isn't possible, so these connections now fail with HTTP 407. ([What's new](https://docs.citrix.com/us/en/citrix-experience-insights/current-release/whats-new.html))

### Citrix SecurSpaces — 2026.9.12 (Dec 11, 2026)
- **Forward the signed-in user's identity to workspace apps:** With the new "Forward user identity" setting turned on, non-public workspace apps receive the signed-in visitor's email in `X-Forwarded-User`. The setting is off by default and can be set in templates. The platform now always removes identity headers sent by the client, and turning the setting on or off is audited. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html), [Fixed issues](https://docs.citrix.com/us/en/securspaces/release-notes/fixed-issues.html))
- **Warning before a template update overwrites customizations:** Workspace update dialogs now warn when a new template version will replace a workspace's repositories, secrets and mount points. They also say what is kept (name, shared users, /home/developer), and the user can cancel. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **Shared Istio gateway for console and workspace hosts:** When the main and proxy TLS settings use the same Secret, both host types now share one Istio Gateway, which avoids 404s caused by HTTP/2 connection reuse. The upgrade removes `<release>-subdomain-gateway`, so custom VirtualServices or EnvoyFilters that reference it must be changed. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **NetScaler workspace connection tuning:** By default, the Helm chart now turns off backend HTTP/2 for workspace-app routes, while browser-side HTTP/2 and WebSockets keep working. A new setting adjusts the frontend TCP MSS to the pod network's MTU, and the installer keeps both settings across upgrades. ([What's new](https://docs.citrix.com/us/en/securspaces/release-notes/whats-new.html))
- **Fixed issues:** Fixes include:
  - Entra ID SCIM group provisioning that left groups empty
  - Template operations that failed after a repository they referenced was deleted
  - Self-hosted GitLab certificate validation that ignored the trusted custom CA
  - Single-workspace updates that also replaced custom settings
  - Several vulnerability and update dialogs that could not be closed

  ([Fixed issues](https://docs.citrix.com/us/en/securspaces/release-notes/fixed-issues.html))

## NetScaler

### NetScaler 14.1 / 13.1 — security builds (Dec 10, 2026; added to the docs after the last run)
- **NetScaler 14.1-73.66 (standard and FIPS):** Replaces 14.1-73.58 and fixes the vulnerabilities described in security bulletin CTX697390. ([Document history](https://docs.netscaler.com/us/en/citrix-adc/current-release/document-history.html), [Release notes](https://docs.netscaler.com/us/en/citrix-adc/current-release/citrix-adc-release-notes.html), [CTX697390](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697390))
- **NetScaler 13.1-64.43:** Replaces 13.1-64.39 and fixes the CTX697390 vulnerabilities. ([Document history](https://docs.netscaler.com/us/en/citrix-adc/13-1/document-history.html), [CTX697390](https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697390))
- **NetScaler FIPS 13.1-37.296:** Replaces FIPS build 13.1-37.293 and fixes the CTX697390 vulnerabilities. ([Document history](https://docs.netscaler.com/us/en/citrix-adc/13-1/document-history.html))

### NetScaler Web App Firewall — signature updates
- **Signature version 190 (Dec 10, 2026):** Adds rules for N-able N-central authentication bypass (CVE-2026-86206, CVE-2026-86207), a .NET Framework code injection (CVE-2026-142748), a SharePoint code injection (CVE-2026-65660) and several Adobe Magento RCE variants (CVE-2026-75650). The update applies to ADC 12.1, 13.0 and NetScaler 13.1 and 14.1. ([Signature version 190](https://docs.netscaler.com/us/en/citrix-adc/current-release/signature-alerts/signature-update-version-190.html))
- **Signature version 191 (Dec 11, 2026):** Adds a rule for a Microsoft IIS authentication bypass through cookieless-session path traversal (CVE-2026-105519). ([Signature version 191](https://docs.netscaler.com/us/en/citrix-adc/current-release/signature-alerts/signature-update-version-191.html))

---

<sub>
Window: 2026-12-11 ~02:15 UTC → 2026-12-12 ~02:30 UTC · Sources: 87 per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (42,387 pages; 4,633 with lastmod 2026-12-11), plus the What's New, release-note and document-history pages of the products affected<br>
Republished with no new entries: Citrix Licensing (11.17.2 build 57100, reported 2026-12-09), XenServer 8.4 and 9 What's New/Early Access/Normal (newest entry Dec 8, reported 2026-12-09), XenServer SDK 26.22.0, WLB 2026.1.1 and Conversion Manager 2026.2.0 (all from November). The NetScaler 14.1/13.1 builds are dated Dec 10 but were not in the 2026-12-11 report, so they are listed here.
</sub>
