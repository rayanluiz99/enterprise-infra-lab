# Módulo 02 — Firewall e Roteamento (`FW01` / pfSense)

## Objetivo
Documentar a base de borda, segmentação e controle de tráfego do laboratório no **pfSense (`FW01`)**, preparando o ambiente para serviços internos, publicação via VIP/DNAT e acesso remoto por VPN.

## Papel do `FW01` na Arquitetura
- **Hostname:** `FW01` (1 GB RAM no VMware Workstation)
- **Funções:** firewall *stateful*, roteamento entre segmentos, NAT/PAT, aliases, bloqueio padrão e base para VIPs e VPNs.
- **Premissa de desenho:** manter as interfaces separadas por função (ex.: WAN para saída/testes, LAN/servidores em `10.10.20.0/24` e evoluções isoladas para DMZ/VIP).

## Interfaces e Segmentação
| Interface | Função | Endereçamento / Observação |
| :--- | :--- | :--- |
| `WAN` | Saída externa / testes controlados | Recebe link/endereço da rede externa do host |
| `LAN` | Rede principal de servidores (`LAB-SERVERS`) | Gateway da sub-rede `10.10.20.0/24` |
| `OPTx` (futuro) | Segmentação adicional / testes de VIP ou VPN | Reservado para expansões do laboratório |

## Organização de Regras e Políticas
- **Aliases:** agrupar hosts, sub-redes e portas (ex.: DNS, LDAP/Kerberos, SSH, HTTP/HTTPS) para evitar regras duplicadas e facilitar auditoria.
- **Avaliação *top-down* e *stateful*:** regras específicas de permissão ficam no topo; o tráfego de retorno legítimo segue pelo rastreamento de estado.
- **Bloqueio explícito no final:** negar o que não foi autorizado e registrar logs nos pontos críticos para *troubleshooting*.

## NAT, VIPs e VPN (Evolução do Módulo)
- **Outbound NAT:** saída controlada dos servidores para atualizações e repositórios.
- **Port Forward (DNAT) + VIP:** publicação de serviços (como Web Server / Proxy Reverso) sem expor o IP real do servidor.
- **VPN:** acesso remoto seguro (ex.: OpenVPN ou WireGuard) restrito à rede `10.10.20.0/24`.

## Validação e Auditoria
- Conferir conectividade e rotas (`ping`, `Test-NetConnection`, `traceroute` / `tracert`).
- Revisar *Firewall Logs* após alterações para confirmar *pass* ou *block* esperados.
- Exportar backups do `config.xml` (sem senhas, certificados ou chaves privadas) para `configs/` antes de mudanças maiores.

## Troubleshooting Real (Lições Aprendidas)
- Registrar aqui os ajustes de regra, bloqueios inesperados de DNS/SSH e conflitos de NAT encontrados na prática.
