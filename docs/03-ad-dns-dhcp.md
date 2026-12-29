# Módulo 03 — Active Directory, DNS e DHCP (`DC01`)

## Objetivo
Documentar a base de identidade, resolução de nomes e endereçamento automático do laboratório no `DC01` (`10.10.20.10`, Windows Server 2022, 4 GB RAM), garantindo consistência para autenticação, monitoramento e backup.

## Papel do `DC01` na Arquitetura
- **Domínio:** `corp.local` (ou domínio interno definido no lab)
- **Serviços:** AD DS (identidade, OUs, grupos e GPOs), DNS interno (resolução direta/reversa e registros de localização) e DHCP (distribuição de IPs e reservas para servidores/estações).
- **Dependência crítica:** todos os hosts da rede `10.10.20.0/24` devem apontar para o DNS interno para resolver nomes corporativos e serviços.

## Estrutura de DNS
- **Zona direta (`Forward Lookup Zone`):** registros `A` para hosts (`dc01`, `srv01`/`linux-srv`, `oracle-srv`, `veeam-srv`) e registros `CNAME` para serviços futuros (ex.: proxy reverso/VIP).
- **Zona reversa (`Reverse Lookup Zone`):** registros `PTR` para auditoria e diagnóstico de rede.
- **Registros `SRV` e `Netlogon`:** localização de controladores de domínio, Kerberos e LDAP.
- **Encaminhadores (`Forwarders`):** resolução externa controlada (ex.: DNS do `FW01` ou resolvers públicos aprovados) com atenção a TTL e cache.

## Escopos e Reservas DHCP
- **Escopo principal:** faixa `10.10.20.0/24` com gateway apontando para o `FW01` e DNS para `10.10.20.10`.
- **Reservas / IPs estáticos:** manter servidores críticos (`DC01`, `LINUX-SRV`, `ORACLE-SRV`, `VEEAM-SRV`) em endereços fixos para evitar quebra de agentes, rotas e jobs de backup.
- **Opções DHCP:** Lease Time adequado ao laboratório e registro dinâmico de DNS quando aplicável.

## Validação e Diagnóstico
- `nltest /dsgetdc:<dominio>` e `dcdiag` (checagem de saúde do AD/SYSVOL/Netlogon).
- `nslookup` / `Resolve-DnsName` para registros `A`, `PTR` e `SRV`.
- `ipconfig /all` e renovação de lease (`ipconfig /release` + `ipconfig /renew`) em clientes DHCP.

## Troubleshooting Real (Lições Aprendidas)
- **Sintoma:** [registrar falha de resolução, registro SRV ausente ou conflito de escopo]
- **Causa raiz:** [registrar origem identificada durante os testes]
- **Correção aplicada:** [registrar ajuste de zona, forwarder, reserva ou regra no `FW01`]
- **Evidência:** [nome do print em `screenshots/` ou saída sanitizada]
