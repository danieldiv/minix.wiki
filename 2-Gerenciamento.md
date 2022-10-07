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

- No caso de um novo processo, faz sentido reavaliar as prioridades nesse momento. Em alguns casos, o processo pai pode solicitar uma prioridade diferente para o processo fi lho.

## Imagens Livro Tanenbaum

- Figura 2-22 -> pag 104
