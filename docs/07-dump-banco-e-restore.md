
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
Consultas úteis: crontab -l, sudo crontab -l, systemctl status cron.

Validação de Restore Lógico
Verificação de integridade com gzip -t.

Restauração em banco isolado (zabbix_restore_test), contagem de tabelas via information_schema.tables e remoção do banco temporário após o teste.

Troubleshooting Real
Permissão e edição: criação/edição de scripts em /usr/local/bin/ exige privilégios de root (sudo); linha residual EOF ao final do arquivo foi removida e validada com bash -n.

Acesso SSH: login direto de root por senha permanece bloqueado; acesso operacional feito com usuário rayan + sudo.


---

### 3. Script sanitizado para `configs/backup-zabbix-db.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/var/backups/mariadb"
DB_NAME="zabbix"
RETENTION_DAYS=7
TIMESTAMP="$(date +"%Y-%m-%d_%H-%M")"
OUTPUT_FILE="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.sql.gz"

if command -v mariadb-dump >/dev/null 2>&1; then
    DUMP_BIN="mariadb-dump"
elif command -v mysqldump >/dev/null 2>&1; then
    DUMP_BIN="mysqldump"
else
    echo "ERRO: mariadb-dump/mysqldump não encontrado." >&2
    exit 1
fi

mkdir -p "$BACKUP_DIR"
"$DUMP_BIN" --single-transaction --routines --triggers --events --databases "$DB_NAME" | gzip -9 > "$OUTPUT_FILE"

[[ -s "$OUTPUT_FILE" ]] || { echo "ERRO: dump vazio: $OUTPUT_FILE" >&2; exit 1; }
gzip -t "$OUTPUT_FILE"

find "$BACKUP_DIR" -name "${DB_NAME}_*.sql.gz" -type f -mtime +"$RETENTION_DAYS" -delete
echo "[OK] $(date '+%F %T') - Dump gerado: $OUTPUT_FILE"
