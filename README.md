# Awesome-SASE-Zero-Trust-Platform

# Top SASE & Zero Trust Platform Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Converged Secure Access Service Edge (SASE), Zero Trust Network Access (ZTNA), SD-WAN Overlays, Secure Web Gateways (SWG), Identity-Aware Proxies & Workload Microsegmentation*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SASE & Zero Trust Platforms**. These converged architectures unite wide-area networking (SD-WAN) with cloud-delivered security services (ZTNA, SWG, CASB, FWaaS)—verifying user identity, device posture, and workload context continuously rather than trusting traditional network perimeters.

**Examples** include Cloudflare One, Zscaler Zero Trust Exchange, Palo Alto Prisma SASE, Netskope One, Cato SASE Cloud, Cisco Secure Access, Versa SASE, Fortinet Unified SASE, Forcepoint ONE, and Perimeter 81 (Check Point Harmony SASE) (the category leaders).

**Open-source emphasis**: No single open-source project replicates an entire global commercial SASE backbone alone, so this section is heavily expanded with every major active project across the core SASE & Zero Trust building blocks: ZTNA & WireGuard mesh platforms, programmable zero-trust overlay networks, SD-WAN virtual routers & edge firewalls, identity-aware proxies, Secure Web Gateways, and workload microsegmentation — ideal for network security architects, DevSecOps engineers, and infrastructure teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare One (SASE Platform)](https://cloudflare.com)**  
  Cloud-native SASE platform uniting ZTNA (Access), Secure Web Gateway (Gateway), Magic WAN, Magic Firewall, DLP, and Remote Browser Isolation over Cloudflare's global Anycast network.

- **[Zscaler Zero Trust Exchange](https://zscaler.com)**  
  Cloud-native security platform connecting users, devices, and workloads directly to applications via Zero Trust Private Access (ZPA), Internet Access (ZIA), and Digital Experience (ZDX).

- **[Palo Alto Networks Prisma SASE](https://paloaltonetworks.com)**  
  Converged SASE solution uniting Prisma Access (ZTNA 2.0, Cloud SWG, CASB, FWaaS) with Prisma SD-WAN and Autonomous Digital Experience Management.

- **[Netskope One](https://netskope.com)**  
  Single-engine Security Service Edge (SSE) and SASE platform combining ZTNA, Next-Gen SWG, CASB, inline DLP, and SD-WAN across global NewEdge data centers.

- **[Cato SASE Cloud](https://catonetworks.com)**  
  Single-pass cloud SASE platform converging a global private backbone, SD-WAN edge appliances, ZTNA, FWaaS, SWG, and IPS in one unified management console.

- **[Cisco Secure Access](https://cisco.com)**  
  Cloud-delivered SSE and SASE suite integrating ZTNA, DNS-layer security, Secure Web Gateway, Cloud-Delivered Firewall, and Duo device posture enforcement.

- **[Versa SASE](https://versa-networks.com)**  
  Unified, multi-tenant SASE platform integrating full-featured SD-WAN routing, next-generation firewall, ZTNA, SWG, and AI-driven network operations.

- **[Fortinet Unified SASE](https://fortinet.com)**  
  Converged networking and security platform uniting FortiOS Secure SD-WAN with cloud-delivered ZTNA, SWG, CASB, and FWaaS.

- **[Forcepoint ONE](https://forcepoint.com)**  
  Data-first SSE and SASE platform enforcing unified DLP, ZTNA, SWG, CASB, and Zero-Trust Content Disarm and Reconstruction (CDR) across web and cloud apps.

- **[Check Point Harmony SASE (formerly Perimeter 81)](https://checkpoint.com)**  
  Hybrid SASE platform combining identity-centric ZTNA, Firewall-as-a-Service, SD-WAN, and encrypted full-mesh private networking.

## Open-Source GitHub Projects

- **[OpenZiti (`openziti/ziti`)](https://github.com)**  
  Comprehensive open-source zero-trust programmable overlay network and smart-routing fabric providing dark-service ZTNA connectivity with zero open inbound ports and application SDKs.

- **[NetBird (`netbirdio/netbird`)](https://github.com)**  
  Open-source zero-trust peer-to-peer overlay network and ZTNA platform combining WireGuard encryption with centralized ACLs, SSO/MFA, device posture checks, and NAT traversal.

- **[Headscale (`juanfont/headscale`)](https://github.com)**  
  Open-source, self-hosted implementation of the Tailscale control server enabling organizations to run private WireGuard mesh ZTNA networks under complete self-hosted control.

- **[Firezone (`firezone/firezone`)](https://github.com)**  
  Open-source zero-trust access platform built on WireGuard and Rust offering granular resource-level policies, identity provider sync (OIDC/SAML), and split tunneling.

- **[Netmaker (`gravitl/netmaker`)](https://github.com)**  
  High-speed open-source WireGuard automation and virtual networking platform connecting multi-cloud VPCs, data centers, Kubernetes clusters, and remote workers.

- **[Nebula (`slackhq/nebula`)](https://github.com)**  
  Scalable open-source overlay networking tool created at Slack featuring mutual cryptographic certificate authentication, decentralized peer discovery, and embedded firewall rules.

- **[ZeroTier (`zerotier/ZeroTierOne`)](https://github.com)**  
  Open-source global virtual Ethernet switch and encrypted P2P SD-WAN/ZTNA engine supporting software-defined rules, multipath routing, and self-hosted controllers.

- **[VyOS (`vyos/vyos-1x`)](https://github.com)**  
  Enterprise-grade open-source network operating system and virtual router supporting BGP, OSPF, WireGuard, IPsec, VXLAN, QoS, and policy-based routing for branch SD-WAN edges.

- **[OPNsense (`opnsense/core`)](https://github.com)**  
  Hardened open-source firewall and routing platform bundling WireGuard/IPsec, multi-WAN failover, Squid forward proxy, Unbound DNS filtering, and Suricata IPS for branch SASE edges.

- **[Pomerium (`pomerium/pomerium`)](https://github.com)**  
  Leading open-source identity-aware access proxy (Cloudflare Access / BeyondCorp alternative) enforcing continuous identity and device-context authorization for internal web apps.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access platform uniting SSH, Kubernetes, database, Windows RDP, and internal web access with short-lived certificates and session recording.

- **[Authelia (`authelia/authelia`)](https://github.com)**  
  Lightweight, high-performance open-source authentication and authorization server adding 2FA/WebAuthn and fine-grained access rules to reverse proxies (Traefik, NGINX, Caddy).

- **[Squid Cache (`squid-cache/squid`)](https://github.com)**  
  Industry-standard open-source caching and forwarding HTTP/HTTPS Secure Web Gateway proxy supporting SSL-Bump TLS inspection, ACL URL filtering, and ICAP malware scanning.

- **[AdGuard Home (`AdguardTeam/AdGuardHome`)](https://github.com)**  
  Network-wide open-source DNS proxy and content blocker supporting DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), Safe Browsing, and per-client threat sinkholing.

- **[Neko (`m1k1o/neko`) & KasmVNC (`kasmtech/workspaces-images`)](https://github.com)**  
  Containerized Remote Browser Isolation (RBI) engines streaming disposable, sandboxed browsers over WebRTC to protect users from zero-day web threats.

- **[SPIFFE & SPIRE (`spiffe/spire`)](https://github.com)**  
  CNCF graduated open-source workload identity framework automatically issuing short-lived cryptographic X.509 and JWT SVIDs for zero-trust service-to-service mTLS.

- **[Cilium (`cilium/cilium`)](https://github.com)**  
  CNCF graduated eBPF-based networking, observability, and security fabric enforcing identity-aware Layer 3–7 microsegmentation and transparent mTLS across Kubernetes workloads.

- **[Keycloak (`keycloak/keycloak`) & authentik (`goauthentik/authentik`)](https://github.com)**  
  Enterprise open-source Identity Providers delivering centralized SSO, phishing-resistant Passkeys/WebAuthn MFA, and dynamic policy evaluation for zero-trust access.

- **[Open Policy Agent / OPA (`open-policy-agent/opa`)](https://github.com)**  
  CNCF graduated general-purpose Policy-as-Code engine powering context-aware zero-trust authorization decisions across APIs, gateways, and infrastructure.

- **[Fleet (`fleetdm/fleet`)](https://github.com)**  
  Open-source osquery device posture platform verifying disk encryption, OS patch levels, and endpoint compliance before granting zero-trust network access.

### Additional Strong Open-Source Options

- **[Defguard (`DefGuard/defguard`)](https://github.com)** for an open-source enterprise WireGuard VPN written in Rust featuring built-in 2FA/MFA, SSO, and YubiKey provisioning.
- **[Pangolin (`fosrl/pangolin`)](https://github.com)** for a self-hosted tunneled reverse proxy with identity and access control (Cloudflare Tunnel / Access alternative).
- **[Boundary (`hashicorp/boundary`)](https://github.com)** for identity-based Privileged Access Management (PAM) automating dynamic host/service access without exposing network perimeters.
