<div align="justify">
  # Visão geral dos processos no Minix 3

Ao contrário do UNIX, cujo núcleo é um programa monolítico e não dividido em módulos, o MINIX 3 é uma coleção de processos que se comunicam entre si e também com processos de usuário, utilizando uma única primitiva de comunicação entre processos - a passagem de mensagens. Esse projeto proporciona uma estrutura mais flexível e modular, tornando fácil, por exemplo, substituir o sistema de arquivos inteiro por outro completamente diferente, sem nem mesmo precisar recompilar o núcleo.

## A estrutura interna do MINIX 3

- O MINIX 3 é estruturado em quatro camadas, cada uma executando uma função bem-definida. As quatro camadas estão ilustradas na Figura 2-29.

![Scrennshot](imgs/fig2-29.png "fig2-29")

Conforme a Figura 2-29:

 <ol>
 <strong>
    <li>
      Núcleo
    </li>
  </strong>
  <p align="justify">
    Camada responsável por tratar serviços de "baixo nível" para o funcionamento do SO. O <strong>Núcleo</strong> é reposável pelo escalonamentos de processos, gerência de estado de cada processo (Pronto, Em Execução ou Bloqueado). É no <strong>Núcleo</strong> onde ocorre os processos de I/O (Input/Output) e as instruções <i>Traps</i> - em processadores modernos, é exigido o uso de instruções privilegiadas do <code>Modo Núcleo</code> para fazer interrupões. Nele acontece toda a manipulção e a transição de menssagens entre processos (Pipes). É importante ressaltar que o tratamento de menssagens exige localizar os buffers de envio e recepção na memória física e copiar bytes do remetente para o destinatário.<br>
    A <strong>Tarefa de Relógio</strong> é como se fosse um <i>Driver</i>, pois se comunica com o Hardware, onde é gerado sinais de temporização. Entretanto, essa tarefa não é acessível a nível de usuário. A comunião é feita apenas com o <strong>Núcleo</strong>.
    <i>Drivers</i> e <i>Serviços de Servidor</i> necessitam de um ponte direta com o <strong>Núcleo</strong>. O papel da parte de <strong>Tarefa de Sistema</strong> é criar esta ponte privilegiada para comunicação, permitindo assim, ler e escrever em portas de E/S, copiar dados entre espaços de endereçamento e etc.
  </p>

> Grande parte do `Modo Núcleo` é escrito em _Linguagem C_. Contudo, as partes que trabalham diretamente com o Hardware - baixo nível - como interrupções, chaveamento de processos, endereçamento de memória e MMU, são escritos em <i>Assembly</i>.
  
  
  <strong>
  <li>
      Drivers de Dispositivo:
    </li>
  </strong>
  
  A camada de _Drivers_ tem o privilégio total de acesso ao **Núcleo** por meio das _Tarefas de Sistema_. É dessa forma que, cada tipo de dispositivo, incluindo discos, impressoras, terminais(TTY) e interfaces de rede se comunicam com o Hardware. Se outros dispositivos de I/O estiverem presentes, também será necessário um driver para cada um deles. Os _drivers_ de dispositivo também podem fazer outras chamadas de núcleo, como solicitar que dados lidos recentemente sejam copiados para o espaço de endereçamento de um processo diferente.
> A camada 1 e 2 são dependentes, para que as camadas acima funcionem corretamente. Por isso, as duas juntas formam  o **KERNEL**.
  
   <strong>
  <li>
      Processos de Servidor:
    </li>
  </strong>

  Esta camada é a responsável por toda a parte de gerenciamento de requisicões da camada de usuário. É ela que fornece os serviços não visíveis que são úteis para os processos de usuário. Como _Gerenciamento de Processos (PM – Process Manager)_ - executa todas as chamadas de sistema do MINIX 3 que envolvem iniciar ou interromper a execução de processo, como fork, exec e exit, assim como chamadas de sistema relacionadas a sinais, como alarm e kill, que podem alterar o estado de execução de um processo -, _Sistema de Arquivos (FS – File System)_ - executa todas as chamadas de sistema de arquivo, como read, mount e chdir. O _Servidor de Informações (IS – Information Server)_ trata de tarefas como, fornecer informações de depuração e status sobre outros drivers e servidores. Há outros tipos de servidor, como o _Servidor de Rede_ - não podem fazer operações de I/O diretamente, mas podem se comunicar com drivers para solicitá-las.

  > A camada de Servidores é de grande importância, uma vez que ela é vísivel a nível de usuário e permite fazer ligaões com as camadas de baixo.

   <strong>
  <li>
      Processos de Usuário:
    </li>
  </strong>
  
  Na quarta e ultima camada, que é a de mais "alto nível", temos todos os programas que, para funcionarem, utilizam os serviços fornecidos pela camada de Servidor. Programas como o intepretador de comando - no caso do Minix, é o Shell -, editores de texto, compiladores (cc, gcc, g++, perl, python...etc) entre outros programas executvéis a nível de usuário.
  Normalmente, um sistema em execução tem alguns processos que são ativados quando o sistema é inicializado e que são executados eternamente. Um deles é o _Init_, que estará explicado de forma completa nos tópicos abaixo. Além do _init_, muitos outros processos poderão estar em *segundo plano*, estes processos são os *Daemons*. Um bom exemplo de *Deamon* é um processo que espera dados da rede.

  > Somente o usuário ROOT(Admin) tem acesso "total" para fazer manipulações nas camadas inferiores, por meio dos *servidores* da camada 3.
  </ol>
  

  Após entender a função de cada uma das camadas, é evidente que o Minix 3 é um Sistema Operacional de acesso hierárquico. Assim, podemos fazer algumas conclusões:
  * As três camadas acima do núcleo poderiam ser consideradas como uma só, pois o núcleo trata de todas elas fundamentalmente da mesma maneira. Cada uma delas está limitada às instruções do modo usuário e tem seu escalonamento feito pelo núcleo. Nenhuma delas pode acessar I/O diretamente. Além disso, nenhuma delas pode acessar memória fora dos seus próprio segmentos.
  * Existe uma hierárquia de privilégio para poder acessar o **Núcleo**. Os processos da camada 2 têm a maioria dos privilégios, os da camada 3 têm alguns e os da camada 4 não têm nenhum privilégio especial.
  * É importante saber a diferença entre chamadas de núcleo e chamadas de sistema.
    * As chamadas de núcleo são funções de baixo nível fornecidas pela **Tarefa de sistema** para permitir que os *drivers* e servidores realizem seu trabalho.
    * As chamadas de sistema no padrão POSIX como *read, fork e unlink*, são chamadas de alto nível e estão disponíveis para programas de usuário na camada 4.

## Gerenciamento de processos no MINIX 3

- No MINIX 3, os processos seguem o modelo genérico de processo descrito na [Página 2](https://github.com/danieldiv/minix/wiki/2-Processos). Os processos podem criar subprocessos, os quais, por sua vez, podem criar outros subprocessos, produzindo uma árvore de processos. Na verdade, todos os processos de usuário no sistema inteiro fazem parte de uma única árvore, com _init_ (veja Figura 2-29) na raiz. Os servidores e os _drivers_ de dispositivo são um caso especial já que alguns deles devem ser executados antes de qualquer processo de usuário e mesmo do processo _init_.

## Um pouco sobre a inicialização do MINIX 3

- A inicialização não é uma operação simples. As operações que estão nos domínios do driver de disco e do sistema de arquivos devem ser executadas pelo programa de _boot_ antes que essas partes do sistema estejam ativas. Uma vez terminada a operação de carregamento, o núcleo começa a ser executado.

- Durante sua fase de inicialização, o núcleo inicia as tarefas de sistema e de relógio e depois o gerenciador de processos e o sistema de arquivos. O gerenciador de processos e o sistema de arquivos cooperam então na inicialização de outros servidores e _drivers_ que fazem parte da imagem de _boot_. Quando todos eles tiverem sido executados e inicializados, serão bloqueados, na espera de algo para fazer. O escalonamento do MINIX 3 é baseado em prioridade. Somente quando todas as tarefas, _drivers_ e servidores carregados na imagem de _boot_ tiverem sido bloqueados é que _init_, o primeiro processo de usuário, será executado. Os componentes de sistema carregados com a imagem de _boot_ ou durante a inicialização aparecem na Figura 2-30.

## Inicialização da árvore de processos

- **Init** é o primeiro processo de usuário e o último processo carregado como parte da imagem de _boot_. Você poderia pensar que o princípio da construção de uma árvore de processos, como a da Figura 1-5, acontece quando _init_ começa a ser executado. Bem, não exatamente. Isso seria verdade em um sistema operacional convencional, mas o MINIX 3 é diferente.

![Scrennshot](imgs/fig1-5.png "fig1-5")

- Primeiramente, já existem vários processos de sistema em execução quando _init_ começa a executar. As tarefas _CLOCK_ e _SYSTEM_ executadas dentro do núcleo são processos exclusivos, invisíveis fora do núcleo. Elas não recebem PIDs e não são consideradas parte de nenhuma árvore de processos. O gerenciador de processos é o primeiro processo a ser executado no espaço de usuário; ele recebe o PID 0 e não é filho nem pai de nenhum outro processo.

![Scrennshot](imgs/fig2-30.png "fig2-30")

- O servidor de reencarnação se torna pai de todos os outros processos iniciados a partir da imagem de _boot_ (por exemplo, os drivers e servidores). A lógica disso é que o servidor de reencarnação é o processo que deve ser informado se qualquer um deles precisar ser reiniciado.

- Mesmo depois que _init_ começa a ser executado, existem diferenças entre a maneira como uma árvore de processos é construída no MINIX 3 e na forma convencional. Em um sistema do tipo UNIX, o programa _init_ recebe o PID 1 e mesmo que _init_ não seja o primeiro processo a ser executado, o PID 1 tradicional é reservado para ele no MINIX 3. Assim como acontece em todos os processos de espaço de usuário na imagem de boot (exceto o gerenciador de processos), _init_ se torna um dos filhos do servidor de reencarnação. Assim como em um sistema tipo UNIX padrão, _init_ executa primeiro o script de shell **/etc/rc**.

> exceto quanto às tarefas compiladas no núcleo e o gerenciador de processos, todos os processos, tanto de sistema como de usuário, formam uma árvore. Mas, ao contrário da árvore de processos de um sistema UNIX convencional, _init_ não está na raiz da árvore e a estrutura da árvore não permite que se determine a ordem em que os processos de sistema foram iniciados.

### Chamadas de sistema

- As duas principais chamadas de sistema do MINIX 3 para gerenciamento de processos são fork e exec

- `Fork` -> Fork é a única maneira de criar um novo processo
- `Exec` -> Exec permite que um processo execute um programa especificado

> Quando um programa é executado, ele recebe uma parte da memória, cujo tamanho é especificado no cabeçalho do arquivo do programa. Ele mantém essa quantidade de memória durante toda sua execução, embora a distribuição entre segmento de dados, segmento de pilha e zonas não utilizadas possa variar quando o processo é executado.

> Todas as informações sobre um processo são mantidas na tabela de processos, que é dividida entre o núcleo, o gerenciador de processos e o sistema de arquivos, cada um dos quais tendo os campos necessários.

## Escalonamento de processos no MINIX 3

- O sistema de interrupções é o que mantém um sistema operacional multiprogramado em funcionamento. Os processos são bloqueados quando fazem requisições de E/S, permitindo que outros processos sejam executados. Quando a operação de E/S é finalizada, o processo em execução corrente é interrompido pelo disco, pelo teclado ou por outro hardware. O relógio também gera interrupções, utilizadas para garantir que um processo de usuário que está em execução, e que não solicita requisições de E/S entrada, libere a CPU para dar a outros processos a chance de executar. É tarefa da camada inferior do MINIX 3 ocultar essas interrupções, transformando-as em mensagens. No que diz respeito aos processos, quando um dispositivo de E/S completa uma operação, ele envia uma mensagem para algum processo, despertando-o e tornando-o apto a executar.

- O escalonador do MINIX 3 utiliza um sistema de filas de múltiplos níveis. São definidas 16 filas, embora seja fácil modificá-lo para usar mais ou menos filas. A fila de prioridade mais baixa é usada apenas pelo processo **IDLE**, `que é executado quando não há mais nada para fazer`. Por padrão, os processos de usuário começam em uma fila vários níveis acima da mais baixa.

```
  1.  tarefas normalmente possuem prioridade mais alta
  2.  drivers em seguida
  3.  servidores abaixo dos drivers
  4.  processos de usuário por último
```

> um processo de usuário não será executado a menos que todos os processos de sistema não tenham nada para fazer e, um processo de sistema não pode ser impedido de executar por um processo de usuário

> Se nenhum processo estiver pronto, o processo especial _IDLE_ é escolhido para executar. Isso põe a CPU em um modo de baixa energia até que ocorra a próxima interrupção

## Organização do código-fonte do MINIX 3

> include/ = src/minix/include/

```
O diretório include/ contém diversos arquivos de cabeçalho padrão do POSIX.
Alguns subdiretórios:

sys/ – arquivos de cabeçalho adicionais do POSIX.
minix/ – arquivos de cabeçalho utilizados pelo sistema operacional MINIX 3.
```

> src/ = src/minix/

```
Além de src/include/, o diretório src/ contêm três outros subdiretórios
importantes com código-fonte do sistema operacional:

kernel/ – camada 1 (escalonador, mensagens, tarefas de relógio e de sistema).
drivers/ – camada 2 (drivers de dispositivo para disco, console, impressora etc.).
servers/ – camada 3 (gerenciador de processos, sistema de arquivos, outros servidores).
```

### Diretorios

- `src/servers/` -> contém o código-fonte do programa _init_ e do servidor de reencarnação, rs, ambos partes fundamentais de um sistema MINIX 3 funcional

- `src/drivers/` -> / têm os códigos-fonte de _drivers_, incluindo _drivers_ de disco alternativos, placas de som e adaptadores de rede

- `src/test/` -> projetado para testar completamente um sistema MINIX 3 recentemente compilado

- `src/commands/` -> possui o código-fonte dos programas utilitários

- `src/kernel/const.h` -> define as constantes usadas no núcleo

- `src/servers/pm/const.h` -> define as constantes usadas pelo gerenciador de processos, etc

- `src/kernel/` -> contém o código da camada 1. Essa camada inclui funções que tratam da inicialização do sistema, de interrupções, da passagem de mensagens e do escalonamento de processos

- `src/drivers/` -> suportam diversos _drivers_ de dispositivo, a segunda camada

- `src/servers/pm/` -> arquivos do gerenciador de processos

- `src/servers/fs/` -> sistema de arquivos

> src/servers/fs/: Diretorio não encontrado no código disponivel no git

## Escalonamento no MINIX 3

- O MINIX 3 usa um algoritmo de escalonamento multinível. Os processos recebem prioridades iniciais, relacionadas à estrutura mostrada na Figura 2-29, mas existem mais camadas e a prioridade de um processo pode mudar durante sua execução.

- As tarefas de relógio e de sistema, na camada 1 da Figura 2-29, recebem a prioridade mais alta. Os _drivers_ de dispositivo da camada 2 recebem prioridade mais baixa, mas nem todos são iguais. Os processos de servidor na camada 3 recebem prioridades mais baixas do que os _drivers_. Os processos de usuário começam com prioridade menor do que qualquer um dos processos de sistema e inicialmente são todos iguais, mas o comando _nice_ pode aumentar ou diminuir a prioridade de um processo de usuário.

- O escalonador mantém 16 filas de processos prontos para executar (aptos), embora nem todos eles possam ser usados em dado momento. A Figura 2-43 mostra as filas e os processos que estão em vigor no instante em que o núcleo termina a inicialização e começa a executar.

> O escalonamento em cada fila é _round-robin_. Se um processo em execução utiliza seu _quantum_, ele é movido para o final de sua fila e recebe um novo _quantum_. Entretanto, quando um processo bloqueado é despertado, se tiver sobrado uma parte de seu _quantum_ quando foi bloqueado, ele é posto no início de sua fila. Isto é, ele não recebe um novo _quantum_ completo; ele recebe apenas o que restava quando foi bloqueado.

` O processo IDLE está sempre pronto e fica na fila de prioridade mais baixa. Se todas as filas de prioridade mais alta estiverem vazias, o processo IDLE será executado.`

![Scrennshot](imgs/fig2-43.png "fig2-43")

## Imagens Livro Tanenbaum

- Figura 2-29 -> pag 120
- Figura 2-30 -> pag 125
- Figura 2-43 -> pag 182

</div>