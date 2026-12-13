# Redes sem Fio

## Conceitos e Tecnologias

### WLAN (Wireless Local Area Network)

Rede local sem fio que permite a comunicação entre dispositivos sem a necessidade de cabeamento físico entre eles e o ponto de acesso.

### Hotspot

Local ou ponto de acesso que disponibiliza conectividade de rede por meio do Wi-Fi.

### NFC (Near Field Communication)

Tecnologia de comunicação sem fio de curto alcance que permite a troca de dados entre dispositivos posicionados muito próximos uns dos outros.

### Tethering

Recurso que permite compartilhar a conexão de Internet de um dispositivo, como um smartphone, com outros dispositivos.

O compartilhamento pode ser realizado por meio de Wi-Fi, Bluetooth ou USB.

### SSID (Service Set Identifier)

Identificador utilizado como nome de uma rede sem fio.

Características:

- Possui comprimento máximo de 32 bytes.
- Diferencia letras maiúsculas de minúsculas (case-sensitive).

### PIN (Personal Identification Number)

Número de identificação pessoal utilizado em determinados mecanismos de identificação e autenticação.

## Redes Domésticas

### Roteador Doméstico

Um roteador doméstico geralmente possui dois tipos principais de portas:

- LAN (Local Area Network): portas Ethernet conectadas ao switch interno do roteador, utilizadas para conectar dispositivos à rede local.
- WAN (Wide Area Network): porta utilizada para conectar o roteador a uma rede externa, normalmente por meio de um modem ou equipamento fornecido pelo provedor de Internet.

Além das conexões cabeadas, um roteador doméstico sem fio também pode atuar como ponto de acesso Wi-Fi.

### Configurações de Rede sem Fio

- SSID: nome que identifica a rede sem fio.
- SSID Broadcast: divulgação do nome da rede sem fio.
  - Habilitado (Enabled): permite que os dispositivos identifiquem normalmente a rede durante a busca por redes Wi-Fi.
  - Desabilitado (Disabled): oculta o nome da rede nos anúncios periódicos.

Desabilitar o SSID Broadcast não impede que a rede seja descoberta e não substitui mecanismos de autenticação e criptografia.

## Configuração de um Roteador Doméstico

### Instalação Física

Em uma infraestrutura que utiliza um modem a cabo e um roteador separado:

1. Conectar o cabo coaxial fornecido pelo provedor ao modem.
2. Caso a conexão coaxial seja compartilhada com um serviço de televisão, utilizar um divisor de sinal (Cable Splitter) compatível para conectar o modem e a televisão.
3. Conectar o modem à porta WAN do roteador utilizando um cabo Ethernet.
4. Conectar os computadores às portas LAN do roteador ou à rede sem fio, quando disponível.

### Configuração Lógica

1. Configurar o computador para obter automaticamente as informações de rede por meio do DHCP.
2. Identificar o endereço IP do gateway padrão.
3. Acessar a interface de administração do roteador pelo navegador, utilizando o endereço correspondente.
4. Realizar a autenticação.
5. Alterar a senha padrão de administração do roteador.
6. Configurar os parâmetros do servidor DHCP conforme a necessidade da rede.
7. Habilitar a rede sem fio.
8. Configurar o SSID.
9. Configurar a segurança da rede sem fio, preferencialmente utilizando WPA3 ou WPA2 com AES, caso o WPA3 não seja suportado.
10. Definir uma senha forte para a rede sem fio.
11. Salvar as configurações.
12. Testar a conectividade com a rede local e com a Internet.