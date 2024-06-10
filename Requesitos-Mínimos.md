### 1.1 Requisitos gerais

Antes de iniciar a preparação do ambiente e a implementação do servidor com o Windows Server 2019, é fundamental assegurar que seu sistema atenda aos requisitos mínimos necessários. A seguir, estão os requisitos para realizar este tutorial:

- **Computador com capacidade de virtualização**: Você precisará de um computador capaz de executar uma máquina virtual de maneira eficiente. Recomenda-se um processador com suporte à virtualização, como Intel VT-x ou AMD-V.
- **Software de virtualização**: Será necessário um software de virtualização para criar e gerenciar a máquina virtual que executará o Windows Server 2019. Recomendo o uso do VirtualBox devido à sua facilidade de uso e ampla disponibilidade.
- **Espaço em disco suficiente**: Certifique-se de ter espaço em disco disponível para a instalação do software de virtualização, a imagem ISO do Windows Server 2019 e o armazenamento da máquina virtual.
- **Memória RAM adequada**: É recomendável ter pelo menos 8 GB de memória RAM disponível no seu computador para garantir um desempenho adequado da máquina virtual.
- **Conhecimento básico de virtualização**: É útil ter um conhecimento básico sobre virtualização e como configurar uma máquina virtual. Se você não tem experiência anterior, não se preocupe, este tutorial irá guiá-lo através do processo passo a passo.

### 1.2 Requisitos de hardware do Windows Server 2019

Para instalar o Windows Server corretamente, seu computador deve atender aos requisitos mínimos de hardware descritos abaixo. Se o computador não atender a esses requisitos, o produto pode não ser instalado corretamente.

**CPU**

O desempenho do processador depende não apenas da frequência do clock, mas também do número de núcleos e do tamanho do cache. Estes são os requisitos do processador:

Mínimo:
- Processador de 1,4 GHz e 64 bits
- Compatível com conjunto de instruções x64
- Suporte a NX e DEP
- Suporte a CMPXCHG16b, LAHF/SAHF e PrefetchW
- Suporte à Conversão de endereços de segundo nível (EPT ou NPT)

**RAM**

Estes são os requisitos estimados de RAM para este produto:

Mínimo:
- 512 MB para Server Core
- 2 GB para Server com Experiência Desktop
- Tipo ECC (Error Correcting Code) ou tecnologia semelhante para implantações de host físicas

**Armazenamento**

Os computadores que executam o Windows Server devem incluir um adaptador de armazenamento compatível com a especificação de arquitetura PCI Express. Os servidores classificados como unidades de disco rígido não devem usar o Parallel Advanced Technology Attachment (PATA) para dispositivos de armazenamento persistente. O Windows Server também não permite PATA, ATA (Advanced Technology Attachment), IDE (Integrated Drive Electronics) e EIDE (Enhanced Integrated Drive Electronics) para unidades de inicialização, página ou dados.

Estes são os requisitos mínimos estimados de espaço em disco para a partição do sistema:

Mínimo:
- 32 GB de espaço

**Rede**

Os adaptadores de rede usados devem incluir estes recursos:

Mínimo:
- Um adaptador Ethernet com capacidade de no mínimo 1 GB por segundo de taxa de transferência
- Compatível com a especificação de arquitetura PCI Express

Um adaptador de rede que oferece suporte à depuração de rede (KDNet) é útil, mas não é um requisito mínimo.

Um adaptador de rede com suporte a PXE (Pre-boot Execution Environment) é útil, mas não é um requisito mínimo.

Com estes requisitos mínimos atendidos, você estará pronto para começar a preparar o ambiente e seguir o tutorial de implementação do servidor com o Windows Server 2019.