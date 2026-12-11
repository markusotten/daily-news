# Citrix Product Updates
*Last 24 hours — 2026-12-11*

## Citrix

### Device Posture — EPA client for Linux 26.12.2 (Dec 10, 2026)
- **Security fixes:** EPA for Linux 26.12.2 and later fixes the vulnerabilities described in security bulletin CTX697419. Upgrade Linux endpoints that run the EPA client. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html), [CTX697419](https://support.citrix.com/article/CTX697419))
- **Google Chrome Device Trust connector on Linux:** The Citrix CEP browser extension and the Google Device Trust Connector can now read device posture context from Chrome and Chromium on Linux, through a native messaging host that the EPA client installs. The browser makes the access decision directly, so no separate scan is needed. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **RHEL 8.10 and RHEL 9.7 support, including CEP:** Both versions use the same nsepa RPM, which pulls in gtk3, libnotify and OpenSSL 1.1 (compat-openssl11 on RHEL 9.7) automatically. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **CEP on eLux 7:** Chrome Enterprise Premium posture checks now work on eLux 7 thin clients. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **Gateway certificates are always checked:** The client now checks the gateway's TLS certificate and host name on every channel and blocks the connection if the check fails. The `ignoreCertErrors` setting is gone, so gateways with self-signed or private-CA certificates need their CA in the system trust store, or scans fail. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **Prompt before scanning for unknown gateways (browser EPA):** Before it scans for a gateway it has not seen before, the client now asks the user to confirm. "Always" saves the gateway to `~/.citrix/trustedGateways.conf`. Devices without a display cannot show the prompt and reject new gateways, so preconfigure that file on them. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **Locked-down user configuration file:** `~/.citrix/userConfiguration.conf` can hold a client-certificate password, so it is now created readable only by its owner. If an older version left it readable by others, the client logs a warning (fix it with `chmod 600`). ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **Install and startup logs moved to /var/log/citrix:** These logs no longer go to fixed paths under `/tmp`. They now go to a directory that only root can read, and the startup log rotates at about 1 MB. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))
- **Fixed issues:** A passing classic post-logon scan no longer shows "Access Denied". Process scans now work with BusyBox `pidof` (for example on eLux 7), and a failed process scan is no longer treated as a pass. Mount-point scans now match paths that contain spaces. ([EPA release notes](https://docs.citrix.com/us/en/device-posture/device-posture-whats-new/epa-release-notes.html))

### Citrix SecurAccess (formerly Citrix Secure Access) — Windows 26.12.1.5 (Dec 10, 2026)
- **AD domain added to the DNS suffix search list:** On domain-joined Windows devices, the client can add the machine's Active Directory domain to the DNS suffix search list when it connects, and put the original list back at logoff. Users can then reach internal servers by short host name over the VPN. Admins turn this on with the `EnableAdDomainInDnsSearchList` registry value. ([Windows release notes](https://docs.citrix.com/us/en/citrix-secure-access/citrix-secure-access-for-windows/windows-plug-in-release-notes.html))
- **Allow list for connection URLs:** Admins can limit the client to approved Workspace or Gateway URLs with the `ConnectionUrlAllowList` registry value. Users then cannot add, edit or delete connections, approved gateways appear automatically, and other existing connections are grayed out. ([Windows release notes](https://docs.citrix.com/us/en/citrix-secure-access/citrix-secure-access-for-windows/windows-plug-in-release-notes.html))
- **Fixed issues:** Fixes include:
  - Failures with DNS CNAME aliases that have short TTLs
  - Connection failure when more than 1,024 tunnel destinations are published
  - DNS timeouts when another application uses the same ports
  - A `cag.sys` blue screen in DNE mode
  - The client getting stuck in "Starting" behind a proxy on Windows 11

  ([Windows release notes](https://docs.citrix.com/us/en/citrix-secure-access/citrix-secure-access-for-windows/windows-plug-in-release-notes.html), [Document history](https://docs.citrix.com/us/en/citrix-secure-access/document-history.html))

### Citrix SecurAccess — Linux 26.12.1 (Dec 10, 2026)
- **Ubuntu 26.04 LTS support:** The Linux client now supports Ubuntu 26.04 LTS. One installation package covers Ubuntu 22.04, 24.04 and 26.04. ([Linux release notes](https://docs.citrix.com/us/en/citrix-secure-access/secure-access-client-linux/linux-plug-in-release-notes.html))

## NetScaler

### NetScaler Console service (Dec 10, 2026)
- **Security Advisory covers 11 new CVEs:** Security Advisory can now find and fix CVE-2026-141111 through CVE-2026-141121 on managed NetScaler instances. Finding them requires a version scan. Fixing them means upgrading the affected instances to a recommended fixed build, which Console upgrade jobs can do. Builds that have reached End of Life are not covered. ([What's new](https://docs.netscaler.com/us/en/netscaler-console-service/release-notes/whats-new.html), [Document history](https://docs.netscaler.com/us/en/netscaler-console-service/document-history.html))

### NetScaler Console (on-prem) 14.1 (Dec 10, 2026)
- **Build 14.1-74.36 replaces 14.1-74.34:** The refreshed build includes all of 74.34's enhancements and adds fixes NSHELP-45531, NSHELP-45936, NSHELP-46034, NSHELP-46312 and NSHELP-46461. ([Release notes](https://docs.netscaler.com/us/en/netscaler-application-delivery-management-software/current-release/release-notes.html), [Document history](https://docs.netscaler.com/us/en/netscaler-application-delivery-management-software/current-release/document-history.html))
- **New CVEs in Security Advisory:** The on-prem Security Advisory now has details for more CVEs, so the newly disclosed NetScaler vulnerabilities can be found and fixed from on-prem Console as well. ([Supported CVEs](https://docs.netscaler.com/us/en/netscaler-application-delivery-management-software/current-release/infrastructure/security-advisory-dashboard/supported-cve.html))

---

<sub>
Window: 2026-12-10 ~02:15 UTC → 2026-12-11 ~02:15 UTC · Sources: 87 per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (39,181 pages; 2,440 with lastmod 2026-12-10), plus the What's New, release-note and document-history pages of the products affected<br>
Republished with no new entries: Citrix Licensing (11.17.2 build 57100, reported 2026-12-09), Citrix Workspace, Workspace web extensions, Citrix Integration for Windows 365, Device Posture service page, SecurAccess for iOS/macOS/Android, and the unicon eLux Scout 2611 doc set (reported 2026-11-23). No XenServer page changed in the window.
</sub>
