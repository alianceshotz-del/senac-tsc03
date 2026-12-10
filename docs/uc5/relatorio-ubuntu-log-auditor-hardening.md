# Relatório técnico — Ubuntu Log Auditor, auditoria de logs e hardening

**Data da atividade:** não informada no documento de origem  
**Servidor:** `svrpedro` — Ubuntu Server 26.04.1 LTS  
**IPv4:** `10.24.86.225` — interface `enp0s3`  
**Host administrativo autorizado:** `10.24.86.26`

## 1. Objetivo e escopo

O relatório consolida a implantação do Ubuntu Log Auditor (`vaamonde/ubuntu-log`), a configuração de acesso de leitura a registros do sistema, o controle de acesso por UFW, a configuração demonstrativa de regras TCP-Wrappers e outras medidas de hardening aplicadas ao servidor.

A aplicação foi instalada em `/opt/ubuntu-log`, executada pelo usuário de sistema `logaudit` por meio da unidade `logauditor.service` e disponibilizada na porta TCP 10000.

## 2. Implantação do Ubuntu Log Auditor

### 2.1 Dependências e código-fonte

O procedimento informado incluiu a instalação de Node.js, Git, cURL e Vim, seguida da clonagem do repositório `vaamonde/ubuntu-log` em `/opt/ubuntu-log`.

### 2.2 Conta de serviço e acesso aos logs

Foi criado o usuário de sistema `logaudit`, sem shell interativo, e ele foi adicionado ao grupo `adm` para leitura dos registros de sistema indicados no relatório:

- `/var/log/ufw.log`
- `/var/log/auth.log`
- `/var/log/syslog`
- `/var/log/fail2ban.log`

Também foram configuradas ACLs para permitir a leitura do diretório `/var/log/audit` e do arquivo `audit.log`, incluindo ACL padrão no diretório para tentar manter a permissão em arquivos criados posteriormente. Foram criados `/var/log/deny.log` e `/var/log/allow-ssh.log`, com proprietário `root:adm` e modo `0640`.

### 2.3 Unidade systemd

A unidade `/etc/systemd/system/logauditor.service` foi configurada para executar `/usr/bin/node server.js` como `logaudit`. O relatório registra as diretivas de isolamento `NoNewPrivileges=true`, `ProtectSystem=strict` e escrita restrita a `/opt/ubuntu-log/data`.

O serviço foi habilitado com `systemctl enable --now logauditor.service`. A aplicação foi validada na porta TCP 10000.

## 3. Controle de acesso: UFW e TCP-Wrappers

### 3.1 UFW

Foi removida uma regra anterior que limitava o SSH para toda a sub-rede `10.24.86.0/24`. Segundo o relatório, a regra mantida permite SSH na porta TCP 22 somente a partir do host administrativo `10.24.86.26`.

As liberações genéricas para as portas TCP 10000 e 80, em IPv4 e IPv6, também foram removidas. O acesso ao painel na porta TCP 10000 foi restringido ao host administrativo, com registro `log-all`. A política de entrada padrão permaneceu como `deny incoming`.

### 3.2 TCP-Wrappers

Foram configurados `/etc/hosts.allow` e `/etc/hosts.deny` com regras para o serviço `sshd` e ações `spawn` destinadas a registrar eventos em `/var/log/allow-ssh.log` e `/var/log/deny.log`.

O próprio levantamento registra que o OpenSSH instalado não possui integração com `libwrap`, identificada por meio de uma verificação com `ldd`. Portanto, essas regras não constituem uma camada efetiva de bloqueio do OpenSSH nesse ambiente. O controle efetivo de rede é realizado pelo UFW. Os testes com `tcpdmatch` validam a interpretação das regras TCP-Wrappers, mas não demonstram que o daemon SSH aplica essas regras.

## 4. Testes e validações registrados

- `tcpdmatch sshd 10.24.86.50`: resultado informado como `access: denied`.
- `tcpdmatch sshd 10.24.86.26`: resultado informado como `access: granted`.
- Foram inseridos registros de teste com timestamp UTC nos arquivos de eventos TCP-Wrappers para validar o parser do painel.
- O painel foi acessado em `http://10.24.86.225:10000/#/log/tcpw-deny`; o relatório informa que os sete indicadores de fontes de log estavam verdes e que os registros apareciam na tabela.
- Um teste de conexão TCP à porta 23, originado de `10.24.86.26`, apresentou `TcpTestSucceeded : False`.
- O registro correspondente foi localizado em `/var/log/ufw.log`, com evento `[UFW BLOCK]`, e exibido na área de firewall do painel.

Os resultados acima são os declarados no relatório recebido; não foram fornecidos arquivos de saída, capturas ou logs independentes para revalidação.

## 5. Medidas adicionais de hardening

### 5.1 Firewall

- Porta TCP 10000 restrita ao host administrativo `10.24.86.26`, com `log-all`.
- Remoção das liberações genéricas para TCP 10000 e TCP 80 em IPv4 e IPv6.
- Política padrão de entrada: `deny incoming`.

### 5.2 OpenSSH

Foi criado `/etc/ssh/sshd_config.d/99-hardening.conf` com as seguintes configurações informadas:

- `PermitRootLogin no`
- `AllowUsers senac`
- `MaxAuthTries 3`
- `MaxSessions 2`
- `X11Forwarding no`
- `ClientAliveInterval 300`

### 5.3 Fail2Ban

O arquivo `/etc/fail2ban/jail.local` foi configurado para a jail `sshd`, com backend `systemd`, três falhas permitidas em uma janela de 600 segundos e banimento por 3600 segundos.

### 5.4 Parâmetros de rede do kernel e atualizações

O relatório registra a criação de `/etc/sysctl.d/99-network-hardening.conf` com:

- `tcp_syncookies = 1`
- `rp_filter = 1`
- `accept_redirects = 0`
- `send_redirects = 0`
- `icmp_echo_ignore_broadcasts = 1`

Também foi habilitado o mecanismo `unattended-upgrades` para atualizações automáticas de segurança.

## 6. Observações de auditoria e pontos a confirmar

1. **TCP-Wrappers e OpenSSH:** como o OpenSSH não está ligado à `libwrap`, `hosts.allow`, `hosts.deny` e `tcpdmatch` não comprovam filtragem real das conexões SSH. O UFW é a barreira de rede efetiva descrita.
2. **Conta permitida no SSH:** a configuração apresentada neste relatório usa `AllowUsers senac`. Isso difere de registros anteriores do laboratório que mencionavam `AllowUsers admin pedro`. É necessário confirmar qual política está efetivamente ativa no servidor atual antes de consolidar o inventário.
3. **Host administrativo:** este relatório usa `10.24.86.26`. Registros anteriores do ambiente UC5 mencionavam outros endereços para estações administrativas/clientes. Não se deve presumir que sejam o mesmo equipamento.
4. **Porta web 80:** a remoção da liberação genérica é registrada, mas o documento não informa se o serviço Apache2 foi desativado ou se a porta 80 ficou acessível por outra regra específica.
5. **ACLs e rotação de logs:** a ACL padrão no diretório pode ser herdada por novos arquivos, mas a persistência efetiva deve ser verificada após a rotação real do `audit.log` e conforme o mecanismo de criação usado pelo auditd.
6. **Painel de auditoria:** o acesso ao painel foi restrito por endereço IP. Como o serviço disponibiliza registros de autenticação e sistema, sua exposição deve permanecer limitada e o tráfego deve ser protegido conforme o contexto da rede.
7. **Validação técnica:** recomenda-se manter evidências das regras efetivas do UFW, da configuração SSH resultante, do estado das jails Fail2Ban, dos parâmetros sysctl carregados e das permissões/ACLs dos logs. O relatório de origem não inclui essas saídas completas.

## 7. Comandos de verificação citados ou relacionados ao escopo

Os comandos abaixo são referências para conferir o estado configurado; sua execução e seus resultados não estão anexados a este documento:

```bash
systemctl status logauditor.service
ss -lntp
sudo ufw status numbered
sudo sshd -T
sudo fail2ban-client status sshd
sudo getfacl /var/log/audit /var/log/audit/audit.log
sysctl net.ipv4.tcp_syncookies net.ipv4.conf.all.rp_filter net.ipv4.conf.default.rp_filter
systemctl status unattended-upgrades
```

## 8. Conclusão

O ambiente descrito reúne uma aplicação centralizada para consulta de logs, uma conta de serviço dedicada, permissões de leitura específicas, restrição de acesso ao painel por UFW e medidas adicionais de hardening para SSH, Fail2Ban e parâmetros de rede do kernel.

A principal ressalva técnica é que TCP-Wrappers não aplica o bloqueio ao OpenSSH instalado, devido à ausência de suporte a `libwrap`. Assim, a política de acesso SSH deve ser considerada efetiva no nível de rede por meio do UFW e no nível do serviço pelas configurações próprias do OpenSSH. Também é necessário reconciliar a diretiva `AllowUsers senac` com os registros anteriores do laboratório antes de tratar a configuração como estado definitivo.

---
**Origem:** relatório técnico fornecido pelo usuário. Data de execução não informada. Nenhuma credencial foi incluída.
