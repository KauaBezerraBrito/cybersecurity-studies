# Camada Física

## Transmissão de Dados

### Sinais

Os dados são representados por sinais que podem ser transmitidos de um dispositivo para outro por meio de uma rede.

- Sinais elétricos.
- Sinais ópticos.
- Ondas eletromagnéticas.

## Desempenho da Rede

### Largura de Banda (Bandwidth)

Capacidade máxima de transmissão de dados de um meio de comunicação, geralmente medida em bits por segundo (bps).

### Taxa de Transferência (Throughput)

Quantidade de dados efetivamente transmitidos em um determinado período, geralmente medida em bits por segundo (bps).

Diversos fatores influenciam a taxa de transferência:

- Quantidade de dados transmitidos pela rede.
- Tipos de dados transmitidos.
- Congestionamento da rede.
- Latência entre a origem e o destino.

### Goodput

Taxa de transferência dos dados úteis recebidos pela aplicação, desconsiderando informações de controle, cabeçalhos e dados retransmitidos.

### Latência (Latency)

Tempo necessário para que os dados sejam transmitidos da origem ao destino, considerando os atrasos de propagação, transmissão, processamento e espera em filas.

## Meios de Transmissão

### Tipos de Mídia

- Fios metálicos: transmissão por sinais elétricos.
- Fibras de vidro ou plástico: transmissão por sinais ópticos.
- Meio sem fio: transmissão por ondas eletromagnéticas.

### Cabeamento de Cobre

Características:

- Baixo custo.
- Facilidade de instalação.
- Boa condutividade elétrica.
- Limitações relacionadas à distância e à interferência eletromagnética.

A atenuação do sinal corresponde à redução de sua intensidade durante a propagação pelo meio de transmissão.

Tipos de cabos:

- Par trançado não blindado (UTP - Unshielded Twisted Pair): o trançamento dos fios reduz os efeitos da interferência eletromagnética.
- Par trançado blindado (STP - Shielded Twisted Pair): possui blindagem adicional para reduzir interferências.
- Cabo coaxial.

### Cabeamento de Fibra Óptica

Características:

- Menor atenuação em longas distâncias.
- Imunidade à interferência eletromagnética.

Tipos de fibra óptica:

- Monomodo (Single-mode): geralmente identificada pela cor amarela.
- Multimodo (Multimode): pode ser identificada pela cor laranja, entre outras cores, dependendo do tipo de fibra.

A cor do cabo não é suficiente para garantir a identificação do tipo de fibra. É necessário verificar suas especificações.

## Modos de Comunicação

### Half Duplex

Ambos os dispositivos podem transmitir e receber dados pelo meio físico, mas não simultaneamente.

### Full Duplex

Ambos os dispositivos podem transmitir e receber dados simultaneamente.

## Acesso ao Meio

O controle de acesso ao meio é uma função da camada de enlace de dados relacionada à utilização dos meios de transmissão.

### Rede Multiacesso

Rede na qual dois ou mais dispositivos podem compartilhar um mesmo meio de comunicação.

### Métodos de Acesso ao Meio

- Acesso baseado em contenção: os dispositivos competem pelo acesso ao meio de transmissão. Dependendo da tecnologia utilizada, transmissões simultâneas podem ocasionar colisões.
- Acesso controlado: o acesso ao meio é coordenado, permitindo que cada dispositivo transmita em um momento determinado.