# Protocolos de Rede

## Camada de Transporte

### TCP (Transmission Control Protocol)

Protocolo orientado à conexão que oferece comunicação confiável entre aplicações.

Características:

- Estabelece uma conexão entre a origem e o destino antes da transmissão dos dados.
- Utiliza confirmações de recebimento.
- Retransmite dados perdidos.
- Utiliza números de sequência.
- Entrega os dados à aplicação na ordem correta.
- Realiza o controle de fluxo.

### Cabeçalho TCP

- Porta de origem (Source Port): identifica a porta utilizada pela aplicação de origem.
- Porta de destino (Destination Port): identifica a porta utilizada pela aplicação de destino.
- Número de sequência (Sequence Number): identifica a posição dos dados no fluxo de bytes.
- Número de confirmação (Acknowledgment Number): indica o próximo byte esperado.
- Tamanho do cabeçalho (Data Offset): indica o comprimento do cabeçalho TCP.
- Reservado (Reserved): reservado para uso futuro.
- Bits de controle (Flags): indicam a finalidade e a função do segmento TCP.
- Tamanho da janela (Window Size): indica a quantidade de bytes que o receptor está preparado para aceitar.
- Checksum: utilizado para detectar erros durante a transmissão.
- Ponteiro urgente (Urgent Pointer): indica o limite dos dados urgentes quando a flag URG está ativada.
- Opções (Options): informações adicionais utilizadas conforme a necessidade da conexão.

### Flags TCP

Principais bits de controle:

- SYN (Synchronize): utilizado para estabelecer uma conexão e sincronizar os números de sequência.
- ACK (Acknowledgment): indica que o campo de confirmação é válido.
- FIN (Finish): indica que o dispositivo não possui mais dados para enviar.
- RST (Reset): utilizado para reiniciar ou interromper uma conexão.
- PSH (Push): solicita a entrega imediata dos dados à aplicação.
- URG (Urgent): indica que o campo Urgent Pointer é válido.

### Estabelecimento de Conexão TCP

A conexão TCP é estabelecida por meio de um processo denominado Three-Way Handshake.

1. SYN: o cliente solicita o estabelecimento da conexão.
2. SYN-ACK: o servidor confirma a solicitação e envia seu próprio SYN.
3. ACK: o cliente confirma a resposta do servidor.

Esse processo permite verificar a disponibilidade do serviço de destino e sincronizar os números de sequência utilizados na comunicação.

### Encerramento da Conexão TCP

Tanto o cliente quanto o servidor podem iniciar o encerramento da conexão.

Processo convencional:

1. FIN: um dispositivo informa que não possui mais dados para enviar.
2. ACK: o outro dispositivo confirma o recebimento da solicitação.
3. FIN: o outro dispositivo informa que também não possui mais dados para enviar.
4. ACK: o primeiro dispositivo confirma o recebimento da solicitação.

As mensagens FIN e ACK podem ser combinadas em determinadas situações.

### UDP (User Datagram Protocol)

Protocolo não orientado à conexão que oferece comunicação com baixa sobrecarga.

Características:

- Não exige o estabelecimento prévio de uma conexão.
- Não utiliza confirmações de recebimento.
- Não realiza retransmissões automáticas.
- Não garante a entrega dos dados.
- Não garante a ordem de entrega.
- Possui um cabeçalho menor que o TCP.

É utilizado frequentemente em aplicações de comunicação em tempo real.

Caso a confiabilidade seja necessária, ela deve ser implementada pela aplicação ou por um protocolo de nível superior.

### Cabeçalho UDP

- Porta de origem (Source Port): identifica a porta utilizada pela aplicação de origem.
- Porta de destino (Destination Port): identifica a porta utilizada pela aplicação de destino.
- Comprimento (Length): indica o comprimento total do datagrama UDP, incluindo o cabeçalho e os dados.
- Checksum: utilizado para detectar erros durante a transmissão.

## Portas e Sockets

### Portas

Identificadores numéricos utilizados pelos protocolos da camada de transporte para distinguir aplicações e serviços em um dispositivo.

Classificação:

- Portas bem conhecidas (Well-Known Ports): 0 a 1023, utilizadas por serviços padronizados. A porta 0 é reservada.
- Portas registradas (Registered Ports): 1024 a 49151, utilizadas por serviços e aplicações específicas.
- Portas dinâmicas ou privadas (Dynamic or Private Ports): 49152 a 65535, não atribuídas pela IANA a serviços específicos e frequentemente utilizadas para conexões temporárias.

O sistema operacional pode atribuir automaticamente portas temporárias (ephemeral ports) às aplicações, utilizando intervalos que variam conforme sua configuração.

### Portas de Serviços Comuns

| Protocolo | Transporte | Porta | Finalidade |
| --- | --- | --- | --- |
| FTP | TCP | 21 | Controle da transferência de arquivos |
| SSH | TCP | 22 | Acesso remoto seguro |
| SMTP | TCP | 25 | Envio de e-mails entre servidores |
| DNS | TCP/UDP | 53 | Resolução de nomes de domínio |
| DHCPv4 | UDP | 67 | Servidor DHCP |
| DHCPv4 | UDP | 68 | Cliente DHCP |
| HTTP | TCP | 80 | Comunicação web |
| HTTPS | TCP | 443 | Comunicação web segura |
| HTTPS (HTTP/3) | UDP | 443 | Comunicação web segura utilizando QUIC |

### Socket

No contexto da comunicação TCP/IP, um endpoint de transporte pode ser identificado pela combinação de um endereço IP, um número de porta e o protocolo de transporte.

Uma conexão TCP é identificada pela combinação dos endereços IP e das portas de origem e destino.

## Camada de Aplicação

### Software Cliente

Aplicações utilizadas para solicitar serviços ou recursos de servidores.

Exemplos:

- Navegadores web.
- Clientes de e-mail, como o Microsoft Outlook.

### URI (Uniform Resource Identifier)

Sequência de caracteres utilizada para identificar um recurso.

- URL (Uniform Resource Locator): identifica um recurso e fornece um meio de localizá-lo ou acessá-lo.
- URN (Uniform Resource Name): identifica um recurso por meio de um nome dentro de um espaço de nomes, sem necessariamente indicar sua localização.

### DNS (Domain Name System)

Sistema responsável pela resolução de nomes de domínio e pelo armazenamento de outras informações relacionadas aos domínios.

Uma de suas principais funções é associar nomes de domínio aos respectivos endereços IP.

### TLD (Top-Level Domain)

Domínio de nível superior, localizado na parte final de um nome de domínio.

Exemplos:

- .com
- .org
- .net

### HTTP (Hypertext Transfer Protocol)

Protocolo da camada de aplicação utilizado para a comunicação entre clientes e servidores web.

### HTTPS (Hypertext Transfer Protocol Secure)

Comunicação HTTP protegida por mecanismos de segurança criptográfica, proporcionando confidencialidade, integridade e autenticação do servidor.

### HTML (Hypertext Markup Language)

Linguagem de marcação utilizada para estruturar o conteúdo de páginas web.

Diferentemente do HTTP, o HTML não é um protocolo de comunicação.

### Comunicação entre Cliente e Servidor Web

Em um acesso HTTPS convencional utilizando TCP:

1. O cliente identifica o nome de domínio presente na URL.
2. Caso necessário, realiza uma consulta DNS para descobrir o endereço IP correspondente.
3. Estabelece uma conexão TCP com o servidor.
4. Estabelece uma sessão segura utilizando TLS.
5. Envia uma requisição HTTP.
6. O servidor processa a requisição e envia uma resposta HTTP.

O HTTP/3 utiliza QUIC sobre UDP em vez de TCP.