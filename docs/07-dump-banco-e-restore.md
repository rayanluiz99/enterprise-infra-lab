
# Módulo 07 — Dump Lógico de Banco de Dados (MariaDB) e Testes de Restore

## Objetivo
Garantir consistência transacional e portabilidade para o banco `zabbix` no `LINUX-SRV` (`10.10.20.20`) por meio de **dump lógico automatizado**, executado antes da janela de backup de imagem do Veeam.

## Estratégia em Duas Camadas
1. **Camada Lógica (`01:45` via `cron`):** `mariadb-dump --single-transaction` compactado em `.sql.gz` em `/var/backups/mariadb/`, com retenção de 7 dias.
2. **Camada de Imagem (`02:00` via Veeam):** captura o SO, configurações e o próprio diretório `/var/backups/mariadb/` dentro do backup diário do `ZABBIX-SRV`.

> **Nota de mercado:** essa abordagem atende bem a bancos de médio porte e ambientes com janela noturna. Em bancos muito grandes ou com SLA estrito de RPO, o mercado complementa ou evolui para backups físicos a quente, réplicas de leitura, *binary logs* (PITR) e clones de snapshot — e, para ambientes de homologação via CI/CD, prioriza *migrations* versionadas e dados anonimizados/sintéticos em vez de cópia bruta de produção.

## Agendamento (`cron`)
- **Entrada no `crontab` do `root`:**
  ```text
  45 1 * * * /usr/local/bin/backup-zabbix-db.sh >> /var/log/backup-zabbix-db.log 2>&1
