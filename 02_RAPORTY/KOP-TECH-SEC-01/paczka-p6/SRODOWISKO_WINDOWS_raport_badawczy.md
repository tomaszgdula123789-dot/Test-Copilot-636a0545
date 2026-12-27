# Isolated Windows test environment — options report (research only)

Nothing was created, installed, purchased or modified. Read-only inspection and web lookups only.

## 1. Local resources of this container (read via /proc, df)
- OS: Ubuntu 24.04.5 LTS, kernel 6.18.44-fc-v5705
- CPU: 4 vCPU (Intel Xeon @ 2.30 GHz)
- RAM: 16.47 GB total, ~14.5 GB available
- Disk: 252 GB volume, 57 GB free
- Nested virtualisation: NOT available. `/dev/kvm` absent; 0 vmx/svm CPU flags.
- Conclusion: this container cannot host a Windows VM or run Windows at all.

## 2. Options
Prices: only those marked with a source were read; others are UNVERIFIED.

**a. Local VM on a separate personal PC (Hyper-V / VirtualBox / VMware)**
- Needs: a PC with VT-x/AMD-V enabled, 64 GB+ free disk, 4 GB+ RAM for the guest; Hyper-V needs Windows Pro/Enterprise/Education.
- Isolation: good (separate machine). Faithful ACL/NTFS/Job Object tests: yes, real Windows kernel.
- Cost: hardware and licence prices NOT researched — UNVERIFIED. Owner's own hardware.

**b. Azure Windows VM (small size)**
- Needs: Azure subscription; Azure-side account (owner approval).
- Isolation: VM-level, separate from ASUS. Real Windows ACL/Job Object behaviour: yes.
- Cost: source https://prices.azure.com/api/retail/prices (Azure retail API, read 2026-12-27 UTC): Standard_B2s East US pay-as-you-go, Windows meter 0.0496 USD/hour (Linux 0.0416). Source page https://azure.microsoft.com/pricing/details/virtual-machines/windows/ gave no numeric price. Windows Server licence is included in the Windows meter; the Windows 10/11 client case is UNVERIFIED (the AVD multi-session FAQ prohibits production use outside AVD; single-session client licensing not confirmed). B2s has 2 vCPU/4 GB — at the Windows 11 minimum; B2ms or larger is safer (price UNVERIFIED).

**c. Windows evaluation ISO (Microsoft Evaluation Center)**
- Source https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise (read 2026-12-27): 90-day evaluation, free, requires a Microsoft account, no product key. Stated audience: "IT professionals … on behalf of their organization". Terms for personal test use NOT confirmed — requires owner/legal check.
- Downside: expires; the desktop turns black and the PC shuts down hourly after expiry.
- Isolation depends on which hypervisor runs it (see a/b).

**d. Windows Sandbox**
- Source https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview (read 2026-12-27): available on Pro, Enterprise, Education; NOT on Windows Home. Needs hardware virtualisation and Hyper-V-based virtualisation.
- Isolation: strong, disposable, but single instance only and network enabled by default (can be disabled in .wsb). Not suited to repeatable test runs requiring persistent ACL state; ACL fidelity to the host is limited — treat as UNVERIFIED for the required tests.
- Cost: included in Windows Pro/Enterprise/Education licence.

**e. GitHub-hosted Windows runner — EXCLUDED** by the owner (no paid add-ons). Not evaluated further.

## 3. Minimum hardware, Windows 11
Source https://learn.microsoft.com/en-us/windows/whats-new/windows-11-requirements (updated 2026-07-21; the URL in the task returned 404):
- CPU: 1 GHz+, 2+ cores, 64-bit; RAM 4 GB; storage 64 GB+; TPM 2.0; UEFI + Secure Boot; DirectX 12 / WDDM 2.0.
- VM: Generation 2, Secure Boot + vTPM, 2+ virtual processors, 4 GB+ memory, 64 GB+ disk.

## 4. Recommendation
**Option a (separate personal PC, local Hyper-V VM)** is preferred: no cloud account, no recurring cost, real Windows kernel, and the ASUS is untouched. Fallback: **option b** (Azure, B2ms or larger, Pay-as-you-go), with a budget cap and auto-shutdown. Option c is a licence-checked ISO for whichever hypervisor is chosen. Option d is not recommended for ACL/Job Object tests.

Owner must approve before anything is created:
1. Which host: a personal PC (spec, free disk, Windows edition for Hyper-V) or Azure.
2. For Azure: subscription, account used, region, VM size, monthly budget cap, auto-shutdown schedule, and who holds the admin password.
3. For the ISO: confirmation that test use of the Evaluation Center licence is acceptable, or the owner's own Windows licence.
4. Network: VM has no access to ASUS, production or real keys/data; snapshot before each test run.
5. Accepted cost (all cost lines above are either the Azure 0.0496 USD/h figure or UNVERIFIED).
