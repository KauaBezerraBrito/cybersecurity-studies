# Modelos de Rede

## Protocolos de Rede

### Características dos Protocolos

- Formato da mensagem: estrutura utilizada para organizar as informações.
- Tamanho da mensagem: limites estabelecidos para o tamanho das mensagens.
- Temporização: controle do fluxo de dados, do acesso ao meio e do tempo de resposta.
- Codificação: transformação das informações em um formato adequado para a transmissão.
- Encapsulamento: adição de informações de controle aos dados, como endereços de origem e destino.
- Opções de entrega da mensagem: unicast, broadcast e multicast, conforme o protocolo utilizado.

## Modelos de Comunicação

### Modelos de Protocolo e Modelos de Referência

- Modelo de protocolo: descreve a estrutura e o funcionamento de um conjunto específico de protocolos.
- Modelo de referência: descreve as funções que devem ser realizadas em cada camada, sem especificar exatamente como devem ser implementadas.

### Modelo de Referência OSI

O modelo OSI (Open Systems Interconnection) é dividido em sete camadas:

- 7 - Aplicação (Application)
- 6 - Apresentação (Presentation)
- 5 - Sessão (Session)
- 4 - Transporte (Transport)
- 3 - Rede (Network)
- 2 - Enlace de Dados (Data Link)
- 1 - Física (Physical)

### Modelo TCP/IP

O modelo TCP/IP é dividido em quatro camadas:

- Aplicação: fornece serviços de comunicação às aplicações, incluindo a representação dos dados e o controle do diálogo.
- Transporte: permite a comunicação entre aplicações de origem e destino.
- Internet: realiza o endereçamento lógico e permite o encaminhamento de pacotes entre diferentes redes.
- Acesso à Rede: controla o acesso ao meio físico e a transmissão dos dados na rede local.

## Encapsulamento de Dados

### Encapsulamento

Processo no qual são adicionadas informações de controle aos dados à medida que eles passam pelas camadas do modelo de comunicação.

Essas informações podem ser adicionadas por meio de cabeçalhos (headers) e, dependendo do protocolo, de informações ao final dos dados (trailers).

### Unidades de Dados

As unidades de dados de protocolo (PDU - Protocol Data Unit) recebem diferentes denominações de acordo com as camadas do modelo OSI:

- Camadas 7, 6 e 5: Dados (Data).
- Camada 4: Segmento (Segment), no TCP, ou datagrama (Datagram), no UDP.
- Camada 3: Pacote (Packet).
- Camada 2: Quadro (Frame).
- Camada 1: Bits.