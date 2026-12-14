# Arquitetura de Redes

## Características da Arquitetura de Redes

### Tolerância a Falhas (Fault Tolerance)

Capacidade de uma rede continuar operando diante de falhas em determinados componentes de sua infraestrutura.

- Redundância: utilização de componentes ou caminhos alternativos para reduzir o impacto de possíveis falhas.

### Escalabilidade (Scalability)

Capacidade de uma rede expandir sua infraestrutura para atender novos usuários, dispositivos e aplicações, mantendo níveis adequados de desempenho.

### Qualidade de Serviço (QoS - Quality of Service)

Conjunto de mecanismos utilizados para classificar, priorizar e gerenciar o tráfego de rede.

Permite oferecer tratamento preferencial a aplicações sensíveis a atrasos, como chamadas de voz e transmissões de vídeo em tempo real.

### Segurança (Security)

Proteção da infraestrutura de rede e das informações transmitidas e armazenadas, buscando preservar sua confidencialidade, integridade e disponibilidade.

## Modelo Hierárquico de Rede (Hierarchical Network Design)

### Camada de Acesso (Access Layer)

Fornece um ponto de conexão à rede para os dispositivos finais.

Normalmente utiliza switches e pontos de acesso sem fio (Access Points).

### Camada de Distribuição (Distribution Layer)

Interconecta dispositivos da camada de acesso e controla o fluxo de informações entre diferentes segmentos da rede.

### Camada de Núcleo (Core Layer)

Responsável pela interconexão das camadas de distribuição por meio de uma infraestrutura de alta velocidade, denominada backbone.

Geralmente utiliza conexões redundantes para garantir maior disponibilidade e permitir a transmissão de grandes quantidades de dados.

## Virtualização

### Virtualização (Virtualization)

Tecnologia que permite abstrair recursos físicos, como processamento, memória e armazenamento, possibilitando a criação de ambientes virtuais independentes.

É uma das principais tecnologias utilizadas na computação em nuvem.

### Hypervisor

Software responsável pela criação, execução e gerenciamento de máquinas virtuais (VMs - Virtual Machines).

Tipos de hypervisor:

- Tipo 1 (Bare Metal): executado diretamente sobre o hardware físico, sem depender de um sistema operacional hospedeiro.
- Tipo 2 (Hosted): executado sobre o sistema operacional hospedeiro, como uma aplicação.

## Computação em Nuvem (Cloud Computing)

### Data Center

Instalação que abriga servidores, equipamentos de rede, sistemas de armazenamento e outras infraestruturas computacionais.

### Cloud Computing

Modelo que permite acessar recursos computacionais, como servidores, armazenamento, redes e aplicações, sob demanda por meio de uma rede.

### Modelos de Implantação

- Nuvem Pública (Public Cloud): infraestrutura disponibilizada para uso pelo público em geral.
- Nuvem Privada (Private Cloud): infraestrutura destinada ao uso exclusivo de uma organização.
- Nuvem Híbrida (Hybrid Cloud): combinação de duas ou mais infraestruturas de nuvem distintas que permanecem independentes, mas são integradas para permitir o compartilhamento e a transferência de dados e aplicações.
- Nuvem Comunitária (Community Cloud): infraestrutura destinada ao uso exclusivo de uma comunidade de organizações que compartilham necessidades ou interesses em comum.

### Modelos de Serviço

- SaaS (Software as a Service): disponibilização de aplicações prontas para utilização, gerenciadas pelo provedor.
- PaaS (Platform as a Service): disponibilização de uma plataforma para desenvolvimento e execução de aplicações, sem a necessidade de gerenciar diretamente a infraestrutura subjacente.
- IaaS (Infrastructure as a Service): disponibilização de recursos de infraestrutura, como máquinas virtuais, armazenamento e redes, permitindo que o usuário gerencie seus sistemas operacionais e aplicações.