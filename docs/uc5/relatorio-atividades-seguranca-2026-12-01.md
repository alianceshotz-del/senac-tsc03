# Relatório de atividades — Segurança Cibernética

**Unidade curricular:** UC5 — Planejar e Executar a Segurança Cibernética em Computadores  
**Data:** 01/12/2026

## 1. Identificação do ambiente

| Equipamento | Hostname | Endereço IPv4 | Sistema |
|---|---|---|---|
| Servidor Linux | `svrpedro` | `10.24.86.225` | Ubuntu Server |
| Cliente Windows | `DESKTOP-3H9U7N4` | `10.24.86.59` | Windows 10 |

## 2. Instalação e configuração do MySQL Server

**Versão informada:** MySQL Server 8.4.13 LTS.

### 2.1. Firewall UFW

- Regra de entrada para a porta `3306/tcp`, limitada à rede local `10.24.86.0/24`.
- Registro de logs configurado com `log-all`.

### 2.2. Acesso remoto

Foi configurado `bind-address = 0.0.0.0` no arquivo `/etc/mysql/mysql.conf.d/mysqld.cnf`, seguido da reinicialização do serviço.

### 2.3. Base de dados e autenticação

- Base de dados criada: `db_senac`.
- Utilizador remoto criado: `'pedro'@'10.24.86.%'`.
- O método de autenticação de `'root'@'localhost'` foi alterado de `auth_socket` para `caching_sha2_password`, com senha obrigatória.

**Nota de segurança:** este registro documenta a alteração de autenticação informada, mas não inclui a senha. Como o MySQL escuta em `0.0.0.0`, a restrição de acesso remoto depende das regras do UFW e das permissões concedidas no MySQL.

## 3. Testes no Windows — antivírus e conectividade

O registro da atividade informa:

- Conectividade ICMP (ping) validada entre o servidor `10.24.86.225` e o cliente `10.24.86.59`.
- Acesso remoto bidirecional validado entre os dois equipamentos.
- No Microsoft Defender, `RealTimeProtectionEnabled` e `BehaviorMonitorEnabled` foram verificados como `True`.
- No teste EICAR, um arquivo de assinatura padrão de 68 bytes foi criado e detectado pelo Microsoft Defender.
- Identificador de ameaça informado: `ThreatID: 2147519003`.

**Referências informadas:** AV-TEST, EICAR e Cartilha de Segurança CERT.br.

> O cabeçalho da atividade menciona testes Windows 10 e 11, enquanto a identificação do ambiente lista somente um cliente Windows 10 (`DESKTOP-3H9U7N4`). Este relatório mantém ambas as informações como foram fornecidas; não há identificação de uma segunda máquina Windows 11 nos dados recebidos.

## 4. Desafios de implementação de segurança

### 4.1. AuditD — servidor `svrpedro`

Foram criadas regras permanentes em `/etc/audit/rules.d/identidade.rules` para monitorar alterações nos arquivos de identidade:

```
-w /etc/passwd -p wa -k altera_passwd
-w /etc/group -p wa -k altera_group
```

A validação foi informada como realizada por meio do `ausearch`.

### 4.2. Fail2Ban — servidor `svrpedro`

Configuração registrada em `/etc/fail2ban/jail.local`:

- `backend = systemd`
- Jail protegida: `sshd`
- `maxretry = 3`
- `bantime = 10m`

### 4.3. OpenSSH Server — cliente Windows

No equipamento `DESKTOP-3H9U7N4`, foi informado que:

- O serviço `sshd` está ativo.
- A porta `22/tcp` foi liberada no firewall do Windows pela regra `OpenSSH-Server-In-TCP`.
- O acesso remoto foi autenticado via terminal SSH.

## 5. Resumo dos resultados informados

| Área | Resultado registrado |
|---|---|
| MySQL | Banco `db_senac` e utilizador remoto `pedro` configurados |
| UFW | Porta 3306/tcp permitida para `10.24.86.0/24`, com `log-all` |
| Microsoft Defender | Proteção em tempo real e monitorização comportamental verificadas como ativas |
| EICAR | Arquivo de teste detectado pelo Microsoft Defender |
| AuditD | Regras de monitoramento de `/etc/passwd` e `/etc/group` criadas e verificadas |
| Fail2Ban | Jail `sshd` configurada com três tentativas e bloqueio de dez minutos |
| OpenSSH no Windows | Serviço ativo, regra de entrada TCP 22 e autenticação SSH testada |

## 6. Pontos de atenção para auditoria

- A configuração `bind-address = 0.0.0.0` faz o MySQL escutar em todas as interfaces IPv4; a exposição deve ser avaliada junto das regras efetivas do UFW e das permissões dos usuários.
- O texto recebido informa que o acesso remoto foi validado, mas não inclui saídas de comandos, capturas de tela ou logs anexos. Assim, este documento registra os resultados declarados, não uma reexecução independente dos testes.
- O escopo menciona Windows 10 e 11, mas somente um cliente Windows 10 foi identificado.
- Não foram incluídas senhas ou outros segredos neste documento.

---
**Origem:** informações de atividade fornecidas em 01/12/2026 para documentação da UC5.
