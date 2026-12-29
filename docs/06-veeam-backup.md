# Módulo 06 — Backup Corporativo com Veeam Backup & Replication

## Objetivo
Implementar uma rotina de backup automatizada para os servidores críticos do laboratório no **VMware Workstation**, combinando repositório otimizado para redução de espaço, retenção de longo prazo (GFS) e validação de restauração granular.

## Arquitetura e Repositório
- **Servidor de backup:** `VEEAM-SRV` (`10.10.20.50`, 5 GB RAM)
- **Repositório:** `VEEAM-REPO` em `E:\Backups`
- **Sistema de arquivos:** ReFS com bloco de **64 KB** e suporte a **Fast Clone** (redução de duplicação em cadeias com *Synthetic Full* e GFS)
- **Estratégia:** Incremental com *Synthetic Full* semanal (Sábados) e retenção **GFS** (semanal/mensal configurada no job)

## Jobs Configurados
| Servidor / Função | IP | Nome do Job | Janela |
| :--- | :--- | :--- | :--- |
| `DC01` (AD / DNS / DHCP) | `10.10.20.10` | `BKP DIARIO - 01h00 - 07D - DC01-AD` | `01:00` |
| `ORACLE-SRV` (Oracle Linux) | `10.10.20.30` | `BKP DIARIO - 01h30 - 07D - ORACLE-SRV` | `01:30` |
| `LINUX-SRV` (Ubuntu / Zabbix / MariaDB) | `10.10.20.20` | `BKP DIARIO - 02h00 - 07D - ZABBIX-SRV` | `02:00` |

## Por que GFS no Job Diário (em vez de Job Mensal separado)?
- Evita reler 100% dos dados dos servidores de produção pela rede em um job paralelo.
- Reaproveita pontos já consolidados no repositório ReFS (`Fast Clone`), reduzindo consumo de disco e conflito de janelas/snapshots.
- Centraliza o histórico de restauração e auditoria no mesmo job.

## Validação e Restore
- Execução sequencial do **Full inicial** (um job por vez devido ao limite de RAM do laboratório) com verificação de `.vbk`/`.vbm` em `E:\Backups`.
- Teste de **Guest Files Restore** (extração granular de arquivo para pasta temporária e desmontagem limpa da sessão).

## Troubleshooting Real (Lições Aprendidas)
- **Restrição de nomenclatura no Linux Agent:** o caractere `:` no nome do job foi bloqueado no fluxo do Linux; padronização ajustada para `01h30` / `02h00`.
- **Dimensionamento de memória:** execução inicial exigiu atenção à RAM do `VEEAM-SRV` (5 GB) e execução escalonada dos jobs.
- **Atualização de credenciais:** após troca de credencial SSH do `LINUX-SRV`, o *Rescan* do *Protection Group* foi validado com `Success` e a associação do job conferida antes da nova rodada.
