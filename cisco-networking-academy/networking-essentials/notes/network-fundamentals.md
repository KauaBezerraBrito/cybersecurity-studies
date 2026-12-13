# Fundamentos de Redes

## Conceitos Fundamentais

### Internet

Conjunto mundial de redes interconectadas que cooperam entre si para trocar informações utilizando padrões comuns.

### Redes Locais

SOHO (Small Office/Home Office) - Pequenos escritórios ou escritórios domésticos.

### LAN e Intranet

- LAN (Local Area Network): rede que conecta dispositivos em uma área geográfica limitada.
- Intranet: rede privada que pertence a uma organização e foi projetada para ser acessada somente por membros da organização, funcionários ou terceiros autorizados.

### Tipos de Rede

- PAN: rede de área pessoal.
- LAN: rede de área local.
- VLAN: rede local virtual.
- WLAN: rede local sem fio.
- WMN: rede de malha sem fio.
- CAN: rede de área de campus.
- MAN: rede de área metropolitana.
- WAN: rede de longa distância.
- VPN: rede privada virtual.

## Componentes de Rede

### Host

Dispositivo final conectado a uma rede que participa diretamente da comunicação.

### Clientes e Servidores

Um host pode atuar como cliente (solicita informações), servidor (fornece informações) ou ambos, dependendo dos softwares instalados.

Em uma rede ponto a ponto (P2P), os dispositivos podem atuar como clientes e servidores, compartilhando recursos entre si sem depender de um servidor central dedicado.

Uma das desvantagens de uma rede P2P é que o desempenho de um host pode ser reduzido caso ele esteja atuando como cliente e servidor simultaneamente.

Aplicações P2P podem utilizar interfaces de usuário e serviços executados em segundo plano.

Tipos de servidores:

- Web
- Arquivos
- E-mail

### Infraestrutura de Rede

Plataforma que suporta a rede, fornecendo um canal estável e confiável para a comunicação.

A infraestrutura de rede contém três categorias de componentes:

- Dispositivos finais: formam a interface entre os usuários e a rede de comunicação.
- Dispositivos intermediários.
- Meios físicos de rede.

### ISP (Internet Service Provider)

Provedor de serviços de Internet que fornece a conexão entre a rede doméstica e a Internet.

Os ISPs interconectam-se para formar uma infraestrutura de comunicação que conecta usuários em todo o mundo.

## Representação de Dados

### Tipos de Dados

- Voluntários: dados que a pessoa concorda em fornecer.
- Inferidos: dados obtidos por meio de análises estatísticas ou algoritmos.
- Observados: dados gerados pela atividade da pessoa.

### Bit

Abreviação de dígito binário, que representa a menor unidade de informação.

Os bits devem ser convertidos em sinais que possam ser transmitidos pelo meio físico da rede até o destino.

### ASCII (American Standard Code for Information Interchange)

O ASCII utiliza 7 bits para representar 128 caracteres diferentes, normalmente armazenados em um byte de 8 bits.

### Decimal para Binário

Para representar um número decimal entre 0 e 255 em 8 bits, verifica-se, em ordem decrescente, quais potências de 2 cabem no valor restante, subtraindo-as sucessivamente.

### Decimal para Hexadecimal

Para números representados em 8 bits:

1. Converter o número decimal para binário.
2. Dividir os 8 bits em dois grupos de 4 bits.
3. Identificar o valor hexadecimal correspondente a cada grupo.

## Topologias de Rede

### Topologia Física e Lógica

Topologia é a organização dos dispositivos de rede e das interconexões entre eles.

- Topologia física: identifica as conexões físicas e como os dispositivos finais e intermediários estão interconectados.
- Topologia lógica: refere-se à maneira como os dados são transmitidos entre os dispositivos da rede.

### Topologias WAN

- Ponto a ponto (Point-to-Point): ligação direta entre dois pontos finais.
- Hub and Spoke: topologia em estrela na qual um site central interconecta sites de filiais por meio de links ponto a ponto. As filiais comunicam-se entre si por meio do site central.
- Malha (Mesh):
  - Completa (Full Mesh): todos os dispositivos estão diretamente interconectados.
  - Parcial (Partial Mesh): existem múltiplas conexões entre os dispositivos, mas nem todos estão diretamente conectados entre si.

### Topologias LAN

- Estrela (Star).
- Estrela estendida (Extended Star).
- Barramento (Bus).
- Anel (Ring): os dispositivos são conectados aos seus vizinhos, formando um anel.