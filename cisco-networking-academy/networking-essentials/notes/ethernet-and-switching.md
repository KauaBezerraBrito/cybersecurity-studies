# Ethernet e Switching

## Ethernet

Conjunto de padrões de comunicação que atua nas camadas física e de enlace de dados do modelo OSI.

### Subcamadas da Camada de Enlace de Dados

- LLC (Logical Link Control): permite a comunicação com os protocolos das camadas superiores.
- MAC (Media Access Control): controla o acesso ao meio de transmissão e o endereçamento físico.

### Quadro Ethernet (Ethernet Frame)

- Preâmbulo (7 bytes): permite a sincronização dos dispositivos.
- SFD (Start Frame Delimiter - 1 byte): indica o início do quadro Ethernet.
- Endereço MAC de destino (6 bytes).
- Endereço MAC de origem (6 bytes).
- Tipo/Comprimento (2 bytes): identifica o protocolo encapsulado ou o comprimento dos dados.
- Dados e preenchimento (46 a 1500 bytes).
- FCS (Frame Check Sequence - 4 bytes): permite a detecção de erros por meio do CRC.

O tamanho de um quadro Ethernet convencional, sem tag VLAN, varia de 64 a 1518 bytes, desconsiderando o preâmbulo e o SFD.

## Endereçamento MAC

### Endereço MAC

Endereço de 48 bits (6 bytes), geralmente representado em notação hexadecimal.

Na estrutura tradicional de um endereço MAC administrado universalmente:

- Primeiros 3 bytes: identificam a organização responsável pela atribuição do endereço (OUI - Organizationally Unique Identifier).
- Últimos 3 bytes: identificam uma interface dentro do conjunto de endereços atribuído à organização.

Também existem endereços MAC administrados localmente.

### Endereço MAC de Broadcast

Endereço de 48 bits com todos os bits iguais a 1, utilizado para enviar quadros a todos os dispositivos de um mesmo domínio de broadcast.

Representações em hexadecimal:

- FF:FF:FF:FF:FF:FF
- FFFF.FFFF.FFFF

## Switching

### Tabela de Endereços MAC

O switch utiliza a tabela de endereços MAC para associar endereços MAC às suas respectivas portas e VLANs.

O processo de aprendizado e encaminhamento funciona da seguinte maneira:

1. O switch recebe um quadro Ethernet.
2. Verifica o endereço MAC de origem e registra ou atualiza sua associação com a porta de entrada.
3. Consulta o endereço MAC de destino na tabela.
4. Caso conheça o destino, encaminha o quadro pela porta correspondente, desde que seja diferente da porta de entrada.
5. Caso desconheça o destino, encaminha o quadro pelas demais portas habilitadas para encaminhamento da mesma VLAN (flooding).
6. Quando o destinatário responde, o switch também aprende seu endereço MAC.

### Métodos de Encaminhamento de Quadros

- Store-and-Forward (Armazenar e Encaminhar): o switch recebe o quadro completo e calcula o CRC para verificar sua integridade. Caso não sejam detectados erros, o quadro é encaminhado.
- Cut-Through (Corte Direto): o switch inicia o encaminhamento antes de receber o quadro completo.
  - Fast-Forward (Avanço Rápido): inicia o encaminhamento após identificar o endereço MAC de destino e determinar a porta de saída, proporcionando menor latência.
  - Fragment-Free (Livre de Fragmentos): recebe os primeiros 64 bytes do quadro antes de iniciar o encaminhamento, evitando o encaminhamento de fragmentos curtos resultantes de colisões.

O método Cut-Through pode encaminhar quadros com erros, pois a transmissão começa antes da verificação completa do FCS.

### Buffer de Memória

O buffer permite que o switch armazene temporariamente quadros quando a porta de destino está ocupada ou congestionada.

Tipos de armazenamento:

- Memória por porta: cada porta possui uma área de memória destinada ao armazenamento de quadros.
- Memória compartilhada: as portas compartilham uma área de memória para o armazenamento de quadros.

## Domínios de Broadcast

### Domínio de Broadcast

Conjunto de dispositivos que podem receber quadros de broadcast uns dos outros na camada de enlace de dados.

### Contenção de Broadcast

Os roteadores são utilizados para separar domínios de broadcast, pois não encaminham quadros Ethernet de broadcast entre redes.

As VLANs também permitem dividir uma rede comutada em diferentes domínios de broadcast.

## Configurações de Interface

### Velocidade e Duplex

A negociação automática (Auto-Negotiation) permite que dois dispositivos negociem automaticamente a velocidade e o modo de comunicação duplex da conexão Ethernet.

Quando suportada e habilitada em ambos os dispositivos, a negociação seleciona a melhor combinação de velocidade e duplex compatível entre eles.