> 🇵🇹 Português | 🇬🇧 [Read in English](README.en.md)

# Infraestrutura de Rede e Sistemas — Projeto Escola

Projeto prático desenvolvido no âmbito do CET Nível 5 em Gestão de Redes e Sistemas, simulando a infraestrutura de uma escola de tecnologia com 600 m² (30 m × 20 m).

Como não tinha hardware empresarial físico disponível em casa, dividi o trabalho em três camadas: desenho físico e orçamento, simulação de rede no Cisco Packet Tracer e laboratório com 5 máquinas virtuais no VirtualBox.

---

## 1. Projeto físico e orçamento

- **Espaço e cablagem:** escola de 600 m² com 43 pontos de rede (38 tomadas RJ45 em 19 caixas duplas + 5 Access Points PoE), cabo UTP Cat6 LSZH, calha técnica 40×20 mm e patch panel modular de 48 portas.
- **Bastidor 19" 18U:** firewall/router dedicado (pfSense/OPNsense, 4 portas Gigabit), switch gerível L2/L3 de 48 portas Gigabit PoE+ (370 W) + 4 SFP, 5 APs Wi-Fi 6 (AX3000) PoE, servidor host de virtualização (16 cores, 64 GB RAM, 2×1 TB NVMe), NAS de 2 baias com 2×2 TB em RAID 1 e UPS rack 1500 VA / 900 W.
- **Equipamentos de sala:** 23 conjuntos PC + monitor 24" (14 salas TIC, 4 secretaria, 5 professores), 1 quiosque tátil de senhas (hall), 2 impressoras laser de rede A4, 4 telefones IP VoIP PoE SIP e 1 terminal POS (refeitório).
- **Orçamento total:**
  - Cablagem estruturada: **1.629,90 €**
  - Bastidor e rede: **4.390,00 €**
  - Equipamentos de sala: **16.122,00 €**
  - Mão de obra e certificação Fluke: **1.075,00 €**
  - **Total s/ IVA:** **23.216,90 €** | IVA (23%): 5.339,89 € | **Total c/ IVA:** **28.556,79 €**

### Plano de VLANs e endereçamento IP

| VLAN | Nome | Sub-rede | Default Gateway | Utilização prevista |
| :--- | :--- | :--- | :--- | :--- |
| 10 | `ADMINISTRACAO` | `192.168.10.0/24` | `192.168.10.1` | Secretaria, impressora secretaria, quiosque de senhas |
| 20 | `DOCENTES` | `192.168.20.0/24` | `192.168.20.1` | Sala de professores, impressora prof., POS refeitório |
| 30 | `ALUNOS_TIC` | `192.168.30.0/24` | `192.168.30.1` | Salas TIC 1 e TIC 2, Wi-Fi alunos |
| 40 | `VOIP` | `192.168.40.0/24` | `192.168.40.1` | Telefones IP (ext. 100 Sec., 101 Prof., 102 Ref., 103 Hall) |
| 50 | `SERVIDORES` | `192.168.50.0/24` | `192.168.50.1` | Servidor interno DNS/Web (simulação Packet Tracer) |
| 99 | `GESTAO` | `192.168.99.0/24` | `192.168.99.1` | Gestão remota dos switches/APs (Native VLAN) |
| WAN | `ISP_EXTERNO` | `200.10.10.0/30` | `200.10.10.1` | Ligação `RTR-ESCOLA` (`.2`) ↔ `RTR-ISP` (`.1`) |

---

## 2. Simulação de rede (Cisco Packet Tracer)

*(Topologia lógica reduzida face ao orçamento físico, distribuída por 6 zonas: Secretaria, Hall de Entrada, Sala de Professores, Sala TIC 1 e 2, Refeitório e Wi-Fi.)*

![Topologia Packet Tracer](02-packet-tracer/01-topologia-packet-tracer.png)

- **`RTR-ISP` (Cisco 2911):** `Loopback0 8.8.8.8/32`, ligação WAN `200.10.10.1/30` e rota estática para `192.168.0.0/16`.
- **`RTR-ESCOLA` (Cisco 2811):**
  - *Router-on-a-Stick* com subinterfaces dot1Q para VLANs 10, 20, 30, 40, 50 e 99 (`native`).
  - NAT/PAT (`overload`) com `access-list 1` para `192.168.0.0/16` e rota default para `200.10.10.1`.
  - 4 pools DHCP (`VLAN10_ADMIN`, `VLAN20_DOCENTES`, `VLAN30_ALUNOS`, `VLAN40_VOIP`) com exclusões `.1`–`.10`, `dns-server 192.168.50.10` (`SVR-ESCOLA`) e `option 150 ip 192.168.40.1` para VoIP.
  - Cisco `telephony-service` com extensões `100`–`103` associadas a 4 telefones IP `7960`.
  - Acesso remoto SSH (`login local`, `transport input ssh`) e `service password-encryption`.
- **`SW-CORE-01` e `SW-ACESSO-02` (Cisco 2960-24TT):**
  - Trunks `802.1Q` com `native vlan 99` e lista permitida `10,20,30,40,50,99`.
  - Gestão via `interface Vlan99` (`192.168.99.2` no core e `192.168.99.3` no acesso), `default-gateway 192.168.99.1`, `Vlan1` em `shutdown`.
  - Separação de dados e voz (`switchport voice vlan 40` em `Fa0/5` e `Fa0/6` nos dois switches).
  - Portas livres em `shutdown` (`Fa0/8–24` no core; `Fa0/13–24` e `Gi0/2` no acesso).
  - No `SW-ACESSO-02`: `ip ssh version 2`, `ip ssh time-out 60`, `no ip domain-lookup`, `logging synchronous` e `banner motd`.

*As palavras-passe e hashes dos ficheiros exportados em `02-packet-tracer/configs/` foram substituídos por `<REDACTED>`.*

---

## 3. Laboratório virtualizado (VirtualBox — 5 VMs)

As VMs usam duas placas de rede: **Host-Only** (`192.168.56.0/24`) para o laboratório isolado e **NAT** (`10.0.3.15/24`, isolada por VM) apenas para acesso à internet/atualizações.

### `SRV-LINUX-01` (`192.168.56.201`) e `SRV-LINUX-02` (`192.168.56.202`) — Debian 13 (Kernel 6.12)
- **Subinterfaces VLAN Linux:** `lan0.10` a `lan0.50` e `lan0.99` (`.201` e `.202`), além da `lan0` (`192.168.56.x`).
- **Alta disponibilidade (Keepalived / VRRP):** instância `VI_ESCOLA` (`virtual_router_id 51`, unicast) com IP virtual **`192.168.56.200/24`**, `chk_apache` (`weight -20`), nó 1 `MASTER` (prioridade 100) e nó 2 `BACKUP` (prioridade 90).
- **Base de dados e replicação (MariaDB 11.8.9):** bases `escola_db` e `glpidb` replicadas em **Master → Replica** do nó 1 para o nó 2 (`replicate_wild_do_table = escola_db.%, glpidb.%`, `read_only = 1` na réplica), validadas com `Slave_IO_Running: Yes`, `Slave_SQL_Running: Yes`, `Seconds_Behind_Master: 0` e zero erros.
- **Servidor Web (Apache2 2.4.72 + HTTPS autoassinado):** Portal Público (`portal.escola.local`), Intranet de gestão escolar própria com estado do nó ativo (`intranet.escola.local`), Sistema de Senhas da Secretaria ligado a `escola_db`, GLPI (`tickets.escola.local`), Roundcube (`webmail.escola.local`), VoIP Manager (`voip.escola.local`) e proxy reverso para o Uptime Kuma (`monitor.escola.local`).
- **Identidade, autenticação e correio:** OpenLDAP (`slapd 2.6.10`, `dc=escola,dc=local`, OUs `Administracao`, `Docentes` e `Alunos`) gerido via LDAP Account Manager 9.0, `nslcd`/`nscd`, FreeRADIUS (`3.2.7`) validado via `radtest`, Postfix (`3.10.13`) + Dovecot + Roundcube (email individual e grupo `secretaria@escola.local`).
- **Docker:** `louislam/uptime-kuma:1` (porta interna `3001`, exposto via HTTPS) a monitorizar os 8 serviços (`Gestão LDAP`, `GLPI (Helpdesk)`, `OpenLDAP`, `Postfix (Email)`, `Samba (NAS)`, `Sistema de Senhas`, `VoIP Manager` e `Webmail`) e `andrius/asterisk` (SIP `5060/udp`, testado com MicroSIP na extensão `100`).
- **Segurança, logs, VPN e armazenamento:** banner SSH, firewall **UFW** (`deny incoming`, `deny routed`) com regras para web, LDAP, correio, Samba, VoIP, Syslog (`514` TCP/UDP), MariaDB `3306/tcp` restrita ao `.202`, FreeRADIUS `1812`/`1813` UDP restritas a `192.168.56.0/24` e WireGuard `51820/udp` (`wg0` `10.8.0.1/24`, só no nó 1); `fail2ban`; `rsyslog`; `md0` (`4,9 GB` em `/srv/nas`) e Samba.

### `OMV-NAS` (`192.168.56.30`) — OpenMediaVault 8.3
- Disco de dados dedicado `/dev/sdb1` (`40 GB` ext4) com partilhas SMB ativas: `NAS-ESCOLA-01` (`fraposo`) e `PAP-26-27` (grupo `pap-26-27`). *(Sem RAID na VM; o RAID 1 está previsto no orçamento físico.)*

### `SRV-WIN-AD` (`192.168.56.10`) — Windows Server 2022 Standard Evaluation
- **Roles:** AD DS (`escola.local`, `ESCOLA`), DNS, File and Storage Services e Print Services *(sem DHCP — o DHCP ficou apenas no Packet Tracer)*.
- **Estrutura AD:** OUs `Administracao`, `Alunos`, `Docentes` e `Computadores_Escola`; utilizadores `aluno1` e `prof1`; grupos `GG_Alunos` e `GG_Docentes`.
- **9 GPOs:** `Default Domain Policy`, `Default Domain Controllers Policy`, `GPO_AnyDesk`, `GPO_Bloqueio`, `GPO_Credenciais`, `GPO_Edge`, `GPO_Mapear_Partilhas`, `GPO_Wallpaper_Escola` e `GPO_WUpdate`.
- **DNS limpo:** registos estáticos para `intranet`, `monitor`, `portal`, `tickets`, `voip` e `webmail` (`192.168.56.200`), `omv-nas` (`192.168.56.30`) e `srv-win-ad` (`192.168.56.10`), mais o cliente `SVR-CLIENTE-01` (`192.168.56.20`). Registos IPv4 da placa NAT (`10.0.3.15`) removidos e fuso horário acertado para `(UTC+00:00)` (Lisboa).
- **Mapeamentos verificados no servidor (`26-srv-win-ad-unidades-rede.png`):** `W:` (`PAP-26-27` via `\\omv-nas.escola.local`), `X:` (`NAS-ESCOLA-01` via `\\192.168.56.30`), `Y:` (`Docentes`) e `Z:` (`Alunos`).

### `SVR-CLIENTE-01` (`192.168.56.20`) — Windows 10 Enterprise Evaluation
- Integrado no domínio `escola.local`, com AnyDesk instalado e resolução DNS validada (`Resolve-DnsName intranet.escola.local` → `192.168.56.200`).

---

## 4. Testes e validações realizados

Todas as evidências estão organizadas em `02-packet-tracer/` e `03-laboratorio-vms/screenshots/`:

- **Rede (Packet Tracer):** `ping` a partir de `PC0` para `8.8.8.8` e `192.168.99.2` com `0% loss`.
- **Failover Keepalived:** paragem manual do `apache2` no `SRV-LINUX-01` com passagem automática do VIP `192.168.56.200` e da Intranet para o `SRV-LINUX-02`.
- **Replicação MariaDB:** `SHOW REPLICA STATUS\G` no `SRV-LINUX-02` com `IO/SQL Running: Yes`, `Seconds_Behind_Master: 0` e sem erros.
- **Monitorização:** Uptime Kuma em HTTPS com **8 Up / 0 Down**. *(Em testes anteriores tinha apanhado quebras no Samba e `ECONNREFUSED` no GLPI devido a um IP antigo `192.168.0.201`, entretanto corrigidos.)*
- **Helpdesk (GLPI):** abertura, tratamento técnico (reinício do *Spooler de Impressão*), resolução e aprovação pelo utilizador (`Impressora da Secretaria não imprime`).
- **Correio, LDAP, RADIUS e VoIP:** envio individual e para grupo (`secretaria@escola.local`) no Roundcube; consultas `ldapsearch` e gestão no LAM; `radtest` com `Access-Accept` (mostrando apenas o resquício `NAS-IP-Address = 192.168.0.201` do teste inicial); registo da extensão `100` no Asterisk via MicroSIP.
- **DNS e Windows:** resolução de `intranet.escola.local` para `.200` a partir do `SVR-CLIENTE-01`.

![Monitorização Uptime Kuma](03-laboratorio-vms/screenshots/21-uptime-kuma-8-up.png)

---

## 5. Limitações conhecidas e próximos passos

Por ser um ambiente de laboratório, ficam documentados os pontos que afinaria antes de passar a produção:

- **Sincronização fora da BD:** o MariaDB replica automaticamente, mas os ficheiros web (`/var/www`), correio e OpenLDAP ainda precisariam de sincronização (`rsync`/`lsyncd` ou replicação própria) entre os nós.
- **TLS e portas:** os sites usam certificados autoassinados (motivo do aviso *Not secure* no browser) — em produção usaria uma CA interna ou Let's Encrypt. As portas `636/tcp` (LDAPS) e `587/tcp` (SMTP Submission) estão abertas na UFW do nó 1, mas os serviços ainda só escutam em `389` e `25` até o TLS ser ativado.
- **Regras e *hardening* pendentes:** uniformizar `ip ssh version 2` e `banner motd` no `RTR-ESCOLA` e `SW-CORE-01`, usar passwords distintas por equipamento de rede, confirmar a UFW do `SRV-LINUX-02`, mover o `SVR-CLIENTE-01` do contentor `Computers` para a OU `Computadores_Escola` e validar `net use` com sessão de `aluno1`/`prof1` no cliente.
- **Diretórios e ambientes distintos:** os dados do Packet Tracer (`192.168.50.10`) e do VirtualBox (`192.168.56.10`) vivem em redes separadas; o Active Directory e o OpenLDAP foram montados em paralelo para prática — em produção seriam unificados.
- **Armazenamento e APs:** configurar RAID 1 real no `OMV-NAS` (tal como previsto no orçamento) e usar portas `trunk` nos APs caso fossem necessários múltiplos SSIDs/VLANs.
- **Nota de privacidade:** todos os utilizadores, nomes e dados escolares são fictícios; as palavras-passe em terminal/painéis foram tapadas nas capturas e substituídas por `<REDACTED>` nas configurações exportadas.
