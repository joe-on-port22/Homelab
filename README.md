Homelab: Hardened Ubuntu Server on a 2013 Laptop

A small, self-hosted lab built on repurposed hardware to practice Linux administration, networking, and security fundamentals. Every problem I hit along the way is documented in the incident log.

30-second summary

I built a homelab on a 2013 laptop running Ubuntu Server. I hardened it with key-only SSH, a firewall, and fail2ban, then ran Pi-hole for network-wide DNS filtering and Uptime Kuma for monitoring, all in Docker. I documented every issue I hit, including a self-inflicted SSH lockout, and how I diagnosed each one.

Hardware
Component	Detail
Machine	2013 laptop, Intel Core i3-4010U (2 cores / 4 threads, 1.7 GHz)
Memory	8 GB DDR3L
Storage	ADATA SU630 SATA SSD
Network	Wired Ethernet, DHCP reservation on the router
OS	Ubuntu Server LTS (no desktop environment, managed entirely over SSH)
Architecture
Ubuntu Server laptop
DNS (port 53)
monitors
monitors
SSH, key-only
Windows PC (admin workstation)
Pi-hole (Docker)
Uptime Kuma (Docker)
Home router
Internet


What's running
Service	Purpose	How it runs
Pi-hole	Network-level DNS filtering, query logging	Docker Compose
Uptime Kuma (v2)	Uptime and service monitoring (ping, HTTP, DNS, TCP checks)	Docker Compose
OpenSSH	Remote administration, key-only authentication	systemd service
UFW	Host firewall, default deny incoming	systemd service
fail2ban	Bans IPs after repeated failed logins	systemd service
Security hardening
Password authentication disabled for SSH; ed25519 key login only
UFW firewall enabled; SSH allowed, management ports limited to the local subnet where possible
fail2ban watching the SSH jail
Docker installed from Docker's official apt repository, not the distro package
Lid-close suspend disabled so the laptop runs as a headless server
Config tested with sshd -t before restarting the SSH service, with a second session kept open as a safety net


Skills demonstrated
Linux administration: package management, systemd, users and groups, file permissions
Networking: DHCP, DHCP reservations, DNS resolution, ports and firewalls, reading ip, ipconfig, and nslookup output
Container basics: Docker, Docker Compose, volumes, port publishing
Security fundamentals: key-based authentication, least-privilege exposure, log review
Troubleshooting method: isolate the layer, change one thing at a time, verify, document

flowchart LR
  PC["Windows PC<br>(admin workstation)"] -->|"DNS (port 53)"| PH
  PC -->|"SSH, key-only"| LAP
  subgraph LAP["Ubuntu Server laptop"]
    PH["Pi-hole<br>(Docker)"]
    UK["Uptime Kuma<br>(Docker)"]
  end
  LAP --> R["Home router"] --> I(("Internet"))
  UK -.->|"monitors"| R
  UK -.->|"monitors"| PH

Design decisions
Ubuntu Server instead of Desktop: the GUI would consume 1 GB or more of 8 GB of RAM for no benefit on a headless box.
Docker instead of bare installs: services are isolated, easy to remove, and their configs live in version-controlled compose files.
Disabled the systemd-resolved stub listener: Ubuntu's built-in DNS stub occupies port 53, which Pi-hole needs.
Tested Pi-hole on one device before changing the router: a single DNS server is a single point of failure for the whole network, so I confirmed it was stable first and kept a fallback DNS on the test machine.
Roadmap
[ ] Point the whole home network at Pi-hole (depends on what the ISP router allows)
[ ] Add a second Pi-hole on a separate device for redundancy
[ ] WireGuard VPN for secure remote access to the lab
[ ] Wazuh agent on this host, reporting to a Wazuh server on stronger hardware
[ ] Routine log review (SSH auth logs, fail2ban bans, Pi-hole query log)
Repository layout
.
├── README.md
├── docs/               step-by-step build notes
├── configs/            sanitized compose and config files
└── troubleshooting/
    └── incident-log.md every problem hit, with diagnosis and fix
