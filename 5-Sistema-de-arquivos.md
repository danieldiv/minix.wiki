<div align="Justify">

# Sistema de Arquivos

## I-Node
O **Sistema de Arquivos** do Minix 3, utiliza a estrutura de *i-node (Nós-i)*, que armazena os atributos e as localizações dos blocos de dados. Os primeiros endereços de disco ficam armazenados no próprio *i-node*, assim, todas as informações de um arquivo pequeno estão diretamente no *i-node*. Porém, quando há arquivos maiores, é necessário utilizar um dos endereços do *i-node* para endereçar um “Bloco Indireto Simples”. Caso o arquivo seja muito grande, também está disponível um “Bloco Indireto Duplo” e um “Triplo”. Conforme a figura 5-11.

![ScreenShot](imgs/fig5-11.png "fig5-11")

Cada sistema de arquivos começa com um bloco de inicialização, que contém o código a ser executado quando o computador é ligado. Além disso, existe o *"superbloco"*, que armazena as informações que descrevem a organização do sistema de arquivos, de acordo com a figura 5-8 retirada do livro de referência.

<div align="center">

![ScreenShot](imgs/fig5-8.png "fig5-8")

</div>

Utilizando um mapa de bits (Figura 3), o Minix controla quais *i-node* e zonas estão livres. Se um arquivo é removido, o sistema procura o bloco do mapa de bits que corresponde ao *i-node* e configura ele como 0. Quando um arquivo é criado, o sistema procura o primeiro nó-i livre nos blocos do mapa de bits. O superbloco possui um campo que aponta para o primeiro nó-i livre. Se nenhum nó-i estiver livre, é retornado valor 0.

<div align="center">

![ScreenShot](imgs/fig5-18.png "fig5-18")
</div>

Quando um arquivo é aberto, é necessário localizar seu *i-node* para que ele seja carregado na tabela “*i-node*” na memória, sendo removido quando o arquivo for fechado. As informações desta tabela permitem ao sistema de arquivos saber onde regravar o arquivo, caso seja modificado. A tabela também tem um contador, para guardar quantas vezes o arquivo for aberto, porém apenas uma cópia é mantida na memória. O *i-node* também guarda informações sobre qual é o tipo do arquivo.

O sistema Minix usa um *"cache"* de blocos para melhorar o desempenho do seu sistema de arquivos. Este *cache* é feito com uma matriz de buffers, onde cada um possui um cabeçalho com ponteiros, contadores e sinalizadores. Os *“buffers”* que não estão sendo utilizados são colocados em uma lista duplamente encadeada, do mais para o menos recentemente utilizado. Também é utilizada uma **Tabela Hash** para saber se um bloco está ou não no *cache*.
</div>













