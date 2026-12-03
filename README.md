# Building a SOC + Honeynet in Azure (Live Traffic)

![Azure SOC honeynet overview](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/d371ffbf-afe9-4ade-917b-0ab902250ce4)

## TL;DR

I built a small honeynet in Azure, exposed it to the internet, and sent its logs to Microsoft Sentinel. Then I hardened it and measured again.

- **Before hardening:** 236 Sentinel incidents and 70,163 malicious network flows allowed in.
- **After hardening:** 0 incidents and 0 malicious flows. Syslog events dropped from 3,048 to 1.
- **The fix:** lock the network security groups (NSGs) down to my admin workstation, protect the other resources with their built-in firewalls, and use Private Endpoints instead of public ones.

## Contents

- [Overview](#overview)
- [Architecture Before Hardening](#architecture-before-hardening)
- [Attack Maps Before Hardening](#attack-maps-before-hardening)
- [Hardening Steps](#hardening-steps)
- [Architecture After Hardening](#architecture-after-hardening)
- [Attack Maps After Hardening](#attack-maps-after-hardening)
- [Results](#results)
- [Lessons Learned](#lessons-learned)
- [Skills Demonstrated](#skills-demonstrated)

## Overview

I deployed a deliberately insecure environment in Azure and collected its logs in a Log Analytics workspace. Microsoft Sentinel used those logs to build attack maps, trigger alerts and create incidents. I measured the environment for one period while it was exposed, applied security controls, and measured it again for 24 hours.

These are the metrics I tracked:

| Metric | What it measures |
|---|---|
| `SecurityEvent` | Windows event logs |
| `Syslog` | Linux event logs |
| `SecurityAlert` | Alerts triggered in Log Analytics |
| `SecurityIncident` | Incidents created by Sentinel |
| `AzureNetworkAnalytics_CL` | Malicious network flows allowed into the honeynet |

## Architecture Before Hardening

![Architecture before hardening: all resources exposed to the public internet](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/1d0dc389-7161-44e5-b02f-11e09b94d1ad)

The honeynet consisted of:

- 3 virtual machines (2 Windows, 1 Linux)
- A virtual network (VNet)
- Network security groups (NSGs)
- Azure Key Vault
- An Azure Storage account
- A Log Analytics workspace
- Microsoft Sentinel
- Microsoft Defender for Cloud

In the "before" phase, everything was open to the internet. The VMs' NSGs and built-in firewalls allowed broad inbound access, and every other resource had a public endpoint. No Private Endpoints were used.

## Attack Maps Before Hardening

![Attack map before hardening: failed RDP logons against the Windows VMs](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/3e373354-30aa-467e-a68d-2cc4a23e3ce4)
*Failed RDP authentication attempts against the Windows VMs.*

![Attack map before hardening: failed SSH logons against the Linux VM](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/6def3b3e-2bec-482b-bd96-c608cb164b90)
*Failed SSH authentication attempts against the Linux VM.*

![Attack map before hardening: malicious traffic allowed through the NSG](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/7c446a52-6ec7-46f3-8fee-3dab83e58980)
*Malicious traffic allowed in through the NSGs.*

## Hardening Steps

For the "after" phase, I applied these controls:

1. **Network security groups:** blocked all inbound traffic except from my admin workstation.
2. **Built-in firewalls:** protected the other resources, such as Key Vault and the Storage account, with their built-in firewalls.
3. **Private Endpoints:** replaced public endpoints with Private Endpoints, so those resources are no longer reachable from the internet.

## Architecture After Hardening

![Architecture after hardening: NSGs restricted to the admin workstation and Private Endpoints in place](https://github.com/Walter10z/Azure-SOC-Honeynet/assets/102203609/e1777d94-5f18-4267-af1b-fe0e6386dfd8)

## Attack Maps After Hardening

All of the attack map queries returned **no results** for the 24 hours after hardening. There were no failed RDP or SSH logons from the internet and no malicious flows allowed in.

## Results

| Metric | Before | After | Change |
|---|---|---|---|
| `SecurityEvent` (Windows) | 21,670 | 8,922 | −58.8% |
| `Syslog` (Linux) | 3,048 | 1 | −99.97% |
| `SecurityAlert` | 3 | 0 | −100% |
| `SecurityIncident` | 236 | 0 | −100% |
| `AzureNetworkAnalytics_CL` | 70,163 | 0 | −100% |

**Measurement windows**

| Phase | Start | Stop | Duration |
|---|---|---|---|
| Before | 2024-01-11 06:29:29 | 2024-01-12 16:29:29 | 34 hours |
| After | 2024-01-13 18:47:18 | 2024-01-14 18:47:18 | 24 hours |

The "before" window was longer than the "after" window, so the raw percentages above overstate some drops. Per hour, Windows security events fell from about 637 to about 372, a **42% reduction**. The other metrics fell to zero, or nearly zero, under either measure.

**Why Windows events didn't drop to zero:** Windows writes security events for its own local activity, such as service and system logons, whether or not anyone attacks it. The attack map queries for failed RDP logons came back empty after hardening, so the remaining events were not failed logons from the internet.

## Lessons Learned

- **Exposed resources get attacked.** While open to the internet, the honeynet let in 70,163 malicious flows, and Sentinel opened 236 incidents.
- **Network controls give the biggest return.** Restricting the NSGs to one admin IP stopped the internet-facing attacks: zero malicious flows, zero incidents and zero failed logons from outside.
- **Public endpoints are attack surface too.** Private Endpoints take services such as Key Vault and Storage off the public internet.
- **Normalize before comparing.** Measurement windows of different lengths make raw counts misleading, so compare rates per hour.
- **Real use would add noise.** If regular users had been working in the environment, the "after" period would likely have shown more events and alerts.

## Skills Demonstrated

- Microsoft Sentinel: attack maps, alerts and incidents
- Log Analytics workspace configuration and log ingestion
- Azure networking: VNets, NSGs and Private Endpoints
- Microsoft Defender for Cloud
- Windows and Linux log analysis
- Cloud hardening and measuring security outcomes
