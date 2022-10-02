## Instalações linux ubuntu (via terminal)

> sudo apt update && sudo apt upgrade -y
>
> sudo apt install build-essential -y
>
> sudo apt install git

## Download do codigo do sistema operacional Minix3

`mkdir -p $HOME/minix && cd $HOME/minix git clone git://git.minix3.org/minix so cd so/`

- Sera criada uma pasta na raiz do sistema, depois sera redirecionada para ela, então é feito o clone do SO para dentro da pasta `so`, em seguida é redirecionado para dentro de `so`.

## Compilação

- Estando dentro da pasta `so`, exute o seguinte comando

`JOBS=4 ./releasetools/x86_hdimage.sh`

- Caso sejá necessário realizar configurações adicionais, na pasta `so` execute

`echo "U_BOOT_BIN_DIR=build/am335x_evm/" > .settings echo "CONSOLE=tty00" >> .settings`

- E para compilar em seguida, execute

`./releasetools/arm_sdimage.sh`

### Observações

> No sistema linux(Ubuntu) testado não funcionou nenhuma das opções acima, apresenta um erro de que não foi possivel realizar a compilacao.

> Também foi testado em outros 2 sistemas operacionais (linux) na maquina virtual e manteve o mesmo erro.

> Possivelmente o erro de compilação esta nos compiladores mais novos, foi feito o teste com o gcc nas versoes **(9, 10, 11 e 12)**, todas as versoes apresentaram o mesmo erro. Na versao `9` rodou a compilacao por `20` minutos até apresentar o mesmo erro.

> Utilizando o `WSL` no windows a compilaçao inicializou, porém, havia passado **2** horas e ainda estava compilando, logo não foi possivel analizar se o codigo foi realmente compilado.