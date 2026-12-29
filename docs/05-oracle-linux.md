# Módulo 05 — Oracle Linux (`ORACLE-SRV`)

## Objetivo
Documentar o provisionamento base, o endurecimento inicial e o papel do `ORACLE-SRV` (`10.10.20.30`, Oracle Linux, 2 GB RAM) no laboratório, preparando o host para proteção via Veeam e futuras camadas de aplicação (Web Server, Proxy Reverso e publicação via VIP).

## Papel do `ORACLE-SRV` na Arquitetura
- **Rede e conectividade:** IP estático na faixa `10.10.20.0/24`, resolução de nomes via DNS interno (`DC01`) e saída controlada pelo `FW01`.
- **Backup e recuperação:** incluído na rotina escalonada do Veeam (`BKP DIARIO - 01h30 - 07D - ORACLE-SRV`) com retenção GFS no repositório ReFS.
- **Evolução planejada:** hospedagem de serviços HTTP/HTTPS (Nginx/Apache) e atuação como alvo de *proxy reverso* por trás de VIP/DNAT no `FW01`.

## Administração, Repositórios e Pacotes
- **Acesso remoto:** SSH com usuário operacional e elevação controlada via `sudo`, mantendo tráfego restrito pelas regras do `FW01`.
- **Repositórios e kernel:** atenção à disponibilidade de pacotes base, headers do kernel e módulos de compilação quando agentes ou serviços exigirem integração em nível de kernel.
- **Monitoramento:** agente de monitoramento apontando para o `LINUX-SRV` (`10.10.20.20`) para acompanhar CPU, memória, disco e disponibilidade de serviços.

## Validação e Diagnóstico
- `hostnamectl`, `ip a` e `cat /etc/resolv.conf` para conferir identidade, endereçamento e DNS.
- `systemctl status sshd` e `dnf repolist` (ou `yum repolist`) para validar acesso e repositórios.
- Testes de conectividade de porta para o servidor de monitoramento e para o `VEEAM-SRV`.

## Troubleshooting Real (Lições Aprendidas)
- **Sintoma:** tentativas de instalação do agente do Veeam no `ORACLE-SRV` (`10.10.20.30`) esbarraram em resposta `403`, ausência de `kernel-devel` e dependência de `dkms`.
- **Causa raiz:** incompatibilidade/restrição de acesso ao repositório ou ausência de pacotes de compilação alinhados ao kernel em uso no host.
- **Correção aplicada:** [registrar o ajuste final de repositório/kernel ou alternativa adotada no job de backup]
- **Evidência:** [nome do print em `screenshots/` ou saída sanitizada do `dnf`/log]
