Incident Log

Each entry follows the same format: Symptom, Diagnosis, Root cause, Fix, Lesson.

1. SSH to 127.0.0.1 refused

Symptom: connect to host 127.0.0.1 port 22: Connection refused when trying to SSH to the server from my main PC.

Diagnosis: 127.0.0.1 is the loopback address, which always means "this machine." My PC was trying to SSH into itself.

Root cause: I used the wrong target address. The server's real LAN IP was needed.

Fix: Ran ip a on the server to find its LAN address and connected to that.

Lesson: Read the address in an error message before assuming the service is broken.

2. Ethernet interface showed NO-CARRIER

Symptom: ip a showed the Ethernet interface as state DOWN with NO-CARRIER, and no IP address.

Diagnosis: NO-CARRIER means the network card detects no link at all, which points to the physical layer (cable, port, or the device on the other end) rather than any configuration.

Root cause: The Ethernet cable was not making a connection.

Fix: Reseated the cable. The interface changed to state UP, LOWER_UP.

Lesson: Start at the bottom of the stack: physical link, then addressing, then services.

3. Link was up but no IPv4 address (netplan)

Symptom: The interface was up, but only an IPv6 link-local address (fe80::) was present. No IPv4 address, so no way to SSH in.

Diagnosis: Checked the netplan config with sudo cat /etc/netplan/*.yaml. The Ethernet block had no dhcp4: true, so the system never asked the router for an address.

Root cause: Missing DHCP setting in the netplan configuration.

Fix: Rewrote the config with dhcp4: true, then hit two follow-on errors:

invalid YAML: inconsistent indentation. YAML is whitespace-sensitive, and pasting into an editor auto-indented the lines. I rewrote the file with a here-document (tee with <<'EOF') so the indentation was exact.
permissions ... are too open. Netplan wants its files readable only by root, fixed with sudo chmod 600.

Applied with sudo netplan apply and got a DHCP lease.

Lesson: Config files fail on small formatting details. Read the error line number, and prefer writing files in a way that preserves exact whitespace.

4. SSH "Permission denied" and ping "General failure" (VPN)

Symptom: ssh: connect to host ... port 22: Permission denied, and ping to the server returned status 11050 / "General failure." Pings to the router failed too.

Diagnosis:

The error wording mattered. A rejected password reads "Permission denied (publickey,password)" after connecting. This one failed before any connection was made.
The server's firewall (ufw) already allowed port 22, so I ruled out the server.
"General failure" on a ping to the router meant my own PC was not sending local traffic. That pointed at software on the PC.

Root cause: A VPN client on the Windows PC was blocking local network traffic.

Fix: Disconnected the VPN. SSH worked immediately.

Lesson: Decide which end is at fault before changing configuration. Changing firewall rules on the server would not have fixed a client-side problem.

5. Locked out of SSH after disabling password login

Symptom: After disabling password authentication, ssh returned Permission denied (publickey). Neither a key nor a password could get me in.

Diagnosis: Password login was off, but the server was not accepting my key. At that point the SSH route was closed, so I worked from the laptop's physical console, which SSH settings do not affect.

Root cause: My public key had not been installed correctly in ~/.ssh/authorized_keys, so I disabled passwords before key login actually worked. (Edit this line if your cause differs.)

Fix:

Re-enabled password login. My first rm of the override file failed, so I located the file that was actually setting PasswordAuthentication no with grep -ri PasswordAuthentication /etc/ssh/ and sshd -T.
Re-copied the public key to the server.
Opened a second, fresh session and confirmed key login worked on its own.
Only then disabled password login again, and confirmed a forced password attempt was rejected.

Lesson: Never lock the door while still standing outside it. Keep an existing session open, test the new method in a separate window, and only then remove the old one. Use sshd -T to see the setting that is really in effect, not just what a config file appears to say.

6. usermod: group 'docker' does not exist

Symptom: Adding my user to the docker group failed.

Diagnosis: docker --version worked, so Docker was installed. The package had not created the group.

Root cause: The docker group did not exist on this system.

Fix: sudo groupadd docker, then sudo usermod -aG docker <user>, then logged out and back in so the group membership applied. docker run hello-world then worked without sudo.

Lesson: Group changes only take effect in new login sessions.

7. Docker Compose failed with a YAML error

Symptom: yaml: line 17: could not find expected ':' on docker compose up -d.

Diagnosis: My compose file should have been 15 lines. I checked it with cat -n docker-compose.yml and found extra text beyond the last line.

Root cause: The heredoc end marker (EOF) had been typed into the file itself instead of being used to close the command.

Fix: Removed the stray line, confirmed the file ended at restart: unless-stopped, and re-ran the compose command.

Lesson: cat -n shows line numbers, which makes "line 17" errors easy to trace.

8. Pi-hole running, but my PC was still using the router for DNS

Symptom: Pi-hole answered queries correctly, but nslookup on my PC reported 192.168.100.1 (the router) as the DNS server, and Pi-hole showed no queries from my PC.

Diagnosis:

Tested Pi-hole from the server itself: nslookup google.com 127.0.0.1 returned answers.
Tested it from the PC without changing any settings: nslookup google.com <server-ip> also returned answers. So Pi-hole and the network path were fine.
Ran ipconfig /all on the PC. The DNS Servers line on the active adapter listed only the router.

Root cause: The manual DNS change had not been applied (I had reverted it earlier while troubleshooting a temporary loss of internet), so the router's DHCP lease kept supplying its own DNS address.

Fix: Set the adapter's DNS to the Pi-hole address with a public resolver as a fallback, using PowerShell:

powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("<pihole-ip>","1.1.1.1")

Verified with ipconfig /all and nslookup, then confirmed my PC appeared as a client in the Pi-hole query log.

Lesson: Test each component separately (server, then network path, then client). nslookup shows which server actually answered, which is more reliable than assuming the setting took effect. Keep a fallback DNS while testing so a failure does not cost the machine its internet.

9. Uptime Kuma showed "outdated version"

Symptom: The dashboard displayed a notice that the version was outdated.

Diagnosis: My compose file used the louislam/uptime-kuma:1 image tag, which tracks the old 1.x line.

Root cause: I had pinned an old major version.

Fix: Because nothing was configured yet, I changed the tag to :2 and started with fresh data. (With existing monitors, the safe path is to stop the container, back up the data folder, change the tag, start it, and watch the logs during migration.)

Lesson: Pinning a major version is good practice, but pin a current one, and back up data before any major-version upgrade.

Planned: whole-network DNS

Next I plan to point the whole network at Pi-hole. ISP-supplied routers sometimes lock the DNS fields, so I will document what the router allows and which workaround I used.
