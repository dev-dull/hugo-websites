---
title: "State of the Homelab 2026: Hardware, Software, and the Channel (Homelab – Ep. 0x00D)"
date: 2026-12-15T22:07:17+00:00
draft: false
showHeadingAnchors: true
showReadingTime: false
showDate: false
---

{{< youtube S4yXoxNapYM >}}

## Description
It's December, so it's time for the end-of-year state of the homelab. The rack top to bottom, the network closet I almost forgot about, the VLANs (and a TV that spies way too much), and then the software: the stuff keeping Proxmox and Kubernetes alive, plus a few personal projects shown live, including building a brand-new app in Single Use Software on camera.

Stick around to the end for an honest state-of-the-channel update.

⏱️ Chapters
0:00 End-of-year homelab (and a silly hat)
0:39 The network rack, top down
1:27 Bottom of the rack: the UPS
1:43 The network leg I almost forgot
2:44 TrueNAS, the HTPC, and the AI box
3:43 Up to the desk
3:59 Network, VLANs, and a very chatty TV
5:34 TrueNAS apps
6:23 Argo CD and the Kubernetes cluster
7:05 Grafana: is any of this still working?
7:56 Immich
8:16 Linkwarden ate my tabs
9:18 mAIndmeld: LLMs that vote
11:21 Single Use Software: building an app live
15:28 The ETS (employer tracking system)
18:47 State of the channel
22:25 Sweet dreams

📦 What's in the box
- Network: UniFi Dream Machine Pro, a 48-port 1 Gb switch with a 10 Gb uplink, a UniFi 10 Gb switch
- Storage: TrueNAS (VM disks for Proxmox over 10 Gb, plus Vaultwarden, Postgres and Gitea) https://www.truenas.com/
- Virtualization: Proxmox VE https://www.proxmox.com/
- DNS / ad blocking: two Pi-holes, one on a Raspberry Pi 4 https://pi-hole.net/
- HTPC: Plex and RetroArch on Pop!_OS
- AI box: dual Xeon with an RTX 2080, running Qwen4 35B
- GitOps: Argo CD https://argo-cd.readthedocs.io/ with External Secrets Operator https://external-secrets.io/
- Secrets: Vaultwarden https://github.com/dani-garcia/vaultwarden
- Dashboards: Grafana https://grafana.com/
- Photos: Immich https://immich.app/
- Bookmarks: Linkwarden https://linkwarden.app/
- My projects:
  - mAIndmeld https://github.com/dev-dull/mAIndmeld
  - Single Use Software (SUS) https://github.com/dev-dull/single-use-software
  - The job board: https://github.com/dev-dull/job-search-automations
- The QAM modulator video: https://youtu.be/HVNEm6zJVws

💬 I'm moving my Git hosting off Gitea. What should I use instead, ideally something that runs on TrueNAS? Tell me in the comments.

🔔 If you keep ending up back here, please subscribe. It genuinely helps the channel.
❤️ Patreon: https://www.patreon.com/cw/Questionable_Commands

#homelab #selfhosted #kubernetes #proxmox #truenas
