# Enterprise Infrastructure Lab

Laboratório corporativo virtualizado desenvolvido no **VMware Workstation** com foco em redes, segurança, serviços de diretório, monitoramento, backup e recuperação de desastres.

## Objetivos
- Praticar administração e *troubleshooting* em um ambiente multi-servidor próximo ao corporativo.
- Documentar configurações, validações e incidentes reais resolvidos em formato de *runbooks*.
- Servir como portfólio técnico prático de infraestrutura.

## Arquitetura do Ambiente
- **Host físico:** ASUS TUF F16 (24 GB RAM)
- **Hypervisor:** VMware Workstation

| Hostname | Sistema / Função | IP | Recursos |
| :--- | :--- | :--- | :--- |
| `FW01` | pfSense (Firewall / NAT / Roteamento) | - | 1 GB RAM |
| `DC01` | Windows Server 2022 (AD DS, DNS, DHCP) | `10.10.20.10` | 4 GB RAM |
| `LINUX-SRV` | Ubuntu Server (Zabbix Server + MariaDB) | `10.10.20.20` | 2 GB RAM |
| `ORACLE-SRV` | Oracle Linux (Serviços / Web & Proxy) | `10.10.20.30` | 2 GB RAM |
| `VEEAM-SRV` | Windows Server 2022 (Veeam B&R CE) | `10.10.20.50` | 5 GB RAM / `E:\` ReFS 64 KB |

## Documentação (Em construção)
- [✅] `docs/01-ambiente-e-topologia.md` — Redes virtuais, switches e dimensionamento
- [✅] `docs/02-firewall-pfsense.md` — Interfaces, aliases, regras stateful e logs
- [✅] `docs/03-ad-dns-dhcp.md` — Domínio, registros A/PTR/SRV e escopos DHCP
- [✅] `docs/04-zabbix-monitoring.md` — Zabbix Server, MariaDB, agents e alertas
- [✅ ] `docs/05-oracle-linux.md` — Provisionamento base e SSH
- [✅] `docs/06-veeam-backup.md` — Repositório ReFS 64 KB, Protection Groups, GFS e troubleshooting
- [✅] `docs/07-dump-banco-e-restore.md` — `mariadb-dump` consistente e testes de restauração
- [ ] `docs/08-web-proxy-vip.md` — Nginx, Proxy Reverso HTTPS, VIP e DNAT
- [ ] `docs/09-vpn-acesso-remoto.md` — VPN e regras restritas
