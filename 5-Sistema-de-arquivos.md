<div align="Justify">

# Sistema de Arquivos

## I-Node
O **Sistema de Arquivos** do Minix 3, utiliza a estrutura de *i-node (Nós-i)*, que armazena os atributos e as localizações dos blocos de dados. Os primeiros endereços de disco ficam armazenados no próprio *i-node*, assim, todas as informações de um arquivo pequeno estão diretamente no *i-node*. Porém, quando há arquivos maiores, é necessário utilizar um dos endereços do *i-node* para endereçar um “Bloco Indireto Simples”. Caso o arquivo seja muito grande, também está disponível um “Bloco Indireto Duplo” e um “Triplo”. Conforme a figura 5-11.

![ScreenShot](imgs/fig5-11.png "fig5-11")

Cada sistema de arquivos começa com um bloco de inicialização, que contém o código a ser executado quando o computador é ligado. Além disso, existe o *"superbloco"*, que armazena as informações que descrevem a organização do sistema de arquivos, de acordo com a figura 5-8 retirada do livro de referência.

<div align="center">

![ScreenShot](imgs/fig5-8.png "fig5-8")

</div>

</div>













