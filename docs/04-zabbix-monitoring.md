# Módulo 04 — Monitoramento com Zabbix (`LINUX-SRV` / `srv01`)

## Objetivo
Documentar a instalação, configuração e operação do stack de monitoramento no `LINUX-SRV` (`srv01`, `10.10.20.20`, Ubuntu Server, 2 GB RAM), garantindo visibilidade de disponibilidade, recursos e serviços do laboratório antes que falhas afetem a operação.

## Papel do `LINUX-SRV` na Arquitetura
- **Componentes principais:** Zabbix Server, banco relacional MariaDB (`zabbix`), interface web (Apache/Nginx + PHP) e coleta via agentes.
- **Integração com backup e banco:** o banco `zabbix` recebe dump lógico diário (`01:45` via `cron`) antes do snapshot/backup de imagem do Veeam (`02:00`).
- **Acesso operacional:** SSH com usuário `rayan` e elevação via `sudo` (login direto de `root` por senha desabilitado).

## Coleta, Templates e Agentes
- **Zabbix Agent / Agent 2:** coleta de métricas de SO (CPU, memória, disco, rede e status de serviços) nos hosts do laboratório (`DC01`, `ORACLE-SRV`, `FW01` e o próprio `srv01`).
- **Templates:** aplicação de templates base por sistema operacional e ajuste de limiares para evitar ruído em um ambiente virtualizado com RAM contida.
- **Portas de referência:** `10050/tcp` (agente ativo/passivo) e `10051/tcp` (trapper/server), respeitando as regras de firewall do `FW01`.

## Alertas, Dashboards e Rotina
- **Dashboards:** visão consolidada de hosts *up/down*, latência e utilização de armazenamento (incluindo atenção ao disco `/` do `srv01`).
- **Notificações:** canal de alerta (ex.: Telegram/webhook) para avisos críticos sem depender de checagem manual contínua.
- **Manutenção:** janelas de manutenção durante *Synthetic Full*, atualizações de SO ou testes de falha intencional.

## Validação e Diagnóstico
- `systemctl status zabbix-server mariadb` e checagem de logs em `/var/log/zabbix/zabbix_server.log`.
- Confirmação de coleta no frontend (último *data* recente e ausência de *queue* acumulada).
- Teste de conectividade de porta entre servidor e agentes (`nc -zv` / `Test-NetConnection`).

## Troubleshooting Real (Lições Aprendidas)
- **Sintoma:** [registrar falha de agente, fila acumulada, erro de conexão com MariaDB ou alerta falso]
- **Causa raiz:** [registrar origem identificada durante os testes ou cenários de falha]
- **Correção aplicada:** [registrar ajuste de template, firewall, serviço ou retenção]
- **Evidência:** [nome do print em `screenshots/` ou trecho sanitizado de log]
