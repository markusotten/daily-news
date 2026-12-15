# Citrix Product Updates
*Last 24 hours — 2026-12-15*

## Citrix

### Citrix DaaS
- **Update Nutanix AHV Prism Central VM hardware from Studio (Dec 14, 2026):** With a Service Window in Studio, admins can now change and schedule hardware settings (memory, CPU count, cores per vCPU, network mapping and machine profile) for MCS-provisioned VMs on a Nutanix AHV Prism Central host connection. For persistent VMs this works for the whole catalog or for single VMs. For non-persistent VMs it works only for the whole catalog. Updated VMs restart when the change is applied. ([What's new](https://docs.citrix.com/us/en/citrix-daas/whats-new-node/whats-new.html), [Update hardware settings using Studio](https://docs.citrix.com/us/en/citrix-daas/install-configure/service-window.html#update-hardware-settings-using-studio), [Document history](https://docs.citrix.com/us/en/citrix-daas/document-history.html))

### Citrix DaaS Flex for Azure
- **Scope-based delegated administration for Quick Deploy (December 2026 entry, first seen Dec 14, 2026):** Administrators can now be limited to resources in specific scopes, such as a region, department or business unit. Together with the granular roles added in October, admins only see and manage the resources and actions they are allowed to. ([What's new](https://docs.citrix.com/us/en/citrix-daas-flex/citrix-daas-flex-overview/azure/whats-new.html), [Scope support for delegated administration](https://docs.citrix.com/us/en/citrix-daas-flex/citrix-daas-flex-overview/azure/delegated-admin.html#scope-support-for-delegated-administration-in-quick-deploy))

### Citrix Workspace app for iOS — 26.11.0 Early Adopter Release (Dec 14, 2026)
- **In-app diagnostic log viewer:** Users can browse, open and search diagnostic logs inside the app without exporting them first. This helps with troubleshooting on MDM-managed devices that block file sharing. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html))
- **iPhone or iPad as a FIDO2 passkey in HDX sessions:** The device itself can be used for passwordless FIDO2 sign-in inside Citrix Virtual Apps and Desktops sessions. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html))
- **Better audio quality and reliability:** Session audio has fewer dropouts and less stuttering on networks with packet loss, latency or jitter, and microphone audio adjusts as network conditions change. This applies automatically on iOS 26 or later. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html))
- **External keyboard settings through UEM:** Admins can use AppConfig key-value pairs to push the keyboard input mode (Scancode or Unicode) and which physical key acts as Alt (Option or Command). These settings override the user's own settings on the device. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html))
- **Key repeat for external keyboards:** In Scancode mode, holding down Backspace, Delete, Enter, Space, the arrow keys, Home/End or Page Up/Down now repeats the key, which makes text editing and navigation in sessions smoother. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html))
- **Fixed issues:** Includes fixes for intermittent HTTP 500 errors after MFA through Citrix Gateway, SAML sign-in on iPad working only once, session audio lost after switching apps during a call or when a notification arrives with AirPods connected, launches stuck at "Negotiating capabilities", Bluetooth barcode scanner lag, and a misaligned pointer after pinch-zoom with a custom resolution. ([EAR](https://docs.citrix.com/us/en/citrix-workspace-app-for-ios/ear.html), [Document history](https://docs.citrix.com/us/en/citrix-workspace-app/document-history.html))

---

<sub>
Window: 2026-12-14 ~02:15 UTC → 2026-12-15 ~02:15 UTC · Sources: per-product sitemaps of <a href="https://docs.citrix.com/sitemap.xml">docs.citrix.com</a>, <a href="https://docs.netscaler.com/sitemap.xml">docs.netscaler.com</a> and <a href="https://docs.xenserver.com/sitemap.xml">docs.xenserver.com</a> (42,337 pages; 1,021 with lastmod 2026-12-14, none later), plus the What's New, EAR and document-history pages of the changed products<br>
Republished without new entries: Workspace Environment Management service (Dec 14 items reported 2026-12-14), Citrix Secure Private Access (service and hybrid), SecurSpaces, DaaS Profiles Flex, Workspace app for IWA. No page on docs.netscaler.com or docs.xenserver.com changed in the window.
</sub>
