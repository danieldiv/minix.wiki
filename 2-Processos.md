Nesta página sera detalhado o funcionamento do **Escalonador** e **Gerenciador de processos**.

# Escalonamento ao escalonamento

## Introducao

Na época dos sistemas de lote, com entrada na forma de uma fi ta magnética, o algoritmo de
escalonamento era simples: apenas executar o próximo job da fita. Nos sistemas com compartilhamento de tempo, o algoritmo de escalonamento se tornou mais complexo, pois geralmente havia vários usuários esperando o serviço. Também pode haver um ou mais fluxos de lote (por exemplo, em uma companhia de seguros, para processar pedidos).

> Antes de falar sobre o escalonamento do MINI 3, será apresentado um pouco sobre o comportamento de processos.

## Comportamento de processos

- Praticamente todos os processos alternam rajadas de computação com requisições de E/S (disco), como mostra a Figura 2-22. Normalmente, a CPU executa por algum tempo sem parar e, depois, é feita uma chamada de sistema para ler ou escrever em um arquivo. Quando a chamada de sistema termina, a CPU computa novamente, até precisar de mais dados ou ter de escrever mais dados e assim por diante.

- O importante a notar na Figura 2-22 é que alguns processos, como o que aparece na Figura 2-22(a), passam a maior parte de seu tempo computando, enquanto outros, como o que aparece na Figura 2-22(b), passam a maior parte de seu tempo esperando por E/S. Os primeiros são chamados de processos limitados por processamento (CPU-bound); os últimos são chamados de processos limitados por E/S (I/O-bound).

![Scrennshot](imgs/fig2-22.png "fig2-22")

## Quando fazer o escalonamento

- É exigido absolutamente em duas ocasiões.

  1. Quando um processo termina
  2. Quando um processo é bloqueado em uma operação de E/S ou em um semáforo

- Em cada um desses casos, o processo que estava em execução se torna não apto a continuar, de modo que outro processo deva ser escolhido para executar em seguida. Existem três outras ocasiões em que o escalonamento é normalmente feito, embora, logicamente falando, não seja absolutamente necessário nesses momentos:

  1. Quando um novo processo é criado.
  2. Quando ocorre uma interrupção de E/S.
  3. Quando ocorre uma interrupção de relógio.

- No caso de um novo processo, faz sentido reavaliar as prioridades nesse momento. Em alguns casos, o processo pai pode solicitar uma prioridade diferente para o processo filho.

## Categorias de algoritmos de escalonamento

1. Lote
2. Interativo
3. Tempo real

### Lote

- Nos sistemas de lote, não há usuários esperando impacientemente uma resposta rápida em seus terminais. Conseqüentemente, com freqüência são aceitáveis algoritmos não-preemptivos ou algoritmos preemptivos com longos períodos de tempo para cada processo. Essa estratégia reduz as trocas de processo e, assim, melhora o desempenho.

### Interativo

- Em um ambiente com usuários interativos, a preempção é fundamental para impedir que um processo aproprie-se de todo o tempo de CPU e negue serviço para os outros. Mesmo que nenhum processo seja executado para sempre intencionalmente devido a um erro de programa, um único processo poderia barrar os outros indefi nidamente. A preempção é necessária para evitar esse comportamento.

### Tempo real

- Nos sistemas com restrições de tempo real, às vezes, a preempção é, estranhamente, desnecessária, pois os processos sabem que não podem ser executados por longos períodos de tempo e normalmente fazem seu trabalho e são rapidamente bloqueados. A diferença com os sistemas interativos é que os sistemas de tempo real executam apenas os programas necessários a uma aplicação em particular. Já os sistemas interativos são de propósito geral e podem executar qualquer tipo de programa, inclusive os que são mal-intencionados.

## Objetivos dos algoritmos de escalonamento

![Scrennshot](imgs/fig2-23.png "fig2-23")

## Escalonamento em sistemas interativos

### Escalonamento round-robin

- Um dos algoritmos mais antigos, mais simples e mais amplamente utilizados é feito um rodízio entre os processos (escalonamento round-robin – RR). A cada processo é atribuído um intervalo de tempo, chamado de quantum, durante o qual ele pode ser executado. Se o processo estiver em execução no fim do quantum, é feita a preempção da CPU e esta é alocada a outro processo. O round-robin é fácil de implementar. Tudo que o escalonador precisa fazer é manter uma lista de processos executáveis, como mostrado na Figura 2-26(a). Quando o processo consome seu quantum, ele é colocado no fi m da lista, como se vê na Figura 2-26(b)

![Scrennshot](imgs/fig2-26.png "fig2-26")

### Escalonamento por prioridade

- O escalonamento round-robin faz a suposição implícita de que todos os processos são igualmente importantes. Com freqüência, as pessoas que possuem e operam computadores multiusuários têm idéias diferentes sobre esse assunto. Em uma universidade, a ordem da prioridade pode ser os diretores primeiro, depois os professores, secretários, inspetores e, finalmente, os alunos. A necessidade de levar em conta fatores externos conduz ao escalonamento por prioridade. A idéia básica é simples: cada processo recebe uma prioridade e o processo pronto, com a prioridade mais alta, tem permissão para executar.

- A Figura 2-27 mostra um sistema com quatro classes de prioridade. O algoritmo de escalonamento é o seguinte: enquanto houver processos executáveis na classe de prioridade 4, executa cada um apenas por um quantum, no sistema round-robin, e nunca se incomoda com as classes de prioridade mais baixa. Se a classe de prioridade 4 estiver vazia, então executa os processos de classe 3 no sistema round-robin. Se as classes 4 e 3 estiverem vazias, então executa a classe 2 no sistema de round-robin e assim por diante. Se as prioridades não forem ajustadas ocasionalmente, as classes de prioridade mais baixa poderão sofrer inanição.

![Scrennshot](imgs/fig2-27.png "fig2-27")

> O MINIX 3 usa um sistema semelhante à Figura 2-27, embora existam 16 classes de prioridade na configuração padrão. No MINIX 3, os componentes do sistema operacional são executados como processos. O MINIX 3 coloca as tarefas (drivers de E/S) e servidores (gerenciador de memória, sistema de arquivos e rede) nas classes de prioridade mais alta.

## Política versus mecanismo

- `mecanismo` -> está no nucleo
- `política` -> configurada por um processo de usuário

## Escalonamento de threads

- Quando vários processos têm múltiplas threads cada um, temos dois níveis de paralelismo presentes: processos e threads. O escalonamento em tais sistemas difere substancialmente, dependendo se as threads são suportadas em nível de usuário ou em nível de núcleo (ou ambos).

> Uma diferença importante entre threads em nível de usuário e threads em nível de núcleo é o desempenho. Fazer um chaveamento de threads em nível de usuário exige algumas instruções de máquina. As threads em nível de núcleo exigem uma troca de contexto completa, alterando o mapa de memória e invalidando a cache, o que é muitas vezes mais lento. Por outro lado, com threads em nível de núcleo, bloquear uma thread em E/S não suspende o processo inteiro, como acontece com threads em nível de usuário.

## Imagens Livro Tanenbaum

- Figura 2-22 -> pag 104
- Figura 2-23 -> pag 106
- Figura 2-26 -> pag 111
- Figura 2-27 -> pag 113
