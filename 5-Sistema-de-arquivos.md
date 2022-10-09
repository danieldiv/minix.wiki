<div align="Justify">

# Sistema de Arquivos

O **Sistema de Arquivos** do Minix 3, utiliza a estrutura de *i-node*, que armazena os atributos e as localizações dos blocos de dados. Os primeiros endereços de disco ficam armazenados no próprio *i-node*, assim, todas as informações de um arquivo pequeno estão diretamente no *i-node*. Porém, quando há arquivos maiores, é necessário utilizar um dos endereços do *i-node* para endereçar um “Bloco Indireto Simples”. Caso o arquivo seja muito grande, também está disponível um “Bloco Indireto Duplo” e um “Triplo”


</div>