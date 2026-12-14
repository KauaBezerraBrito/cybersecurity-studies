# Solução de problemas de rede

## Problemas físicos

Uma das possíveis causas de problemas de rede está na camada física, como cabos danificados, conexões inadequadas e falhas em interfaces de rede.

## ICMP (Internet Control Message Protocol)

Protocolo utilizado para fornecer informações de controle, diagnóstico e notificação de erros relacionados ao processamento e encaminhamento de pacotes IP.

- **Echo Request:** mensagem enviada para verificar se um dispositivo pode ser alcançado.
- **Echo Reply:** mensagem enviada em resposta ao Echo Request.

Essas mensagens são utilizadas pelo comando `ping` para verificar a conectividade entre dispositivos.

A ausência de resposta ao `ping` não significa necessariamente que o dispositivo esteja inacessível, pois mensagens ICMP podem ser bloqueadas.

## Comandos de diagnóstico

Os comandos a seguir consideram o ambiente Windows.

- `ping`: verifica a conectividade com um dispositivo de destino.
- `ipconfig /all`: exibe informações detalhadas sobre a configuração de rede, como endereços IP, máscaras de sub-rede, gateways padrão e servidores DNS.
- `ipconfig /renew`: renova a configuração IPv4 dos adaptadores que utilizam DHCP.
- `arp -a`: exibe as entradas do cache ARP, que relacionam endereços IPv4 a endereços MAC.
- `tracert`: identifica o caminho percorrido até um destino utilizando mensagens ICMP e valores crescentes de TTL.
- `netstat`: exibe conexões TCP ativas e, dependendo dos parâmetros utilizados, portas em escuta e outras informações de rede.
- `nslookup`: permite consultar registros DNS, como os endereços IP associados a um nome de domínio.

## Coleta de informações

Antes de iniciar a solução de um problema, é importante reunir informações sobre:

- Natureza do problema.
- Equipamentos envolvidos.
- Configuração e topologia da rede.
- Tentativas anteriores de solução do problema.

## Métodos estruturados de solução de problemas

- **Bottom-up:** começa pela camada física e sobe pelas camadas do modelo OSI até que a causa do problema seja identificada.
- **Top-down:** começa pela camada de aplicação e desce pelas camadas do modelo OSI até que a causa do problema seja identificada.
- **Divide-and-conquer:** começa em uma camada intermediária do modelo OSI e, de acordo com os resultados dos testes, prossegue para as camadas superiores ou inferiores.
- **Follow-the-path:** identifica o caminho do tráfego entre a origem e o destino, restringindo a investigação aos enlaces e dispositivos envolvidos.
- **Substitution:** substitui um componente suspeito por outro reconhecidamente funcional para verificar se ele é a causa do problema.
- **Spot-the-differences:** compara configurações, versões de software, hardware e outras características entre ambientes funcionais e não funcionais para identificar diferenças relevantes.
- **Educated guess:** utiliza conhecimentos, experiências anteriores e os sintomas apresentados para formular uma hipótese sobre a causa do problema.

## Processo de solução de problemas em sete etapas

1. Definir o problema.
2. Coletar informações.
3. Analisar as informações.
4. Eliminar possíveis causas.
5. Propor uma hipótese.
6. Testar a hipótese.
7. Resolver o problema e verificar se a solução foi eficaz.

## Documentação das descobertas, ações e resultados

Após solucionar um problema, é importante documentar:

- Problema identificado.
- Causa do problema.
- Solução aplicada.
- Comandos e ferramentas utilizados.
- Resultados obtidos.

## Documentação de rede

A documentação de rede auxilia na identificação e na solução de problemas.

- Diagramas das topologias física e lógica da rede.
- Documentação dos dispositivos de rede.
- Documentação do desempenho da rede.