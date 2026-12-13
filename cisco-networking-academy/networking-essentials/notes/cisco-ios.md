# Cisco IOS

O Cisco IOS (Internetwork Operating System) é um sistema operacional utilizado em diversos dispositivos de rede da Cisco, como roteadores e switches.

A configuração e o gerenciamento desses dispositivos podem ser realizados por meio de uma CLI (Command-Line Interface).

## Modos de comando

### Modos EXEC

- **User EXEC (`>`):** permite executar comandos básicos de consulta e diagnóstico, com acesso limitado às funcionalidades do dispositivo.
- **Privileged EXEC (`#`):** permite executar comandos administrativos e acessar o modo de configuração global.

### Modos de configuração

- **Global Configuration (`(config)#`):** permite modificar configurações gerais do dispositivo.
- **Interface Configuration (`(config-if)#`):** permite configurar interfaces físicas ou lógicas.
- **Line Configuration (`(config-line)#`):** permite configurar linhas de acesso local ou remoto ao dispositivo.

## Comandos Cisco IOS

### Navegação entre modos

| Comando | Descrição |
| --- | --- |
| `enable` | Entra no modo Privileged EXEC. |
| `disable` | Retorna ao modo User EXEC. |
| `configure terminal` (`conf t`) | Entra no modo de configuração global. |
| `exit` | Retorna ao modo anterior na hierarquia de configuração ou encerra a sessão quando executado em um modo EXEC. |
| `end` | Retorna diretamente ao modo Privileged EXEC a partir de um modo de configuração. |

### Configuração de acesso

| Comando | Descrição |
| --- | --- |
| `line console 0` | Entra no modo de configuração da linha de console, utilizada para acesso local ao dispositivo. |
| `line vty 0 15` | Entra no modo de configuração das linhas VTY de 0 a 15, utilizadas para acesso remoto ao dispositivo por protocolos como SSH e Telnet. |

A quantidade de linhas VTY disponíveis pode variar de acordo com o dispositivo.

O SSH é preferível ao Telnet, pois utiliza criptografia para proteger a comunicação.

### Configuração de interfaces

| Comando | Descrição |
| --- | --- |
| `interface vlan 1` | Entra no modo de configuração da interface virtual (SVI) associada à VLAN 1, que pode ser utilizada para o gerenciamento do switch. |