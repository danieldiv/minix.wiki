# Visão geral dos processos no Minix 3

Ao contrário do UNIX, cujo núcleo é um programa monolítico e não dividido em módulos, o MINIX 3 é uma coleção de processos que se comunicam entre si e também com processos de usuário, utilizando uma única primitiva de comunicação entre processos - a passagem de mensagens. Esse projeto proporciona uma estrutura mais flexível e modular, tornando fácil, por exemplo, substituir o sistema de arquivos inteiro por outro completamente diferente, sem nem mesmo precisar recompilar o núcleo.

## A estrutura interna do MINIX 3

- O MINIX 3 é estruturado em quatro camadas, cada uma executando uma função bem-definida. As quatro camadas estão ilustradas na Figura 2-29.

![Scrennshot](imgs/fig2-29.png "fig2-29")

> Gabriel, detalhar ...

## Gerenciamento de processos no MINIX 3

- No MINIX 3, os processos seguem o modelo genérico de processo descrito na [Página 2](https://github.com/danieldiv/minix/wiki/2-Processos). Os processos podem criar subprocessos, os quais, por sua vez, podem criar outros subprocessos, produzindo uma árvore de processos. Na verdade, todos os processos de usuário no sistema inteiro fazem parte de uma única árvore, com init (veja Figura 2-29) na raiz. Os servidores e os drivers de dispositivo são um caso especial já que alguns deles devem ser executados antes de qualquer processo de usuário e mesmo do processo init.

## Imagens Livro Tanenbaum

- Figura 2-29 -> pag 120
