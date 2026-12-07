# Relatório técnico — Infraestrutura Web e Segurança (UC5)

**Servidor:** `svrpedro`  
**Sistema operacional:** Ubuntu Server 26.04.1 LTS  
**IPv4:** `10.24.86.225`  
**Administrador informado:** Pedro Henrique da Silva Rodrigues  
**Data:** não informada no documento de origem

## 1. Infraestrutura base — pilha LAMP

- **Apache2:** instalado, ativo e configurado para servir diretórios estáticos e aplicações dinâmicas a partir de `/var/www/html/`.
- **MySQL:** instalado e ativo, com bancos de dados e usuários separados por aplicação (`wordpress` e `newsite`).
- **Permissões e arquivos:** propriedade ajustada para `www-data:www-data`; permissões informadas como `2775` para diretórios e `2664` para arquivos.
- **WordPress:** diretiva `FS_METHOD 'direct'` configurada nos arquivos `wp-config.php`, conforme o relatório, para permitir instalação e atualização de temas e plugins sem servidor FTP.

## 2. Aplicações publicadas

| Aplicação | Diretório | URL | Banco de dados e detalhes informados |
|---|---|---|---|
| Portal estático personalizado | `/var/www/html/pedro/` | http://10.24.86.225/pedro/ | Página responsiva em HTML5, CSS3 e JavaScript, com status dos serviços e atalhos do laboratório |
| WordPress principal | `/var/www/html/wp/` | http://10.24.86.225/wp/ | Banco `wordpress`; tema Astra; dois artigos publicados com imagens; menu personalizado e ícones sociais |
| WordPress secundário | `/var/www/html/site/` | http://10.24.86.225/site/ | Banco `newsite`; usuário administrativo `super`; tema Astra ativo |

## 3. Segurança e proteção contra força bruta

### Camada de aplicação

- Plugin **Wordfence** instalado e ativado no WordPress principal.
- O relatório atribui ao plugin funções de firewall de aplicação web (WAF) e monitoramento de integridade.

### Camada do sistema operacional

- Plugin **WP fail2ban** instalado e ativado no WordPress.
- Configuração informada no `wp-config.php`: `WP_FAIL2BAN_AUTH_LOG` apontando para `LOG_AUTH` (`/var/log/auth.log`).
- Arquivo de configuração do Fail2Ban: `/etc/fail2ban/jail.d/wordpress.conf`.
- Parâmetros informados:
  - `backend = auto`
  - `maxretry = 3`
  - `findtime = 10m`
  - `bantime = 10m`
- Três jails informadas como ativas: `sshd`, `wordpress-hard` e `wordpress-soft`.

### Teste e recuperação

- Foi relatada uma simulação de tentativas inválidas de autenticação na rota `wp-login.php`, originada do cliente `10.24.86.22`.
- Segundo o registro, o bloqueio automático pelo firewall ocorreu após três tentativas inválidas.
- O desbloqueio manual foi testado pelo console local da VM e pelo terminal SSH, usando:

```bash
fail2ban-client set wordpress-soft unbanip 10.24.86.22
```

## 4. Comandos de auditoria e verificação

Os comandos abaixo foram fornecidos no relatório como verificações para a apresentação:

```bash
# Verificar estado ativo dos serviços principais
systemctl is-active apache2 mysql fail2ban

# Verificar jails ativas e bloqueios no Fail2Ban
fail2ban-client status
fail2ban-client status wordpress-soft

# Verificar registros de autenticação monitorados
tail -n 10 /var/log/auth.log
```

## 5. Observações de auditoria

- Este documento registra as configurações e os resultados declarados no relatório recebido; não representa uma validação independente do servidor.
- O documento de origem não informa a data da implementação.
- A configuração `FS_METHOD 'direct'` e as permissões de escrita descritas devem ser avaliadas em conjunto com a política de segurança e a necessidade operacional do WordPress.
- O relatório não inclui saídas dos comandos, capturas de tela ou logs anexados que permitam confirmar independentemente o estado dos serviços, jails e bloqueios.
- O endereço de origem do teste de força bruta foi registrado como `10.24.86.22`; não foi associado a um hostname no documento de origem.
