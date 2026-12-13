# Roteamento

## Camada de Rede

### Operações da Camada de Rede

- Endereçamento: identificação lógica das interfaces de rede.
- Encapsulamento: adição do cabeçalho IP aos dados recebidos da camada de transporte.
- Roteamento: determinação do caminho para encaminhar os pacotes até o destino.
- Desencapsulamento: remoção do cabeçalho IP no dispositivo de destino.

## Conceitos de Roteamento

### Roteamento (Routing)

Processo de determinação dos caminhos utilizados para encaminhar pacotes até suas redes de destino.

### Tabela de Roteamento (Routing Table)

Tabela que contém informações sobre as redes de destino, os próximos saltos e as interfaces de saída.

Os roteadores consultam essa tabela para determinar por onde encaminhar os pacotes com base em seus endereços IP de destino.

### Gateway Padrão (Default Gateway)

Roteador utilizado por um host para encaminhar pacotes destinados a outras redes quando não existe uma rota mais específica para o destino.

### Hosts Remotos

Dispositivos que estão localizados fora da rede local e que normalmente podem ser alcançados por meio de roteadores.

## Resolução de Endereços

### ARP (Address Resolution Protocol)

Protocolo utilizado para descobrir o endereço MAC correspondente a um endereço IPv4 no enlace local.

O funcionamento do ARP ocorre da seguinte maneira:

1. O dispositivo consulta sua tabela ARP para verificar se já conhece o endereço MAC correspondente ao endereço IPv4.
2. Caso não conheça o endereço MAC, envia uma solicitação ARP (ARP Request) por broadcast.
3. O dispositivo que possui o endereço IPv4 solicitado responde, normalmente por unicast, informando seu endereço MAC (ARP Reply).
4. O dispositivo solicitante armazena a associação entre os endereços IPv4 e MAC em sua tabela ARP.

No IPv6, essa função é desempenhada pelo Neighbor Discovery Protocol (NDP).

### Tabela ARP

Tabela utilizada para armazenar associações entre endereços IPv4 e endereços MAC de dispositivos no enlace local.

Permite evitar novas solicitações ARP quando o endereço MAC correspondente já é conhecido.

## Encaminhamento de Dados

### Endereços IP e MAC

Durante a comunicação em uma rede Ethernet, são utilizados dois tipos de endereçamento:

- Pacote IP:
  - Endereço IP de origem.
  - Endereço IP de destino.
- Quadro Ethernet:
  - Endereço MAC de origem.
  - Endereço MAC de destino.

Os endereços IP identificam a origem e o destino da comunicação, enquanto os endereços MAC identificam as interfaces envolvidas na transmissão do quadro em cada enlace Ethernet.

### Comunicação na Mesma Rede

1. O dispositivo de origem verifica, por meio da máscara de sub-rede, se o endereço IPv4 de destino pertence à mesma rede.
2. Caso pertença, consulta sua tabela ARP para descobrir o endereço MAC do dispositivo de destino.
3. Se necessário, realiza uma solicitação ARP.
4. Encapsula o pacote IPv4 em um quadro Ethernet.
5. Envia o quadro diretamente ao dispositivo de destino, sem a necessidade de passar por um roteador.

Endereçamento utilizado:

- IP de origem: endereço IPv4 do dispositivo remetente.
- IP de destino: endereço IPv4 do dispositivo destinatário.
- MAC de origem: endereço MAC do dispositivo remetente.
- MAC de destino: endereço MAC do dispositivo destinatário.

### Comunicação entre Redes Diferentes

1. O dispositivo de origem verifica, por meio da máscara de sub-rede, se o endereço IPv4 de destino pertence a outra rede.
2. Identifica o próximo salto, normalmente o gateway padrão.
3. Consulta sua tabela ARP para descobrir o endereço MAC do gateway.
4. Se necessário, realiza uma solicitação ARP.
5. Encapsula o pacote IPv4 em um quadro Ethernet e o envia ao gateway.
6. O roteador recebe o quadro, remove o cabeçalho e o trailer Ethernet e consulta sua tabela de roteamento.
7. Identifica a interface de saída e o próximo salto ou o dispositivo de destino, caso esteja diretamente conectado à rede.
8. Se o próximo enlace for Ethernet, obtém o endereço MAC correspondente por meio da tabela ARP ou de uma nova solicitação ARP.
9. Encapsula o pacote em um novo quadro adequado ao enlace de saída e o encaminha.

Esse processo é repetido pelos roteadores ao longo do caminho até que o pacote alcance seu destino.

Em um roteamento convencional, sem tradução de endereços:

- Os endereços IP de origem e destino permanecem os mesmos.
- Os endereços MAC são substituídos a cada salto entre roteadores em enlaces Ethernet.
- O TTL é decrementado a cada roteador.

## Tradução de Endereços

### NAT (Network Address Translation)

Mecanismo utilizado para traduzir endereços IP durante o encaminhamento de pacotes entre redes.

Uma de suas principais aplicações é permitir que dispositivos com endereços IPv4 privados se comuniquem com a Internet utilizando endereços IPv4 públicos.

Na comunicação iniciada por um dispositivo de uma rede privada:

- Na saída, o endereço IPv4 privado de origem é traduzido para um endereço público.
- No retorno, o endereço IPv4 público de destino é traduzido para o endereço privado correspondente.