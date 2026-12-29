> 🇵🇹 [Ler em Português](README.md) | 🇬🇧 English

# School Network & Systems Infrastructure

Hands-on capstone project developed during my CET Level 5 course in Network and Systems Management (Portugal), simulating the IT infrastructure of a 600 m² (30 m × 20 m) technology school.

Since I did not have enterprise hardware at home, I split the project into three layers: physical design and budget, network simulation in Cisco Packet Tracer, and a 5-VM virtualized lab in VirtualBox. *(Note: screenshots, UI apps, and spreadsheet templates are in Portuguese.)*

---

## 1. Physical design & budget

- **Space & cabling:** 600 m² facility with 43 network drops (38 RJ45 wall ports across 19 dual faceplates + 5 PoE Access Points), Cat6 LSZH UTP cable, 40×20 mm PVC trunking, and a 48-port modular patch panel.
- **19" 18U rack:** dedicated firewall/router appliance (pfSense/OPNsense, 4 Gigabit ports), managed L2/L3 48-port Gigabit PoE+ switch (370 W) + 4 SFP, 5 Wi-Fi 6 (AX3000) PoE ceiling APs, virtualization host server (16 cores, 64 GB RAM, 2×1 TB NVMe), 2-bay NAS with 2×2 TB enterprise drives in RAID 1, and a 1500 VA / 900 W rack UPS.
- **Room equipment:** 23 desktop + 24" monitor sets (14 IT labs, 4 admin office, 5 teachers' room), 1 touchscreen queue kiosk (entrance hall), 2 A4 laser network MFPs, 4 PoE SIP IP phones, and 1 POS terminal (cafeteria).
- **Total budget:**
  - Structured cabling: **€1,629.90**
  - Rack & networking: **€4,390.00**
  - Room equipment: **€16,122.00**
  - Labor & Fluke certification: **€1,075.00**
  - **Total (excl. VAT):** **€23,216.90** | VAT (23%): €5,339.89 | **Total (incl. VAT):** **€28,556.79**

### VLAN & IP addressing plan

| VLAN | Name | Subnet | Default Gateway | Intended use |
| :--- | :--- | :--- | :--- | :--- |
| 10 | `ADMINISTRACAO` | `192.168.10.0/24` | `192.168.10.1` | Admin office, admin printer, queue kiosk |
| 20 | `DOCENTES` | `192.168.20.0/24` | `192.168.20.1` | Teachers' room, teachers' printer, cafeteria POS |
| 30 | `ALUNOS_TIC` | `192.168.30.0/24` | `192.168.30.1` | IT Labs 1 & 2, student Wi-Fi |
| 40 | `VOIP` | `192.168.40.0/24` | `192.168.40.1` | IP phones (ext. 100 Admin, 101 Staff, 102 Cafeteria, 103 Hall) |
| 50 | `SERVIDORES` | `192.168.50.0/24` | `192.168.50.1` | Internal DNS/Web server (Packet Tracer simulation) |
| 99 | `GESTAO` | `192.168.99.0/24` | `192.168.99.1` | Switch/AP remote management (Native VLAN) |
| WAN | `ISP_EXTERNO` | `200.10.10.0/30` | `200.10.10.1` | `RTR-ESCOLA` (`.2`) ↔ `RTR-ISP` (`.1`) link |

---

## 2. Network simulation (Cisco Packet Tracer)

*(Scaled-down logical topology representing the 6 physical zones: Admin Office, Entrance Hall, Teachers' Room, IT Labs 1 & 2, Cafeteria, and Wi-Fi.)*

![Packet Tracer Topology](02-packet-tracer/01-topologia-packet-tracer.png)

- **`RTR-ISP` (Cisco 2911):** `Loopback0 8.8.8.8/32`, WAN link `200.10.10.1/30`, and static route to `192.168.0.0/16`.
- **`RTR-ESCOLA` (Cisco 2811):**
  - *Router-on-a-Stick* with 802.1Q subinterfaces for VLANs 10, 20, 30, 40, 50, and 99 (`native`).
  - NAT/PAT (`overload`) with `access-list 1` for `192.168.0.0/16` and default route to `200.10.10.1`.
  - 4 DHCP pools (`VLAN10_ADMIN`, `VLAN20_DOCENTES`, `VLAN30_ALUNOS`, `VLAN40_VOIP`) with `.1`–`.10` excluded, `dns-server 192.168.50.10` (`SVR-ESCOLA`), and `option 150 ip 192.168.40.1` for VoIP.
  - Cisco `telephony-service` with extensions `100`–`103` mapped to four `7960` IP phones.
  - Remote SSH access (`login local`, `transport input ssh`) and `service password-encryption`.
- **`SW-CORE-01` and `SW-ACESSO-02` (Cisco 2960-24TT):**
  - `802.1Q` trunks with `native vlan 99` and allowed list `10,20,30,40,50,99`.
  - Management via `interface Vlan99` (`192.168.99.2` on core, `192.168.99.3` on access), `default-gateway 192.168.99.1`, and `Vlan1` shut down.
  - Voice/data separation (`switchport voice vlan 40` on `Fa0/5` and `Fa0/6` on both switches).
  - Unused ports administratively shut down (`Fa0/8–24` on core; `Fa0/13–24` and `Gi0/2` on access).
  - On `SW-ACESSO-02`: `ip ssh version 2`, `ip ssh time-out 60`, `no ip domain-lookup`, `logging synchronous`, and `banner motd`.

*All passwords and hashes in `02-packet-tracer/configs/` have been replaced with `<REDACTED>`.*

---

## 3. Virtualized lab (VirtualBox — 5 VMs)

Each VM uses two NICs: **Host-Only** (`192.168.56.0/24`) for the isolated lab network and **NAT** (`10.0.3.15/24`, isolated per VM) strictly for internet access and updates.

### `SRV-LINUX-01` (`192.168.56.201`) & `SRV-LINUX-02` (`192.168.56.202`) — Debian 13 (Kernel 6.12)
- **Linux VLAN subinterfaces:** `lan0.10`–`lan0.50` and `lan0.99` (`.201` and `.202`), alongside `lan0` (`192.168.56.x`).
- **High availability (Keepalived / VRRP):** instance `VI_ESCOLA` (`virtual_router_id 51`, unicast) managing VIP **`192.168.56.200/24`**, `chk_apache` (`weight -20`), node 1 `MASTER` (priority 100), and node 2 `BACKUP` (priority 90).
- **Database & replication (MariaDB 11.8.9):** `escola_db` and `glpidb` replicated **Master → Replica** from node 1 to node 2 (`replicate_wild_do_table = escola_db.%, glpidb.%`, `read_only = 1` on replica), verified with `Slave_IO_Running: Yes`, `Slave_SQL_Running: Yes`, `Seconds_Behind_Master: 0`, and zero errors.
- **Web server (Apache2 2.4.72 + self-signed HTTPS):** Public Portal (`portal.escola.local`), custom internal Intranet showing active HA node (`intranet.escola.local`), queue management app backed by `escola_db`, GLPI (`tickets.escola.local`), Roundcube (`webmail.escola.local`), VoIP Manager (`voip.escola.local`), and reverse proxy for Uptime Kuma (`monitor.escola.local`).
- **Identity, AAA & mail:** OpenLDAP (`slapd 2.6.10`, `dc=escola,dc=local`, OUs `Administracao`, `Docentes`, `Alunos`) managed via LDAP Account Manager 9.0, `nslcd`/`nscd`, FreeRADIUS (`3.2.7`) tested with `radtest`, and Postfix (`3.10.13`) + Dovecot + Roundcube (individual mailboxes and `secretaria@escola.local` group/alias).
- **Docker:** `louislam/uptime-kuma:1` (internal port `3001`, exposed via HTTPS) monitoring 8 services (`Gestão LDAP`, `GLPI (Helpdesk)`, `OpenLDAP`, `Postfix (Email)`, `Samba (NAS)`, `Sistema de Senhas`, `VoIP Manager`, and `Webmail`) and `andrius/asterisk` (SIP `5060/udp`, tested via MicroSIP on ext. `100`).
- **Security, logging, VPN & storage:** SSH banner, **UFW** (`deny incoming`, `deny routed`) allowing web, LDAP, mail, Samba, VoIP, Syslog (`514` TCP/UDP), MariaDB `3306/tcp` restricted to `.202`, FreeRADIUS `1812`/`1813` UDP restricted to `192.168.56.0/24`, and WireGuard `51820/udp` (`wg0` `10.8.0.1/24`, node 1 only); `fail2ban`; `rsyslog`; `md0` (`4.9 GB` at `/srv/nas`); and Samba.

### `OMV-NAS` (`192.168.56.30`) — OpenMediaVault 8.3
- Dedicated `/dev/sdb1` data disk (`40 GB` ext4) with active SMB shares: `NAS-ESCOLA-01` (`fraposo`) and `PAP-26-27` (`@pap-26-27`). *(No RAID in the VM; RAID 1 is included in the physical budget.)*

### `SRV-WIN-AD` (`192.168.56.10`) — Windows Server 2022 Standard Evaluation
- **Roles:** AD DS (`escola.local` / `ESCOLA`), DNS, File and Storage Services, and Print Services *(no DHCP — DHCP is simulated on the Packet Tracer router)*.
- **AD structure:** OUs `Administracao`, `Alunos`, `Docentes`, and `Computadores_Escola`; users `aluno1` and `prof1`; groups `GG_Alunos` and `GG_Docentes`.
- **9 GPOs:** `Default Domain Policy`, `Default Domain Controllers Policy`, `GPO_AnyDesk`, `GPO_Bloqueio`, `GPO_Credenciais`, `GPO_Edge`, `GPO_Mapear_Partilhas`, `GPO_Wallpaper_Escola`, and `GPO_WUpdate`.
- **Clean DNS:** static A records for `intranet`, `monitor`, `portal`, `tickets`, `voip`, and `webmail` (`192.168.56.200`), `omv-nas` (`192.168.56.30`), `srv-win-ad` (`192.168.56.10`), plus client `SVR-CLIENTE-01` (`192.168.56.20`). IPv4 NAT records (`10.0.3.15`) removed and timezone aligned to `(UTC+00:00)` (Lisbon).
- **Drive mappings verified on the server (`26-srv-win-ad-unidades-rede.png`):** `W:` (`PAP-26-27` via `\\omv-nas.escola.local`), `X:` (`NAS-ESCOLA-01` via `\\192.168.56.30`), `Y:` (`Docentes`), and `Z:` (`Alunos`).

### `SVR-CLIENTE-01` (`192.168.56.20`) — Windows 10 Enterprise Evaluation
- Joined to `escola.local`, AnyDesk installed, DNS resolution verified (`Resolve-DnsName intranet.escola.local` → `192.168.56.200`).

---

## 4. Testing & validation

All evidence is stored in `02-packet-tracer/` and `03-laboratorio-vms/screenshots/`:

- **Packet Tracer connectivity:** `ping` from `PC0` to `8.8.8.8` and `192.168.99.2` with `0% loss`.
- **Keepalived failover:** stopping `apache2` on `SRV-LINUX-01` automatically moved VIP `192.168.56.200` and the Intranet to `SRV-LINUX-02`.
- **MariaDB replication:** `SHOW REPLICA STATUS\G` on `SRV-LINUX-02` showing `IO/SQL Running: Yes`, `Seconds_Behind_Master: 0`, and `0` errors.
- **Monitoring:** Uptime Kuma over HTTPS showing **8 Up / 0 Down**. *(Earlier test runs caught Samba drops and `ECONNREFUSED` on GLPI caused by a legacy `192.168.0.201` IP, subsequently fixed.)*
- **Helpdesk (GLPI):** end-to-end ticket workflow — open, troubleshoot (restart Print Spooler), resolve, and approve.
- **Mail, LDAP, RADIUS & VoIP:** individual and group (`secretaria@escola.local`) email delivery in Roundcube; `ldapsearch` and LAM management; `radtest` returning `Access-Accept` (screenshot retains legacy `NAS-IP-Address = 192.168.0.201`); ext. `100` registered on Asterisk via MicroSIP.
- **Windows DNS:** `SVR-CLIENTE-01` resolving `intranet.escola.local` to `192.168.56.200`.

![Uptime Kuma Monitoring](03-laboratorio-vms/screenshots/21-uptime-kuma-8-up.png)

---

## 5. Known limitations & next steps

Because this is a home lab, these are the improvements I would make before moving to production:

- **Non-DB synchronization:** MariaDB replicates automatically, but web files (`/var/www`), mailboxes, and OpenLDAP still need automated sync (`rsync`/`lsyncd` or native replication) between nodes.
- **TLS & firewall ports:** web sites use self-signed certificates (hence the browser warning) — production would use an internal CA or Let's Encrypt. Ports `636/tcp` (LDAPS) and `587/tcp` (SMTP Submission) are open in node 1's UFW, while services currently listen only on `389` and `25` until TLS is enabled on them.
- **Hardening & minor cleanups:** standardize `ip ssh version 2` and `banner motd` on `RTR-ESCOLA` and `SW-CORE-01`, assign unique passwords per network device, confirm UFW rules on `SRV-LINUX-02`, move `SVR-CLIENTE-01` from the default `Computers` container into OU `Computadores_Escola`, and validate `net use` under an `aluno1`/`prof1` client session.
- **Separate environments & directories:** Packet Tracer (`192.168.50.10`) and VirtualBox (`192.168.56.10`) are isolated networks; Active Directory and OpenLDAP were deployed side by side for practice and would be unified in production.
- **Storage & AP trunks:** configure actual RAID 1 on `OMV-NAS` (matching the physical budget) and use `trunk` ports on APs when multiple SSIDs/VLANs are required.
- **Privacy note:** all users, names, and school data are fictional; passwords in terminals/UIs are blurred or redacted, and exported device configs use `<REDACTED>`.
