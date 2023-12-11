# Questão 2

Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede está funcionando perfeitamente! A empresa cresceu tanto que agora tem filiais! E novamente o proprietário quer contar com você para ampliar a rede!!!

A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para você que quer uma nova rede no segundo prédio com novamente 25 computadores.

Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja, você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com roteadores sem fio.

Tome nota:

- Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.
- Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).
- Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.
- Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).
- Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.

## Requisitos da Rede

- 15 PCs Windows com uma placa de rede para conexão Fast Ethernet (PT-HOST-NM-1CFE).
- 5 notebooks Windows com uma placa de rede sem fio (Wi-Fi).
- 1 Switch com no mínimo 17 portas para conexão Fast Ethernet (PT-SWITCH-NM-1CFE).
- 2 Wireless Router.
- 1 Servidor DHCP e FTP.

O padrão dos dispositivos atuais é Gigabit, porém iremos trabalhar com o padrão fornecido pela Cisco, mas isso acontecerá somente na simulação. Pois para uma comunicação mais veloz deve se usar Gigabit.

## Configuração dos Dispositivos

![Imagem 17](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-17.png)

Os computadores (PC) na rede de classe A foram configurados para a rede 9.0.0.0/24, com os IPs dinamicos partindo do 9.0.0.4 até 510 endereços disponíveis.

![Imagem 18](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-18.png)

Para os notebooks, de classe B, duas redes foram criadas: 130.50.0.0/16 para a primeira sala e a rede 131.50.0.0/15 para a segunda sala. Veja um exemplo de configuração de IP em cada uma das redes:

![Imagem 19](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-19.png)

![Imagem 20](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-20.png)

A autenticação dos notebooks nessas redes pela configuração dos wireless router, sendo um deles destinado para cada sala. Na primeira sala, a configuração foi:

![Imagem 21](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-21.png)

Já na segunda sala:

![Imagem 22](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-22.png)

A fim de interconectar as duas redes, foi utilizado um gateway. Seguindo a configuração a seguir:
Gateway classe A do segundo prédio:

![Imagem 24](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-24.png)

Rede entre os gateways, gateway segundo prédio:

![Imagem 25](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-25.png)

Tabela de roteamento do gateway do segundo prédio:

![Imagem 26](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-26.png)

Gateway classe A primeiro prédio:

![Imagem 27](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-27.png)

Gateway classe B primeiro prédio:

![Imagem 28](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-28.png)

Gateway classe B primeiro prédio:

![Imagem 29](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-29.png)

Rede entre os gateways, gateway primeiro prédio:

![Imagem 30](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-30.png)

Tabela RIP gateway primeiro prédio:

![Imagem 31](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-31.png)

## Testes e Validação

Na continuidade do projeto, assim como na fase inicial, o comando ping desempenhou o papel de verificar a conectividade entre os computadores, incluindo o modo de simulação do Packet Tracer. O laptop 130.50.0.101, localizado no segundo prédio, foi empregado para testar a conectividade com as máquinas pertencentes a redes distintas do primeiro prédio e também com uma máquina situada no mesmo segundo prédio. Os resultados obtidos desses testes estão apresentados a seguir:

- Ping Laptop da primeira sala para o PC do segundo prédio:

![Imagem 32](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-32.png)

- Ping do PC do segundo prédio para a primeira sala de wi-fi:

![Imagem 33](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-33.png)

Verificamos que pingar do PC do segundo prédio não é viável.

- Ping do PC do segundo prédio para rede Classe A do primeiro prédio:

![Imagem 34](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-34.png)

- Ping do PC do segundo prédio para rede Classe B do primeiro prédio:

![Imagem 35](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-35.png)

- Ping do PC do segundo prédio para rede Classe C do primeiro prédio:

![Imagem 36](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-36.png)

- FTP do PC do segundo prédio

![Imagem 37](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-37.png)

- Verifição do recebimento do arquivo no servidor

![Imagem 38](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-38.png)

- Fazer o requerimento na rede classe C do primeiro prédio do arquivo recentemente enviado ao servidor:
  ![Imagem 39](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-39.png)

#### No modo simulação do Packet Tracer:

Simulação da primeira sala wifi com PC segundo prédio:

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/0ade6199-a0ae-4262-ab1b-93a68366b816

Simulação da primeira sala wifi com PC da rede classe C do primeiro prédio:

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/8a0915a4-bf53-4cf9-84d0-24a60faa7f51

Simulação da primeira sala wifi com PC da rede classe B do primeiro prédio:

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/513d3ea9-3253-4485-966a-38345b2dc639

Simulação da primeira sala wifi com PC da rede classe A do primeiro prédio:

https://github.com/thiago-figueredo/trabalho-de-redes-1/assets/104036614/dd4236e5-9672-4cd2-9b3b-f6ffb4cf0826

## Resultados e Conclusões

Os resultados dos testes revelaram que a configuração de ambas as redes está funcionando de forma satisfatória, sem qualquer perda de dados e com tempos de resposta consistentemente rápidos. Isso confirma que a implementação bem-sucedida do roteamento e interconexão entre as redes foi concluída com êxito. Embora tenha sido identificada uma questão, relacionada à incapacidade de conectar os notebooks do novo prédio aos outros hosts da rede.

A eficácia das simulações e configurações realizadas é comprovada pelo funcionamento sem grandes contratempos das redes distintas. Essa experiência prática representou uma valiosa oportunidade de aprendizado.

Projeto final:

![Imagem 40](https://github.com/thiago-figueredo/trabalho-de-redes-1/blob/master/file-40.png)

# Anexos

[Arquivo do projeto](https://github.com/thiago-figueredo/trabalho-de-redes-1/raw/master/projeto.pkt)
