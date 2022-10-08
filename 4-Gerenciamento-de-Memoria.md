A memória é um recurso importante que deve ser cuidadosamente gerenciado. A maioria dos computadores tem uma **hierarquia de memória**, com uma pequena quantidade de memória cache, volátil, muito rápida e cara; centenas de megabytes de memória principal volátil (RAM) de velocidade e preço médios; e dezenas ou centenas de gigabytes de armazenamento em disco, não-volátil, lento e barato. A tarefa do sistema operacional é coordenar a utilização desses diferentes tipos de memória.

A parte do sistema operacional que gerencia a hierarquia de memória é chamada de **gerenciador de memória**. Sua tarefa é monitorar as partes da memória que estão em uso e as que não estão, alocar memória para os processos quando eles precisarem dela e liberá-la quando terminam, e gerenciar a transferência (swapping) entre a memória principal e o disco, quando a memória principal for pequena demais para conter todos os processos. Na maioria dos sistemas (mas não no MINIX 3), o gerenciador de memória fi ca no núcleo.

## Gerenciamento básico de memória

- Os sistemas de gerenciamento de memória podem ser divididos em duas classes fundamentais: aqueles que alternam os processos entre a memória principal e o disco durante a execução (swapping) e aqueles que não alternam.

- `swapping e paginação` -> são artifícios usados para contornar a falta de memória principal suficiente para conter todos os programas e dados simultaneamente.

## Monoprogramação sem swapping ou paginação

- O esquema de gerenciamento de memória mais simples possível é executar apenas um programa por vez, compartilhando a memória entre esse programa e o sistema operacional. Três variações sobre esse tema aparecem na Figura 4-1

![Scrennshot](imgs/fig4-1.png "fig4-1")
