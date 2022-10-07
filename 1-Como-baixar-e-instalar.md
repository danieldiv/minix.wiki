## Instalações linux ubuntu (via terminal)

> sudo apt update && sudo apt upgrade -y
>
> sudo apt install build-essential -y
>
> sudo apt install git

## Download do código do sistema operacional Minix3

`mkdir -p $HOME/minix && cd $HOME/minix git clone git://git.minix3.org/minix so cd so/`

- Sera criada uma pasta na raiz do sistema, depois sera redirecionada para ela, então é feito o clone do SO para dentro da pasta `so`, em seguida é redirecionado para dentro de `so`.

## Compilação

- Estando dentro da pasta `so`, exute o seguinte comando

`JOBS=4 ./releasetools/x86_hdimage.sh`

- Caso sejá necessário realizar configurações adicionais, na pasta `so` execute

`echo "U_BOOT_BIN_DIR=build/am335x_evm/" > .settings echo "CONSOLE=tty00" >> .settings`

- E para compilar em seguida, execute

`./releasetools/arm_sdimage.sh`

### Download da VM e da .iso

Partindo-se do princípio que o minix é um sistema operacional voltado para estudos e não para utilização real é coerente a ideia de instalá-lo em uma máquina virtual. Nesse caso será utilizado o `VirtualBox` da Oracle, que pode ser baixado <a href = "https://www.virtualbox.org/wiki/Downloads">aqui</a>. A próxima etapa é o download da .iso do Minix 3, a qual é encontrada no próprio <a href="https://wiki.minix3.org/doku.php?id=www:download:start">site do Minix</a>.

### Requisitos

A máquina virtual permite configurar quais recursos do hardware serão alocados para o sistema operacional visitante, no caso o Minix. Por ser um sistema leve e sem nem mesmo interface gráfica seus requisitos recomendados são bem fáceis de atender.

#### Processador

Segundo o site do SO um processador da família pentium da intel ou superior são suficientes, assim dedicar apenas um núcleo do processador para essa máquina virtual é o suficiente.

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/4.png"></img>

#### Memória

Pela documentação do Minix 3 256 MB de RAM são suficientes para o sistema, porém considerando-se que um computador razoavelmente moderno possui pelo meno 4 GB de RAM dedicar 512 MB ou 1 GB para o SO garante um bom desempenho do mesmo sem comprometer o desempenho do computador.

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/2.png" height="400em"></img>

#### Armazenamento

O Minix 3 recomenda no mínimo 2.2 GB de espaço em disco para poder utilizar todas as funcionalidades do mesmo, porém novamente, considerando-se que dispositivos de armazenamento modernos possuem no mínimo 128 GB, dedicar 3 ou 4 GB para o SO garante que o armazenamento não será um problema.

Vale a pena observar que o Minix possui suporte apenas à dispositivos de armazenamento que utilizam barramento SATA (ou o mais antigo, IDE), assim SSDs do tipo NVME ou dispositivos USB não podem ser usados. Como nesse caso estamos instalando o Minix em uma VM (máquina virtual) basta configurar a partir dela o disco, independente do barramento real utilizado.

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/3.png" height="400em"></img>

#### Periféricos

Por se tratar de um SO voltado para o estudo de seu funcionamento, o Minix não possui suporte a muitos periféricos além do teclado, inclusive é recomendado desativar desativar o áudio da máquina virtual para evitar problemas de compatibilidade

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/5.png" height="400em"></img>

## Instalação

Para iniciar o processo de instalação basta inserir o um disco virtual na VM com a .iso do Minix 3 e iniciar a máquina.

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/6.png" height="400em"></img>

O processo de instalação em si é bem simples:
1. selecione a opção de "Regular Minix 3" 

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/7.png" height="400em"></img>

2. Após isso faça login com o "root" e dê o comando "setup".

3. Nesse ponto o instalador pede o tipo de teclado usado, no caso do padrão brasileiro com a tecla "ç" é o "abnt2".

4. O próximo passo é a partição do disco. Como já foi tudo configurado na máquina virtual basta usar o "automatic mode".

5. Em seguida é pedido para definir o tamanho do bloco de sistema, que por padrão é de 4 kB.

6. O último estágio é a configuração de rede, que também pode ser configurado automaticamente com a opção "1".

Após isso a instalação está concluída, digite o comando "poweroff" para desligar a máquina, remova o disco com a .iso do Minix 3 e inicie ela novamente. Com isso já será possivel realizar login no sistema e utilizá-lo.

<img src = "https://github.com/danieldiv/minix/blob/master/imgs/prints_instalacao/8.png" height="400em"></img>

### Observações

> No sistema linux(Ubuntu) testado não funcionou nenhuma das opções acima de compilação do código, apresenta um erro de que não foi possível realizar a compilação.

> Também foi testado em outros 2 sistemas operacionais (linux) na maquina virtual e manteve o mesmo erro.

> Possivelmente o erro de compilação esta nos compiladores mais novos, foi feito o teste com o gcc nas versões **(9, 10, 11 e 12)**, todas as versões apresentaram o mesmo erro. Na versão `9` rodou a compilação por `20` minutos até apresentar o mesmo erro.

> Utilizando o `WSL` no Windows a compilação inicializou, porém, havia passado **2** horas e ainda estava compilando, logo não foi possível analisar se o código foi realmente compilado.