Nesta página sera detalhado o funcionamento do **Escalonador**, **Gerenciador de memoria** e **Gerenciador de arquivo**.

# Escalonamento ao escalonamento

### Introducao

Na época dos sistemas de lote, com entrada na forma de uma fi ta magnética, o algoritmo de
escalonamento era simples: apenas executar o próximo job da fita. Nos sistemas com compartilhamento de tempo, o algoritmo de escalonamento se tornou mais complexo, pois geralmente havia vários usuários esperando o serviço. Também pode haver um ou mais fluxos de lote (por exemplo, em uma companhia de seguros, para processar pedidos).

> Antes de falar sobre o escalonamento do MINI 3, será apresentado um pouco sobre o comportamento de processos.

### Comportamento de processos

- Praticamente todos os processos alternam rajadas de computação com requisições de E/S
  (disco), como mostra a Figura 2-22. Normalmente, a CPU executa por algum tempo sem
  parar e, depois, é feita uma chamada de sistema para ler ou escrever em um arquivo. Quando
  a chamada de sistema termina, a CPU computa novamente, até precisar de mais dados ou
  ter de escrever mais dados e assim por diante.

- O importante a notar na Figura 2-22 é que alguns processos, como o que aparece na
  Figura 2-22(a), passam a maior parte de seu tempo computando, enquanto outros, como o
  que aparece na Figura 2-22(b), passam a maior parte de seu tempo esperando por E/S. Os primeiros são chamados de processos limitados por processamento (CPU-bound); os últimos
  são chamados de processos limitados por E/S (I/O-bound).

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

- Nos sistemas de lote, não há usuários esperando impacientemente uma resposta rápida
  em seus terminais. Conseqüentemente, com freqüência são aceitáveis algoritmos não-preemptivos ou algoritmos preemptivos com longos períodos de tempo para cada processo. Essa
  estratégia reduz as trocas de processo e, assim, melhora o desempenho.

### Interativo

- Em um ambiente com usuários interativos, a preempção é fundamental para impedir
  que um processo aproprie-se de todo o tempo de CPU e negue serviço para os outros. Mesmo que nenhum processo seja executado para sempre intencionalmente devido a um erro
  de programa, um único processo poderia barrar os outros indefi nidamente. A preempção é
  necessária para evitar esse comportamento.

### Tempo real

- Nos sistemas com restrições de tempo real, às vezes, a preempção é, estranhamente,
  desnecessária, pois os processos sabem que não podem ser executados por longos períodos de
  tempo e normalmente fazem seu trabalho e são rapidamente bloqueados. A diferença com os
  sistemas interativos é que os sistemas de tempo real executam apenas os programas necessá-
  rios a uma aplicação em particular. Já os sistemas interativos são de propósito geral e podem
  executar qualquer tipo de programa, inclusive os que são mal-intencionados.

## Objetivos dos algoritmos de escalonamento

### Todos os sistemas

- Imparcialidade - dar a cada processo o mesmo tempo de uso de CPU

- Imposição da política - garantir que a política declarada é executada

- Balanceamento de carga - manter todas as partes do sistema ocupadas

### Sistema de lote

> Taxa de saída - maximizar o número de jobs por hora
>
> Tempo de retorno - minimizar o tempo entre envio e término
>
> Utilização da CPU - manter a CPU ocupada o máximo de tempo possível

### Sistemas interativos

> Tempo de resposta - atender rapidamente as requisições
>
> Proporcionalidade - satisfazer às expectativas dos usuários

### Sistemas de tempo real

> Cumprir os prazos fi nais - evitar a perda de dados
>
> Previsibilidade - evitar degradação da qualidade em sistemas multimídia

## Imagens Livro Tanenbaum

- Figura 2-22 -> pag 104
