# Escalonador

Nesta página sera detalhado o funcionamento do **Escalonador**, **Gerenciador de memoria** e **Gerenciador de arquivo**.

## Funcionamento do escalonador

- Alguns tipos de escalonadores de sistema iterativos

  1. Circular (roudin-robin)
  2. Multiplas Filas de Prioridade **(Padrão do Minix3)**
  3. Loteria

## Escalonador por chaveamento Circular **(roudin-robin)**

- Lista de processos onde a `CPU` executa a cabeça da lista, sendo o primeiro processo
- Ao final do processo a `CPU` joga o processo para o final da lista.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/escalonamento-circular.png" width=50%/>
</div>

## Quantum

- Tempo de execução que uma `CPU` tem disponivel para executar um processo em `milisegundos`

  - Um **_quantum_** muito pequeno executa mais processos da fila de processos, porém o custo de chaveamento é maior já que deve ficar mudando de processo a todo momento. Logo, reduzir o tempo do **_quantum_** aumenta o tempo de chaveamento
  - Já para um **_quantum_** muito grande, processos que são pequenos, ficarão muito tempo na `CPU` mesmo estando finalizado, o que não é vantajoso.
  - Portanto, o **_quantum_** deve ser ajustado para manter um equilibrio no sistema.

## Filas de prioridade

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/fila-prioridade.png" width=50%>
</div>

- Ordem de prioridade -> `0` até `15`, onde `0` tem a maior prioridade e `15` a menor prioridade.

- Filas

  - `0` -> Tarefas e processos do sistema
  - `7 - 14` -> processos de usuário
  - `15` -> processo em IDLE

# Gerenciador de memoria

- O gerenciamento de memória do Minix 3 é diferente dos demais SOs, uma vez que ele não se utiliza de paginação ou swapping. Além do fato que, o gerenciamento de memória é mesclado com o gerenciamento de processos.

- Utiliza-se de um `sistema de lacunas`, onde quando ocorrem chamadas de sistema `fork` ou `exec`, a lista é percorrida até que seja encontrado uma primeira lacuna que couber e que seja suficientemente grande, também conhecida como **_first-fit_**.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/prints_memoria/init-fork-exec2.png" width=75%/>
</div>

> fork = Faz uma cópia do processo que chama esta system call em umas das lacunas disponíveis. Para isto, chama a função de alocação de memória.
>
> exec: Substitui a imagem de um processo por outra imagem. Devido à diferença de tamanho entre as imagens, a imagem atual é retirada da memória e então uma nova parcela de memória é alocada para a nova imagem. 

- Não ocorrer a paginação e nem o swapping é bem incomum, no entanto, tem certas explicações para tal decisão, como: **sistema simples e fácil compreensão**, **facilidade em portar o sistema Minix 3 para qualquer outro hardware** e também porque foi **projetada para uma IBM PC** que nem continha uma MMU (_Memory Manager Unit_), impossibilitando de vez a paginação. Levando o Minix a ser usado em unidades de sistemas embarcados, como DVD Players, câmeras digitais e equipamentos de som e etc..

## Alocação dos espaços em memória

- Os programas do MINIX 3 podem ser compilados para usar os espaços I (**instruções-código**) e D (**dados e pilha**) combinados, nos quais todas as partes do processo (**texto, dados e pilha**) compartilham um bloco de memória alocado e liberado como uma unidade. Entretanto, o padrão é compilar programas para usar espaços I e D separados. Os processos que utilizam os espaços I e D separados podem usar a memória mais eficientemente, mas tirar proveito desse recurso complica as coisas.

- Os programas com espaços I e D separados tiram proveito de um modo de gerenciamento de memória melhorado, chamado **texto compartilhado**. Quando tal processo executa uma operação `fork`, é alocada apenas a quantidade de memória necessária para uma cópia dos dados e da pilha do novo processo. Tanto o pai como o filho compartilham o código executável que já está sendo usado pelo pai. Além disso, quando um novo processo utiliza-se da operação `exec`, será pesquisado se existe outro processo com um código compartilhável, se sim é apenas alocado seus dados e pilhas na memória.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/prints_memoria/uso-memoria.png" width=50%/>
</div>

## Processos na memória

- A estrutura de um processo contendo o endereço virtual, o endereço físico e o tamanho do segmento, são todos medidos em `clicks`, em vez de _bytes_. O tamanho de um `click` depende da implementação. Para o MINIX 3 ele tem 1024 _bytes_. Todos os segmentos devem começar em um limite de `click` e ocupar um número inteiro de `clicks`.

- Na letra (b) da imagem abaixo vemos como são os campos de endereço virtual, físico e de comprimento de cada um dos três segmentos, supondo que o processo não tenha espaços I e D separados. Nesse modelo, o segmento de texto está sempre vazio e o segmento de dados contém tanto texto como dados. O endereço virtual em que a pilha começa depende inicialmente da quantidade total de memória alocada para o processo, e que o crescimento da pilha por um `click` reduziria a lacuna a nada, caso não houvesse nenhum aumento da alocação de memória total.

- Assim no MINIX 3 o descritor de segmento de dados e o descritor de segmento de pilha são sempre idênticos. Os segmentos de dados e de pilha do MINIX 3 usam parte desse espaço e, assim, um deles ou ambos podem expandir-se na lacuna entre eles. A CPU não tem meios de detectar erros envolvendo a lacuna, pois no que diz respeito ao _hardware_, a lacuna é uma parte válida da área de dados e da área de pilha. É claro que o _hardware_ pode detectar um erro muito grande, como uma tentativa de acessar memória fora da área de dados, lacuna e pilha combinadas. Isso protegerá um processo dos erros de outro processo, mas não é suficiente para proteger um processo de si mesmo.

- A letra (c) da figura abaixo mostra as entradas de segmento para o _layout_ de memória da letra (a), para espaços I e D separados. Aqui, os segmentos de texto e de dados têm tamanho diferente de zero. O `_array_ mp_seg` mostrado na (b) ou (c) é usado principalmente para fazer o mapeamento de endereços virtuais em endereços de memória físicos. Dado um endereço virtual e o espaço ao qual ele pertence, é simples ver se o endereço virtual é válido ou se cai dentro de um segmento e, se for válido, qual é o endereço físico correspondente. A função de núcleo `umap_local` realiza esse mapeamento para as tarefas de E/S e de cópia em espaço de usuário (e dele), por exemplo.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/prints_memoria/mem-abc.png" width=50%/>
</div>

- Se o processo usa espaços I e D separados, é feita uma pesquisa dos campos `mp_dev`, `mp_ino` e `mp_ctime` em cada entrada de `mproc`.
Além das informações de segmento, `mproc` também contém informações adicionais sobre o processo. Isso inclui a ID do processo (PID) em si e de seu pai, os UIDs e GIDs (reais e efetivos), informações sobre sinais e o status de saída, caso o processo já tenha terminado, mas seu pai ainda não executou uma operação **_wait_** para ele.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/prints_memoria/operacao-mem.png" width=75%/>
</div>

## Lacunas

- Os espaços entre os segmentos de dados e de pilha não são considerados lacunas; eles já foram alocados para processos. Conseqüentemente, eles não estão contidos na lista de lacunas livres. Cada entrada da lista de lacunas tem três campos: o **endereço de base da lacuna**, em clicks; o **tamanho da lacuna**, também em clicks; e **um ponteiro para a próxima entrada na lista**. A lista é de encadeada simples, de modo que é fácil encontrar a próxima lacuna a partir de qualquer lacuna dada, mas para encontrar a lacuna anterior, você precisa pesquisar a lista inteira desde o início, até chegar à lacuna dada. As principais operações na lista de lacunas são a alocação de uma parte da memória de determinado tamanho e o retorno de uma alocação existente.

<div>
  <img src="https://github.com/danieldiv/minix/blob/master/imgs/prints_memoria/code-mem.png" width=75%/>
</div>

- Quando um processo termina sua limpeza, sua memória de dados e de pilha é retornada para a lista de lacunas livres. Se ele utiliza I e D combinados, isso libera toda a sua memória, pois esses programas nunca têm uma alocação de memória separada para texto.
Se o programa usa I e D separados, e uma pesquisa da tabela de processos identificar que nenhum outro processo está compartilhando o texto, a área de memória do texto também será liberada. Uma vez que, com texto compartilhado, as regiões de texto e dados não são necessariamente adjacentes, duas regiões de memória podem ser liberadas. Para cada região retornada, se um dos vizinhos dessa região, ou ambos, forem lacunas, eles serão fusionados, de modo que nunca ocorrem lacunas adjacentes. Assim, o número, a localização e os tamanhos das lacunas variam continuamente durante a operação do sistema.

# Gerenciador de arquivo

# Referências

- https://deinfo.uepg.br/~alunoso/2019/SO/MINIX/MEMORIA/index.html
- http://higuita.com.br/so/Extra4-Minix3-Memoria.pdf (verificar)
- https://www2.pcs.usp.br/~jkinoshi/2008/projs/r4_anaue_carolina_fabiogutiyama.pdf