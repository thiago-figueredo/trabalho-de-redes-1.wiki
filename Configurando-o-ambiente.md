# Preparação do Ambiente para Implementação do Servidor

Antes de começarmos a implementar o servidor, precisamos preparar o ambiente. Nesta seção, faremos o download da imagem ISO do Windows Server 2019 e criaremos a máquina virtual necessária para a instalação. Vamos lá!
2.1 Baixar a ISO do Windows Server 

- Acesse o site oficial da Microsoft para baixar a imagem ISO do Windows Server 2019.

2.2 Criar a Máquina Virtual no 

- Certifique-se de que a tecnologia de virtualização está ativada no seu 
- Abra o VirtualBox e clique em "Novo" para iniciar o assistente de criação de máquina 
- Siga as instruções do assistente para definir o nome, tipo e versão da máquina virtual conforme mostrado na imagem a seguir.

![](https://github.com/thiago-figueredo/windows-server/raw/main/images/create-vm-01.png?raw=true)

    Clique em "Próximo" e ajuste a quantidade de memória RAM e CPUs virtuais conforme necessário para o Windows Server 2019. Recomenda-se configurar pelo menos 4 GB de memória RAM e 2 CPUs. (Após a instalação do Windows Server, você poderá reajustar a quantidade de memória RAM e CPUs virtuais conforme sua necessidade).

Tela de configuração de hardware da VM

    Clique em "Próximo" e configure o disco rígido virtual. Selecione "Criar um novo disco virtual agora" e defina o espaço em disco. É recomendado reservar pelo menos 40 GB para este tutorial. Dependendo da versão do VirtualBox, selecione o tipo de arquivo de disco rígido como VDI (VirtualBox Disk Image), o padrão do VirtualBox.

Tela de configuração do disco rígido virtual da VM

    Clique em "Finalizar" para concluir a configuração e fechar o assistente de criação da máquina virtual. Sua máquina virtual aparecerá no menu lateral esquerdo.

2.3 Configurar as Placas de Rede

    Selecione a máquina virtual e clique em "Configurações" para abrir o assistente de configurações da máquina virtual.

    No menu "Rede", habilite dois adaptadores de rede.
        Recomenda-se usar o Adaptador 1 e o Adaptador 2 (um para a rede interna e outro para conexão com a internet). Neste tutorial, usaremos apenas o Adaptador 1 para configurar a rede interna.
        Conecte o Adaptador 1 em "Placa em Modo Bridge". Este servirá para a conexão com a internet.
        Conecte o Adaptador 2 em "Rede Interna". Este servirá para conectar à rede local.
        Clique em "OK".

Tela de configuração das placas de rede

Após criar a máquina virtual, você estará pronto para iniciar a instalação do Windows Server 2019.