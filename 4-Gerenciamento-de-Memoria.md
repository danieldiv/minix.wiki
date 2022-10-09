<div align="justify">

A memória é um recurso importante que deve ser cuidadosamente gerenciado. A maioria dos computadores tem uma **hierarquia de memória**, com uma pequena quantidade de memória cache, volátil, muito rápida e cara; centenas de megabytes de memória principal volátil (RAM) de velocidade e preço médios; e dezenas ou centenas de gigabytes de armazenamento em disco, não-volátil, lento e barato. A tarefa do sistema operacional é coordenar a utilização desses diferentes tipos de memória.

A parte do sistema operacional que gerencia a hierarquia de memória é chamada de **gerenciador de memória**. Sua tarefa é monitorar as partes da memória que estão em uso e as que não estão, alocar memória para os processos quando eles precisarem dela e liberá-la quando terminam, e gerenciar a transferência (swapping) entre a memória principal e o disco, quando a memória principal for pequena demais para conter todos os processos. Na maioria dos sistemas (mas não no MINIX 3), o gerenciador de memória fica no núcleo.

## Gerenciamento básico de memória

- Os sistemas de gerenciamento de memória podem ser divididos em duas classes fundamentais: aqueles que alternam os processos entre a memória principal e o disco durante a execução (swapping) e aqueles que não alternam.

- `swapping e paginação` -> são artifícios usados para contornar a falta de memória principal suficiente para conter todos os programas e dados simultaneamente.

### Monoprogramação sem swapping ou paginação

- O esquema de gerenciamento de memória mais simples possível é executar apenas um programa por vez, compartilhando a memória entre esse programa e o sistema operacional. Três variações sobre esse tema aparecem na Figura 4-1

![Scrennshot](imgs/fig4-1.png "fig4-1")

- O sistema operacional pode estar na parte inferior da memória na RAM (Random Access Memory – memória de acesso aleatório), como se vê na Figura 4-1(a)

- Pode estar na ROM (Read-Only Memory – memória somente de leitura), na parte superior da memória, como se vê na Figura 4-1(b)

- Ou os drivers de dispositivo podem estar na parte superior da memória em uma ROM e o restante do sistema na RAM abaixo dela, como se vê na Figura 4-1(c)

> O primeiro modelo foi usado inicialmente em computadores de grande porte e em minicomputadores, mas hoje em dia raramente é usado. O segundo modelo é usado em alguns palmtops e em sistemas embarcados. O terceiro modelo foi usado pelos primeiros computadores pessoais (por exemplo, executando MS-DOS), onde a parte do sistema que fica na ROM é chamada de BIOS (Basic Input Output System-sistema básico de entrada e saída).

> Quando o sistema é organizado dessa maneira, apenas um processo por vez pode estar em execução. Assim que o usuário digita um comando, o sistema operacional copia o programa solicitado do disco para a memória e o executa. Quando o processo termina, o sistema operacional exibe um caractere de aviso e espera por um novo comando. Ao receber o comando, ele carrega um novo programa na memória, sobrescrevendo o primeiro.

### Multiprogramação com partições fixas

- A não ser em sistemas embarcados muito simples, a monoprogramação dificilmente é usada hoje em dia. A maioria dos sistemas modernos permite que vários processos sejam executados ao mesmo tempo.

- A maneira mais fácil de obter multiprogramação é simplesmente dividir a memória em até n partições (possivelmente de tamanhos diferentes). Esse particionamento pode ser feito manualmente, por exemplo, quando o sistema é inicializado.

![Scrennshot](imgs/fig4-2.png "fig4-2")

- A desvantagem de ordenar os _jobs_ recebidos em filas separadas se torna evidente quando a fila de uma partição grande está vazia, mas a de uma partição pequena está cheia, como acontece nas partições 1 e 3 da Figura 4-2(a). Aqui, os _jobs_ pequenos têm de esperar para entrar na memória, mesmo havendo muita memória livre.

- Uma organização alternativa é manter uma única fila, como na Figura 4-2(b). Quando uma partição fica livre, o job mais próximo do início da fila, e que caiba na partição vazia, poderia ser carregado nessa partição e executado. Como é indesejável desperdiçar uma partição grande com um job pequeno, uma estratégia diferente é, quando uma partição ficar livre, pesquisar a fila de entrada inteira e escolher o maior job que caiba nela.

### Realocação e proteção

- A multiprogramação introduz dois problemas básicos que devem ser resolvidos: realocação e proteção. Veja a Figura 4-2. A partir da figura fica claro que diferentes tarefas serão executadas em diferentes endereços. Quando um programa é ligado (isto é, o programa principal, as funções escritas pelo usuário e as funções de biblioteca são combinados em um único espaço de endereçamento), o ligador deve saber em que endereço o programa começará na memória.

> Nos sistemas multiusuário, é altamente indesejável permitir que os processos leiam e escrevam na memória pertencente a outros usuários.

- Uma solução alternativa para os problemas de realocação e proteção é fornecer dois registradores de hardware especiais, chamados de **base** e **limite**. Quando um processo é escalonado, o registrador de base é carregado com o endereço do início de sua partição e o registrador de limite é carregado com o tamanho dessa partição. Todo endereço de memória gerado tem o conteúdo do registrador de base automaticamente somado a ele, antes de ser enviado para a memória. Assim, se o registrador de base contém o valor 100K, uma instrução CALL 100 é efetivamente transformada em uma instrução CALL 100K + 100, sem que a instrução em si seja modificada. Os endereços também são verificados em relação ao registrador de limite para garantir que não tentem endereçar memória fora da partição corrente. O hardware protege os registradores de base e de limite para impedir que programas de usuário os modifiquem.

> Uma desvantagem desse esquema é a necessidade de efetuar uma adição e uma comparação em cada referência de memória. As comparações podem ser feitas rapidamente, mas as adições são lentas, devido ao tempo de propagação do transporte, a não ser que sejam usados circuitos de adição especiais.

## Swapping

Com um sistema de lotes, organizar a memória em partições fixas é simples e eficiente. Cada job é carregado em uma partição quando chega no começo da fila. O job permanece na memória até que tenha terminado. Contanto que jobs suficientes possam ser mantidos em memória para conservar a CPU ocupada o tempo todo, não há porque usar algo mais complicado.

> Com sistemas de compartilhamento de tempo a situação é diferente. Às vezes, não há memória principal suficiente para conter todos os processos correntemente ativos, de modo que os processos excedentes devem ser mantidos no disco e trazidos para execução dinamicamente.

- `swapping` -> consiste em trazer cada processo em sua totalidade, executá-lo por algum tempo e, então, colocá-lo de volta no disco

- `memória virtual` -> permite que os programas sejam executados mesmo quando estão apenas parcialmente na memória principal

- O funcionamento de um sistema de swapping está ilustrado na Figura 4-3. Inicialmente, apenas o processo A está na memória. Então, os processos B e C são criados ou recuperados do disco. Na Figura 4-3(d), A é enviado para o disco. Então, D entra e B sai. Finalmente, A entra outra vez. Como A está agora em um local diferente, os endereços contidos nele devem ser realocados, ou pelo software, quando ele é colocado na memória, ou (mais provavelmente) pelo hardware, durante a execução do programa.

> A principal diferença entre as partições fixas da Figura 4-2 e as partições variáveis da Figura 4-3 é que, nestas, o número, a posição e o tamanho das partições variam dinamicamente à medida que os processos entram e saem, ao passo que, nas primeiras, as partições são fixas. A flexibilidade de não estar vinculado a uma determinada partição, que pode ser grande ou pequena demais, melhora a utilização da memória, mas também complica a alocação e a liberação da memória, assim como seu monitoramento.

![Scrennshot](imgs/fig4-3.png "fig4-3")

- Quando o _swapping_ cria várias lacunas na memória, é possível combiná-las em apenas uma lacuna grande, movendo todos os processos o mais para baixo possível. Essa técnica é conhecida como **compactação de memória**. Normalmente ela não é feita porque exige muito tempo de CPU.

- Um ponto que merece ser considerado é a quantidade de memória que deve ser alocada para um processo quando ele é criado ou recuperado do disco. Se os processos são criados com um tamanho fixo que nunca muda, então a alocação é simples: o sistema operacional aloca exatamente o que é necessário, nem mais nem menos.

- Entretanto, se os segmentos de dados dos processos podem crescer, por exemplo, pela alocação dinâmica de memória a partir de um _heap_, se houver uma lacuna adjacente ao processo, ela poderá ser alocada e o processo poderá crescer utilizando a lacuna.

> Se a expectativa for de que a maioria dos processos crescerá quando executados, provavelmente será uma boa idéia alocar um pouco de memória extra, quando um processo for colocado ou movido da memória, para reduzir a sobrecarga associada à movimentação ou _swapping_ de processos que não cabem mais em sua memória alocada.

![Scrennshot](imgs/fig4-4.png "fig4-4")

- Se os processos puderem ter dois segmentos em crescimento, por exemplo, o segmento de dados sendo usado como _heap_ para variáveis alocadas e liberadas dinamicamente e um segmento de pilha para as variáveis locais e endereços de retorno, sugere-se uma organização alternativa, a saber, a da Figura 4-4(b).

- Nessa figura, vemos que cada processo ilustrado tem uma pilha, no início de sua memória alocada, que está crescendo para baixo, e um segmento de dados imediatamente após o texto do programa, que está crescendo para cima. A memória entre eles pode ser usada por qualquer um dos dois segmentos. Se ela acabar, um dos dois processos terá de ser movido para uma lacuna com espaço suficiente, sendo retirado da memória até que uma lacuna grande o bastante possa ser criada, ou ser eliminado.

### Gerenciamento de memória com mapas de bits

- Quando a memória é atribuída dinamicamente, o sistema operacional precisa gerenciá-la. Em termos gerais, há duas maneiras de monitorar a utilização da memória: **mapas de bits** e **listas de regiões livres**.

- `mapa de bits` -> A memória é dividida em unidades de alocação, talvez tão pequenas quanto algumas palavras e talvez tão grandes quanto vários quilobytes. Há um bit no mapa de bits, correspondendo a cada unidade de alocação, que é 0 se a unidade estiver livre e 1 se estiver ocupada (ou vice-versa). A Figura 4-5 mostra parte da memória e o mapa de bits correspondente.

![Scrennshot](imgs/fig4-5.png "fig4-5")

> Um mapa de bits proporciona uma maneira simples de monitorar palavras de memória em uma quantidade fixa de memória, pois o tamanho do mapa de bits depende apenas do tamanho da memória e da unidade de alocação.

> O principal problema disso é que, quando for decidido trazer um processo de _k_ unidades para a memória, o gerenciador de memória deverá pesquisar o mapa de bits para encontrar uma sequência de _k_ bits em 0 consecutivos no mapa.

### Gerenciamento de memória com listas encadeadas

- Outra maneira de monitorar a memória é manter uma lista encadeada de segmentos de memória alocados e livres, onde um segmento é um processo ou uma lacuna entre dois processos. A memória da Figura 4-5(a) está representada na Figura 4-5(c) como uma lista encadeada de segmentos.

- **Possui quatro combinações**
  - `Figura 4-6(a)` -> atualizar a lista exige substituir um P por um L.
  - `Figura 4-6(b)` e também `Figura 4-6(c)` -> duas entradas são aglutinadas em uma e a lista se torna uma única entrada mais curta.
  - `Figura 4-6(d)` -> três entradas são aglutinadas e dois itens são removidos da lista.

> Como a entrada da tabela de processos referente ao processo que está terminando normalmente apontará para a entrada na lista do próprio processo, pode ser mais conveniente ter uma lista duplamente encadeada, em vez da lista encadeada simples da Figura 4-5(c).

![Scrennshot](imgs/fig4-6.png "fig4-6")

- Quando os processos e lacunas são mantidos em uma lista ordenada pelo endereço, vários algoritmos podem ser usados para alocar memória para um processo recentemente criado (ou para um processo já existente que esteja sendo sofrendo swap do disco para a memória).
  - `o primeiro que couber (first fit)` -> O gerenciador de processos percorre toda a lista de segmentos até encontrar uma lacuna que seja grande o suficiente, algoritmo rápido, pois pesquisa o mínimo possível.
  - `o próximo que melhor couber (next fit)` -> procura até encontrar uma lacuna conveniente e memoriza essa posição. Possui desempenho pior que **o primeiro que couber (first fit)**.
  - `o que melhor couber (best fit)` -> pesquisa a lista inteira e pega a menor lacuna que seja adequada. Algoritmo mais lento, pois precisa pesquisar a lista inteira sempre que é chamado. Gera lacunas maiores.
  - `o que pior couber (worst fit)` -> Pega sempre a maior lacuna disponível, de modo que a lacuna dividida será grande o bastante para ser útil. Não é um bom algoritmo.

> Com uma lista de lacunas ordenada pelo tamanho, os algoritmos do o _primeiro que couber_ e do _o que melhor couber_ são igualmente rápidos e o algoritmo do _o próximo que couber_ é inútil.

- Um outro algoritmo de alocação é o do `o que mais rápido couber (quick fit)`, que mantém listas separadas para alguns dos tamanhos mais comuns solicitados.

> Com o algoritmo do _o que mais rápido couber_, encontrar uma lacuna do tamanho exigido é extremamente rápido, mas ele tem a mesma desvantagem de todos os esquemas que ordenam pelo tamanho da lacuna; a saber, quando um processo termina ou é transferido para o disco, é dispendioso localizar seus vizinhos para ver se é possível aglutinar lacunas. Se a aglutinação não for feita, a memória se fragmentará rapidamente em um grande número de lacunas pequenas, nas quais nenhum processo caberá.

## Memória virtual

A idéia básica por trás da memória virtual é que o tamanho combinado do programa, dos dados e da pilha pode exceder a quantidade de memória física disponível para eles. O sistema operacional mantém na memória principal as partes do programa correntemente em uso e o restante no disco.

### Paginação

- A maioria dos sistemas de memória virtual usa uma técnica chamada **paginação**. Em qualquer computador, existe um conjunto de endereços de memória que os programas podem gerar. Quando um programa usa uma instrução como `MOV REG,1000` ele faz isso para copiar o conteúdo do endereço de memória 1000 em REG (ou vice-versa, dependendo do computador). Os endereços podem ser gerados usando-se indexação, registradores de base, registradores de segmento e outras maneiras.

![Scrennshot](imgs/fig4-7.png "fig4-7")

> Quando é usada memória virtual, os endereços virtuais não vão diretamente para o barramento da memória. Em vez disso, eles vão para uma **MMU** (**Memory Management Unit** – unidade de gerenciamento de memória) que faz o mapeamento dos endereços virtuais em endereços físicos de memória, como ilustrado na Figura 4-7.

![Scrennshot](imgs/fig4-8.png "fig4-8")

- O espaço de endereçamento virtual é dividido em unidades chamadas **páginas**. As unidades correspondentes na memória física são chamadas de **quadros de página**.

> As páginas e os quadros de página têm sempre o mesmo tamanho.

- Figura 4-8
  - `32 KB` de memória física
  - `64 KB` de espaço de endereçamento virtual
  - `16` paginas virtuais
  - `8` quadros de página

> As transferências entre a memória RAM e o disco são sempre feitas em unidades de uma página.

- Como temos apenas oito quadros de página, apenas oito páginas virtuais da Figura 4-8 são mapeadas na memória física. As outras, mostradas como um X na figura, não são mapeadas. No hardware real, um **bit presente/ausente** monitora quais páginas estão fisicamente presentes na memória.

### Tabelas de página

![Scrennshot](imgs/fig4-9.png "fig4-9")

> endereço virtual, 8196 (0010000000000100, em binário)

> com 12 bits para o deslocamento, é possivel endereçar todos os 4096 bytes dentro de uma página

- **Problemas**

1. A tabela de páginas pode ser extremamente grande.
2. O mapeamento deve ser rápido.

> Solução para problema 1 -> Tabelas de página multinível

## Algoritmos de substituição de página

Quando ocorre uma falta de página, o sistema operacional precisa escolher uma página para remover da memória, para liberar espaço para a página que precisa ser trazida. Se a página a ser removida tiver sido modificada enquanto estava na memória, ela deverá ser escrita no disco para atualizar sua cópia no disco.

> Semelhante quando a cache esta cheia e precisa escolher algum bloco para remover

### O algoritmo de substituição de página ótimo

- Uma dessas páginas será referenciada na próxima instrução (a página que contém essa instrução). Eventualmente, as outras páginas só serão referenciadas daqui a 10, 100 ou talvez 1000 instruções. Cada página pode ser rotulada com o número de instruções que serão executadas antes que a página seja referenciada pela primeira vez.

> Problema: o sistema operacional não tem como saber quando cada uma das páginas será referenciada no futuro

- Para permitir que o sistema operacional reúna estatísticas úteis a respeito de quais páginas estão sendo utilizadas e quais não, a maioria dos computadores com memória virtual tem dois bits de status associados a cada página. O bit R é ativado quando a página é referenciada (lida ou escrita). O bit M é ativado quando a página é escrita (isto é, modificada).

- Quando ocorre uma falta de página, o sistema operacional inspeciona todas as páginas e as divide em quatro categorias, baseadas nos valores correntes de seus bits R e M:

> Classe 0: não referenciada, não modificada.
>
> Classe 1: não referenciada, modificada.
>
> Classe 2: referenciada, não modificada.
>
> Classe 3: referenciada, modificada.

`O algoritmo NRU (Not Recently Used – não utilizada recentemente) remove aleatoriamente uma página da classe não-vazia de numeração mais baixa.`

### O algoritmo de substituição de página FIFO (primeira a entrar, primeira a sair)

- O sistema operacional mantém uma lista de todas as páginas correntemente na memória, com a página que está no início da lista sendo a mais antiga e a página que está no fim, sendo a que chegou mais recentemente.

> Problema -> pode remover qualquer coisa

### O algoritmo de substituição de página segunda chance

- Uma modificação simples no algoritmo FIFO, que evita o problema de jogar fora uma página muito utilizada, é inspecionar o bit R da página mais antiga. Se ele for 0, a página é antiga e não utilizada; portanto, é substituída imediatamente. Se o bit R é 1, o bit é zerado, a página é colocada no final da lista de páginas e seu tempo de carga é atualizado como se ela tivesse acabado de chegar na memória. Então, a pesquisa continua.

![Scrennshot](imgs/fig4-14.png "fig4-14")

> Ineficiente

### O algoritmo do relógio para substituição de página

- Um ponteiro aponta para a página mais antiga.

![Scrennshot](imgs/fig4-15.png "fig4-15")

> Quando ocorre uma falta de página, a página que está sendo apontada pelo ponteiro é inspecionada. Se seu bit R for 0, a página será substituída, a nova página será inserida no relógio em seu lugar e o ponteiro avançará uma posição. Se R for 1, ele será zerado e o ponteiro avançará para a próxima página. Esse processo se repete até que seja encontrada uma página com R = 0.

### O algoritmo de substituição de página LRU (menos recentemente utilizada)

- Uma boa aproximação do algoritmo ótimo é baseada na observação de que as páginas que foram muito utilizadas nas últimas instruções provavelmente continuarão a ser muito usadas nas seguintes. Inversamente, as páginas que não foram utilizadas por muito tempo provavelmente continuarão sem uso por mais tempo. Essa idéia sugere um algoritmo realizável: quando ocorrer uma falta de página, descartar a página que não foi utilizada por mais tempo. Essa estratégia é chamada de paginação LRU (Least Recently Used – menos recentemente utilizada).

> Não é computacionalmente barato. Para implementar o algoritmo LRU completamente, é necessário manter uma lista encadeada de todas as páginas na memória, com a página mais recentemente usada no início e a página menos recentemente usada no final. A dificuldade é que a lista deve ser atualizada a cada referência de memória. Encontrar uma página na lista, excluí-la e depois movê-la para o início da lista é uma operação muito demorada, mesmo em hardware (supondo que esse hardware possa ser construído).

## Segmentação

- A memória virtual discutida até aqui é unidimensional, pois os endereços virtuais vão de 0 até algum endereço máximo, um endereço após o outro. Para muitos problemas, ter dois ou mais espaços de endereçamento virtuais separados pode ser muito melhor do que ter apenas um.

![Scrennshot](imgs/fig4-22.png "fig4-22")

- Como cada segmento constitui um espaço de endereçamento separado, diferentes segmentos podem aumentar ou diminuir independentemente, sem afetar uns aos outros. Se uma pilha em determinado segmento precisa de mais espaço de endereçamento para crescer, ela pode tê-lo, pois não há mais nada em seu espaço de endereçamento para colidir.

![Scrennshot](imgs/fig4-23.png "fig4-23")

### Implementação da segmentação pura

- A implementação da segmentação difere da paginação de uma maneira fundamental: as páginas têm tamanho fixo e os segmentos, não. A Figura 4-24(a) mostra um exemplo de memória física contendo inicialmente cinco segmentos. Agora, considere o que acontece se o segmento 1 é eliminado e o segmento 7, que é menor, for colocado em seu lugar. Chegamos à configuração de memória da Figura 4-24(b). Entre o segmento 7 e o segmento 2 existe uma área não utilizada - isto é, uma lacuna. Então, o segmento 4 é substituído pelo segmento 5, como na Figura 4-24(c), e o segmento 3 é substituído pelo segmento 6, como na Figura 4-24(d). Depois que o sistema tiver executado por algum tempo, a memória será dividida em várias porções, algumas contendo segmentos e outras contendo lacunas. Esse fenômeno, chamado de **_checkboarding_** (formação de um tabuleiro de xadrez) ou **fragmentação externa**, desperdiça memória nas lacunas. Isso pode ser tratado com compactação, como se vê na Figura 4-24(e).

![Scrennshot](imgs/fig4-24.png "fig4-24")

## Visão geral do gerenciador de processos do Minix 3

- O gerenciamento de memória no MINIX 3 é simples: não se utiliza paginação, também não faz _swapping_.

> O código do swapping está disponível no código-fonte completo e poderia ser ativado para fazer o MINIX 3 trabalhar em um sistema com limitação de memória física.

> Na prática, as memórias são tão grandes atualmente que raramente o swapping é necessário.

- O gerenciador de processos manipula as chamadas de sistema relacionadas ao gerenciamento de processos. Dessas, algumas estão intimamente envolvidas com o gerenciamento de memória. As chamadas fork, exec e brk estão nessa categoria.

> PM -> **_process manager_** -> **gerenciador de processos**

- O PM mantém uma lista de lacunas ordenadas pelo endereço numérico de memória. Quando é necessária memória, seja devido a uma chamada de sistema fork ou exec, a lista de lacunas é pesquisada usando o algoritmo do primeiro que couber, em busca de uma lacuna que seja suficientemente grande. Sem swapping, o processo carregado em memória permanece exatamente no mesmo lugar durante sua execução inteira. Ele nunca é movido para outro lugar na memória nem sua área de memória alocada jamais aumenta ou diminui.

> O PM não faz parte do núcleo. Em vez disso, ele é um processo executado em espaço de usuário e se comunica com o núcleo por meio do mecanismo de mensagens padrão. A posição do PM aparece na Figura [2-29](https://github.com/danieldiv/minix/wiki/3-Processos-no-Minix).

- Retirar o gerenciador de processos do núcleo é um exemplo da separação de **política** e **mecanismo**.

> As decisões sobre qual processo será carregado na memória, e onde (política), são tomadas pelo PM. A configuração real dos mapas de memória dos processos (mecanismo) é feita pela tarefa de sistema dentro do núcleo. Essa divisão torna relativamente fácil alterar a política de gerenciamento de memória (algoritmos etc.) sem ter de modificar as camadas inferiores do sistema operacional.

### Layout da memória

- Os programas do MINIX 3 podem ser compilados para usar os **espaços I** (instruções-código) **e D** (dados e pilha) **combinados**, nos quais todas as partes do processo (texto, dados e pilha) compartilham um bloco de memória alocado e liberado como uma unidade. Esse era o padrão da versão original do MINIX. No MINIX 3, entretanto, o padrão é compilar programas para usar **espaços I e D separados**.

- No MINIX 3, a memória de operação é alocada em duas ocasiões

1. quando um processo executa um `fork`, é alocada a quantidade de memória necessária pelo filho.
2. quando um processo altera sua imagem de memória por meio da chamada de sistema `exec`, o espaço ocupado pela imagem antiga retorna como uma lacuna para a lista de regiões livres e memória é alocada para a nova imagem.

> A nova imagem pode estar em uma parte da memória diferente da memória liberada. Sua localização dependerá de onde for encontrada uma lacuna adequada. Memória também é liberada quando um processo termina, seja saindo ou sendo eliminado por um sinal.

- Há um terceiro caso: um processo de sistema pode solicitar memória para seu próprio uso; por exemplo, o driver de memória pode solicitar memória para o disco de RAM. Isso só pode acontecer durante a inicialização do sistema.

![Scrennshot](imgs/fig4-30.png "fig4-30")

> Pode ter uma possível condição de erro pelo fato de não haver memória suficiente para executar uma operação exec

> O que foi dito até aqui se aplica aos programas que foram compilados com os espaços I e D combinados. Os programas com espaços I e D separados tiram proveito de um modo de gerenciamento de memória melhorado, chamado **texto compartilhado**.

- A Figura 4-31 mostra como um programa é armazenado como um arquivo de disco e como isso é transferido para o layout de memória interno de um processo do MINIX 3. O cabeçalho no arquivo de disco contém informações sobre os tamanhos das diferentes partes da imagem, assim como o tamanho total. No cabeçalho de um programa com espaços I e D comuns, um campo especifica o tamanho total das partes referentes ao texto (código) e aos dados; essas partes são copiadas diretamente na imagem da memória.

![Scrennshot](imgs/fig4-31.png "fig4-31")

### Processos na memória

> src/ = src/minix

- A tabela de processos do PM é chamada mproc e sua definição é dada em `src/servers/pm/mproc.h`

- O campo mais importante é o `array mp_seg`, que tem três entradas, para os segmentos de texto, de dados e de pilha respectivamente.

> Cada entrada é uma estrutura contendo o endereço virtual, o endereço físico e o tamanho do segmento, todos medidos em clicks, em vez de bytes. O tamanho de um click depende da implementação. Nas primeiras versões do MINIX ele era de 256 bytes. Para o MINIX 3 ele tem 1024 bytes.

![Scrennshot](imgs/fig4-33.png "fig4-33")

![Scrennshot](imgs/fig4-34.png "fig4-34")

**Texto compartilhado**

- O conteúdo das áreas de dados e de pilha pertencentes a um processo pode mudar à medida que o processo executa, mas o texto (código) não muda. É comum vários processos estarem executando cópias do mesmo programa; por exemplo, vários usuários podem estar executando o mesmo shell. A eficiência da memória melhora com o uso de **texto compartilhado**. Quando a operação exec está para instanciar um processo, ela abre o arquivo que contém a imagem de disco do programa a ser carregado e lê seu cabeçalho. Se o processo usa espaços I e D separados, é feita uma pesquisa dos campos _mp_dev_, _mp_ino_ e _mp_ctime_ em cada entrada de _mproc_.

> Esses campos contêm os números de dispositivo e _i-nodes_ e os estados das imagens que estão sendo executadas por outros processos. Se for encontrado na memória um processo executando o mesmo programa que está para ser carregado, não há necessidade de alocar memória para outra cópia do texto.

### As chamadas de sistema FORK, EXIT e WAIT

- Quando processos são criados ou destruídos, memória deve ser alocada ou liberada. Além disso, a tabela de processos deve ser atualizada, incluindo as partes mantidas pelo núcleo e pelo sistema de arquivos. O gerenciador de processos coordena toda essa atividade. A criação de processos é feita por `fork` e executada na série de etapas mostradas na Figura 4-36.

![Scrennshot](imgs/fig4-36.png "fig4-36")

> Um processo que saiu ou foi eliminado, mas cujo pai (ainda) não executou uma operação wait para ele, entra em uma espécie de animação suspensa, às vezes conhecida como **estado zumbi**

- Quando o pai finalmente executa a operação wait, a entrada da tabela de processos é liberada e o sistema de arquivos e o núcleo são informados.

### A chamada de sistema EXEC

- Quando um comando é digitado no terminal, o _shell_ cria um novo processo, o qual executa então o comando solicitado. Seria possível ter uma única chamada de sistema para executar as operações fork e exec simultaneamente, mas elas foram fornecidas como duas chamadas distintas por um motivo muito bom: facilitar a implementação de redirecionamento de E/S. Quando o _shell_ cria um outro processo, se a entrada padrão é redirecionada, o filho a fecha e, então, abre uma nova entrada padrão, antes de executar o comando. Dessa maneira, o processo recentemente iniciado herda a entrada padrão redirecionada. A saída padrão é tratada da mesma maneira.

> Exec é a chamada de sistema mais complexa no MINIX 3. Ela precisa substituir a imagem de memória corrente por uma nova, incluindo a configuração de uma nova pilha. Evidentemente, a nova imagem deve ser um arquivo binário executável.

## Imagens Livro Tanenbaum

- Figura 4-1 -> pag 350
- Figura 4-2 -> pag 351
- Figura 4-3 -> pag 354
- Figura 4-4 -> pag 355
- Figura 4-5 -> pag 356
- Figura 4-6 -> pag 356
- Figura 4-7 -> pag 359
- Figura 4-8 -> pag 360
- Figura 4-9 -> pag 362
- Figura 4-14 -> pag 373
- Figura 4-15 -> pag 373
- Figura 4-22 -> pag 385
- Figura 4-23 -> pag 386
- Figura 4-24 -> pag 387
- Figura 4-30 -> pag 393
- Figura 4-31 -> pag 395
- Figura 4-33 -> pag 399
- Figura 4-34 -> pag 400

</div>
