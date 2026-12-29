# Módulo 01 — Ambiente, Redes Virtuais e Topologia

## Objetivo
Estabelecer a base física e virtual do laboratório corporativo no **VMware Workstation**, definindo segmentação de rede, alocação de recursos dentro do limite do host e convenções de endereçamento para todos os módulos subsequentes.

## Host Físico e Hypervisor
- **Host:** ASUS TUF F16 (24 GB RAM)
- **Hypervisor:** VMware Workstation
- **Diretriz de dimensionamento:** priorizar estabilidade e operação simultânea controlada, evitando sobrealocação de memória e escalonando janelas críticas (como backups Full iniciais).

## Topologia e Endereçamento
| Hostname | Função / Papel | Endereço IP | Recursos Base |
| :--- | :--- | :--- | :--- |
| `FW01` | Firewall pfSense (roteamento, NAT, regras, VIP/VPN) | — | 1 GB RAM |
| `DC01` | Windows Server (AD DS, DNS, DHCP) | `10.10.20.10` | 4 GB RAM |
| `LINUX-SRV` | Ubuntu Server (Zabbix Server, MariaDB, dump lógico) | `10.10.20.20` | 2 GB RAM |
| `ORACLE-SRV` | Oracle Linux (base de serviços / futuro Web & Proxy) | `10.10.20.30` | 2 GB RAM |
| `VEEAM-SRV` | Windows Server (Veeam B&R, repositório ReFS `E:\`) | `10.10.20.50` | 5 GB RAM |

## Organização das Redes Virtuais (VMnets)
- **WAN / Externa:** interface externa do `FW01` para saída de internet/testes controlados.
- **LAN / Servidores (`10.10.20.0/24`):** segmento principal onde residem `DC01`, `LINUX-SRV`, `ORACLE-SRV` e `VEEAM-SRV`.
- **Evoluções planejadas:** segmentação adicional para testes de VIP/DNAT, proxy reverso e acesso remoto via VPN.

## Diagrama de Topologia
- Adicionar o diagrama exportado em `diagrams/` (ex.: Draw.io ou Excalidraw) e referenciá-lo aqui quando subir a imagem.

## Boas Práticas Aplicadas no Lab
- IPs estáticos documentados por função.
- Separação clara entre plano de controle/serviços (`DC01`, `LINUX-SRV`, `ORACLE-SRV`), borda (`FW01`) e proteção de dados (`VEEAM-SRV`).
- Sanitização obrigatória de credenciais, chaves e dados sensíveis antes de qualquer commit.
