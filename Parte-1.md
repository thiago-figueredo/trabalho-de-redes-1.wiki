# Questão 1

Na Empresa EHNOS, o proprietário quer que todos os computadores da empresa estejam conectados em rede com internet. Diante de problema, contratou você que é o responsável por tecnologia para organizar e montar toda a rede!

O proprietário disse em uma conversa com você que são 25 computadores. E ele pergunta a você o que é preciso para que ele possa montar toda a rede e também confirmou que quer todo o desenho (layout) de como vai ficar toda a estrutura e ele também quer uma rede rápida para transferir muitos arquivos.

Notas importantes que devem ser tomadas:

- Quais os equipamentos necessários?
- Qual o tipo de cabo que deve ser usado para este tipo de rede?
- Qual sistema operacional as máquinas utilizarão?
- Qual a configuração de rede que cada máquina deve possuir?

Tome nota:

1. A rede deverá ter endereços LAN das três classes:

- Rede 1: 10 computadores de classe A;
- Rede 2: 10 computadores de classe B;
- Rede 3: 5 computadores de classe C.

2. Interligar as redes com 2 HUB's e 3 Switch's;
3. Realizar os testes de Ping entre todos os computadores e descrever os resultados (Resposta ou Tempo Esgotado);
4. Entre em modo simulação, realize os testes de Ping entre todos os computadores e descrever os resultados.

## Infraestrutura da Rede

- 25 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 3 Switches com no mínimo 10 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Hubs com no mínimo 4 portas para conexão Fast Ethernet (PT-REPEATER-NM-1CfE).
- 1 Roteador com no mínimo três placas de rede para conexão Fast Ethernet (PT-ROUTER-NM-1AM) e uma placa para conexão fibra óptica (PT-ROUTER-NM-1FGE).

Os dispositivos atuais geralmente seguem o padrão Gigabit, no entanto, durante nossa simulação, estaremos utilizando o padrão oferecido pela Cisco. Isso se aplica exclusivamente ao ambiente simulado, já que para alcançar comunicações mais rápidas, é recomendado o uso do padrão Gigabit.

![Imagem 1](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-1.png)

## Configuração dos Dispositivos

![Imagem 2](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-2.png)

Os hosts na rede de classe A foram configurados para a rede 10.0.0.0/8, com os IPs de 10.0.0.2 a 10.0.0.11:

![Imagem 3](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-3.png)

Os hosts na rede de classe B foram configurados para a rede 172.16.0.0/16, com os IPs de 172.16.0.2 a 172.16.0.11:

![Imagem 4](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-4.png)

Os hosts na rede de classe C foram configurados para a rede 192.168.0.0/24, com os IPs de 192.168.0.2 a 192.168.0.6:

![Imagem 5](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-5.png)

Utilizei um roteador para interligar as três redes, operando como gateway. Cada rede está conectada a uma porta específica do roteador, seguindo a configuração a seguir.

- Configuração do roteador para a rede de classe A
  ![Imagem 6](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-6.png)

- Configuração do roteador para a rede de classe B

![Imagem 7](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-7.png)

- Configuração do roteador para a rede de classe C
  ![Imagem 8](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-8.png)

## Testes e Validação

O comando ping foi empregado para avaliar a conectividade entre os diversos computadores na rede, semelhante à função de simulação do próprio Packet Tracer. Esses testes foram conduzidos usando a máquina de endereço IP 10.0.0.2 para interagir com computadores pertencentes às redes de classe A, B e C. Os resultados detalhados desses testes estão apresentados a seguir:

- Resultado do ping nos computadores da rede de classe A

![Imagem 9](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-9.png)

- Resultado do ping nos computadores da rede de classe A para classe B

![Imagem 10](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-10.png)

- Resultado do ping nos computadores da rede de classe A para classe C

![Imagem 41](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-1.png)

- Resultado do ping nos computadores da rede de classe B

![Imagem 11](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-1.png)

- Resultado do ping nos computadores da rede de classe B para classe A

![Imagem 12](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-2.png)

- Resultado do ping nos computadores da rede de classe B para classe C

![Imagem 13](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-3.png)

- Resultado do ping nos computadores da rede de classe C

![Imagem 14](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-4.png)

- Resultado do ping nos computadores da rede de classe C para classe A

![Imagem 15](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-5.png)

- Resultado do ping nos computadores da rede de classe C para classe B

![Imagem 16](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-6.png)

#### No modo simulação do Packet Tracer: <br>

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/b5a26829-0b2e-46b0-8a77-f204731d1c76

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/2c8a3702-45ab-4648-9622-cfd14e24d855

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/5f9e49c8-689a-40e2-bdd3-8f8adc9575ad

## Resultados e Conclusões

Os testes de ping demonstraram a robustez e eficácia da rede, evidenciando a inexistência de perda de dados. O tempo médio de resposta permaneceu baixo, indicando uma comunicação rápida e estável entre os dispositivos.

A estabilidade do desempenho em todos os testes confirma a configuração precisa da topologia de rede, validando a correta implementação dos endereços IP e das configurações de roteamento.
