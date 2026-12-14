# Endereçamento IP

## Internet Protocol (IP)

### Características do IP

- Sem conexão (Connectionless): não estabelece uma conexão com o destino antes do envio dos pacotes.
- Melhor esforço (Best Effort): não garante a entrega dos pacotes ao destino.
- Independente da mídia (Media Independent): opera independentemente do meio físico utilizado para transportar os dados, como cobre, fibra óptica ou comunicação sem fio.

## IPv4

### Endereço IPv4

Endereço lógico de 32 bits utilizado para identificar uma interface de rede.

É dividido em duas partes:

- Parte de rede: identifica a rede à qual a interface pertence.
- Parte de host: identifica a interface dentro da rede.

A quantidade de bits de cada parte é determinada pela máscara de sub-rede.

### Máscara de Sub-rede

Utilizada para identificar quais bits de um endereço IPv4 correspondem à rede e quais correspondem ao host.

Por exemplo, a máscara 255.255.255.0 pode ser representada pela notação /24, indicando que os primeiros 24 bits correspondem à parte de rede e os 8 bits restantes à parte de host.

### Determinação do Endereço de Rede

O endereço de rede é determinado por meio da operação lógica AND, realizada bit a bit entre o endereço IPv4 e a máscara de sub-rede.

### Tipos de Comunicação IPv4

- Unicast: comunicação de um dispositivo para um único destino.
- Broadcast: comunicação de um dispositivo para todos os dispositivos de uma rede.
  - Direcionado: destinado a todos os hosts de uma rede específica.
  - Limitado: utiliza o endereço 255.255.255.255 e está restrito à rede local.
- Multicast: comunicação de um dispositivo para um grupo específico de dispositivos.

Por padrão, os roteadores não encaminham broadcasts direcionados. Broadcasts limitados não são encaminhados para outras redes.

O IPv4 reserva o intervalo de endereços de 224.0.0.0 a 239.255.255.255 para multicast.

Cada grupo multicast é identificado por um endereço multicast de destino, ao qual os hosts interessados podem se associar.

### Endereços IPv4 Públicos e Privados

- Públicos: endereços destinados ao roteamento na Internet.
- Privados: endereços utilizados em redes internas que não são diretamente roteáveis na Internet pública.

Intervalos de endereços privados:

- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

### Cabeçalho do Pacote IPv4

Principais campos:

- Versão (Version): identifica a versão do protocolo, cujo valor é 4.
- Serviços Diferenciados (Differentiated Services - DS): campo de 8 bits utilizado para indicar o tratamento do tráfego e sinalizar congestionamento.
- Tempo de Vida (Time to Live - TTL): campo de 8 bits que limita a permanência de um pacote na rede. Seu valor é decrementado a cada roteador pelo qual o pacote passa. Ao atingir zero, o pacote é descartado e normalmente é enviada uma mensagem ICMP Time Exceeded à origem.
- Protocolo (Protocol): identifica o protocolo encapsulado no pacote IPv4.
- Checksum do Cabeçalho (Header Checksum): utilizado para detectar erros no cabeçalho IPv4.
- Endereço IPv4 de origem (Source Address).
- Endereço IPv4 de destino (Destination Address).

### Atribuição de Endereços IPv4

- Estática: o administrador configura manualmente as informações de rede do dispositivo.
  - Endereço IPv4.
  - Máscara de sub-rede.
  - Gateway padrão.
  - Servidor DNS.
- Dinâmica: as informações de rede são obtidas automaticamente, normalmente por meio do DHCP.

### DHCPv4 (Dynamic Host Configuration Protocol)

Protocolo utilizado para atribuir automaticamente endereços IPv4 e outras informações de configuração de rede aos dispositivos.

Inicialmente, o cliente pode enviar uma mensagem de broadcast para localizar servidores DHCP disponíveis.

O processo normal de atribuição de endereço é conhecido como DORA:

1. DHCP Discover: o cliente procura servidores DHCP disponíveis.
2. DHCP Offer: o servidor oferece um endereço IPv4 e outras informações de configuração.
3. DHCP Request: o cliente solicita o endereço oferecido pelo servidor selecionado, informando aos demais servidores sobre sua escolha.
4. DHCP ACK (Acknowledgment): o servidor confirma a atribuição do endereço e das informações de configuração.

DHCP NAK (Negative Acknowledgment): mensagem enviada pelo servidor para informar que a solicitação do cliente não pode ser atendida.

## IPv6

### Endereço IPv6

Endereço lógico de 128 bits, representado em hexadecimal e dividido em oito grupos de 16 bits, denominados hextetos.

Cada hexteto é representado por até quatro dígitos hexadecimais, e os grupos são separados por dois-pontos.

Cada dígito hexadecimal representa 4 bits.

### Regras de Formatação IPv6

- Os zeros à esquerda de cada hexteto podem ser omitidos.
- Uma sequência contínua de hextetos iguais a zero pode ser substituída por dois-pontos duplos (::).
  - Essa substituição pode ser realizada somente uma vez no endereço.
  - Recomenda-se comprimir a maior sequência de hextetos iguais a zero.
  - Caso existam duas sequências de mesmo comprimento, recomenda-se comprimir a primeira.
  - Um único hexteto igual a zero não deve ser comprimido utilizando dois-pontos duplos na representação padronizada.
- Letras maiúsculas e minúsculas são aceitas, mas recomenda-se utilizar letras minúsculas.

### Comprimento do Prefixo IPv6

O comprimento do prefixo indica a quantidade de bits que identificam a rede.

Em redes LAN, normalmente utiliza-se o prefixo /64:

- Primeiros 64 bits: identificam a rede.
- Últimos 64 bits: identificam a interface.

### Tipos de Endereços IPv6

- Unicast: identifica uma única interface.
  - Global Unicast Address (GUA): endereço destinado ao roteamento global, semelhante ao endereço IPv4 público.
    - Uma estrutura comum de um GUA é composta por:
      - Prefixo global de roteamento (48 bits).
      - Identificador da sub-rede (16 bits).
      - Identificador da interface (64 bits).
    - Essa divisão pode variar de acordo com o prefixo atribuído à organização.
  - Link-Local Address (LLA): utilizado para a comunicação entre dispositivos conectados ao mesmo enlace local.
    - Pode ser configurado automaticamente, sem a necessidade de um servidor DHCP.
    - Pertence ao intervalo fe80::/10.
    - Precisa ser único apenas dentro do mesmo enlace local.
    - Não é encaminhado por roteadores para outros enlaces.

- Multicast: utilizado para enviar um pacote a um grupo de interfaces.
  - Os endereços multicast utilizam o prefixo ff00::/8.
  - Multicast bem conhecido (Well-Known Multicast):
    - ff02::1: grupo de todos os nós do enlace local.
    - ff02::2: grupo de todos os roteadores do enlace local.
  - Multicast de nó solicitado (Solicited-Node Multicast): utilizado na descoberta de vizinhos e na detecção de endereços duplicados.

- Anycast: endereço atribuído a múltiplas interfaces. Os pacotes são encaminhados para uma delas, considerada a mais próxima de acordo com os critérios de roteamento.

O IPv6 não utiliza endereços de broadcast.

### Cabeçalho do Pacote IPv6

- Versão (Version): identifica a versão do protocolo, cujo valor é 6.
- Classe de Tráfego (Traffic Class): campo de 8 bits utilizado para indicar o tratamento do tráfego e sinalizar congestionamento.
- Rótulo de Fluxo (Flow Label): campo de 20 bits utilizado para identificar pacotes pertencentes a um mesmo fluxo.
- Comprimento da Carga Útil (Payload Length): campo de 16 bits que indica o tamanho dos dados após o cabeçalho IPv6 principal, incluindo eventuais cabeçalhos de extensão.
- Próximo Cabeçalho (Next Header): campo de 8 bits que identifica o próximo cabeçalho ou protocolo encapsulado.
- Limite de Saltos (Hop Limit): campo de 8 bits que desempenha uma função semelhante à do TTL no IPv4.
- Endereço IPv6 de origem (Source Address).
- Endereço IPv6 de destino (Destination Address).

## Configuração de Endereços IPv6

### Stateful e Stateless

- Stateful (Com Estado): mantém informações sobre as atribuições de endereços realizadas para os clientes.
- Stateless (Sem Estado): não mantém registros de atribuição individual de endereços aos clientes.

### Mensagens RS e RA

- RS (Router Solicitation): mensagem enviada por um host para solicitar informações aos roteadores presentes no enlace local.

- RA (Router Advertisement): mensagem enviada periodicamente por um roteador ou em resposta a uma mensagem RS.

Uma mensagem RA pode conter:

- Endereço IPv6 Link-Local do roteador de origem.
- Prefixo de rede utilizado para a configuração dos endereços IPv6.
- Informações sobre o método de configuração de endereços.
- Informações sobre servidores DNS, quando configuradas.
- Tempo de validade do roteador como gateway padrão.

As mensagens RA podem ser enviadas ao endereço multicast ff02::1, que representa todos os nós do enlace local, ou diretamente ao dispositivo solicitante.

### Métodos de Configuração IPv6

- SLAAC (Stateless Address Autoconfiguration): o dispositivo configura seu próprio endereço IPv6 utilizando as informações recebidas por meio das mensagens RA, sem depender de um servidor DHCPv6 para atribuir o endereço.
  - O identificador da interface pode ser gerado pelo processo Modified EUI-64 ou por outros métodos de geração de identificadores.
  - No Modified EUI-64, o endereço MAC de 48 bits é dividido em duas partes de 24 bits. O valor FFFE é inserido entre elas, e o sétimo bit do primeiro byte, contado a partir do bit mais significativo, é invertido.
  - O DAD (Duplicate Address Detection) verifica se o endereço já está sendo utilizado no enlace local.

- SLAAC com DHCPv6 Stateless: o dispositivo configura seu próprio endereço IPv6 por meio do SLAAC e utiliza o servidor DHCPv6 para obter informações adicionais, como os servidores DNS e o nome de domínio.

- DHCPv6 Stateful: o dispositivo obtém seu endereço IPv6 e outras informações de configuração por meio de um servidor DHCPv6 que mantém registros das atribuições realizadas.

Nos três métodos, o gateway padrão é normalmente identificado por meio das mensagens RA.

### DHCPv6

No processo convencional de atribuição de endereços com DHCPv6 Stateful:

1. Solicit: o cliente procura servidores DHCPv6 disponíveis.
2. Advertise: o servidor informa sua disponibilidade.
3. Request: o cliente solicita um endereço e as informações de configuração ao servidor selecionado.
4. Reply: o servidor responde com o resultado da solicitação.

No DHCPv6 Stateless:

1. Information-request: o cliente solicita informações adicionais de configuração.
2. Reply: o servidor fornece as informações solicitadas.

### Neighbor Discovery Protocol (NDP)

Protocolo baseado no ICMPv6 utilizado para a descoberta de vizinhos e roteadores, resolução de endereços e outras operações no enlace local.

No IPv6, o NDP realiza a função de resolução de endereços desempenhada pelo ARP no IPv4.

Para descobrir o endereço MAC correspondente a um endereço IPv6 no enlace local, são utilizadas duas mensagens:

- NS (Neighbor Solicitation): solicita informações sobre o dispositivo de destino.
- NA (Neighbor Advertisement): fornece as informações solicitadas, podendo incluir o endereço MAC do dispositivo.

## Coexistência entre IPv4 e IPv6

- Pilha Dupla (Dual Stack): permite a utilização simultânea dos protocolos IPv4 e IPv6.
- Tunelamento (Tunneling): permite transportar pacotes IPv6 encapsulados em pacotes IPv4 através de uma infraestrutura IPv4.
- Tradução (Translation): permite a comunicação entre redes ou dispositivos que utilizam versões diferentes do protocolo IP por meio da tradução de pacotes.