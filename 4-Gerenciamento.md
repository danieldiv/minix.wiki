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

# Gerenciador de arquivo

# Referências

- https://deinfo.uepg.br/~alunoso/2019/SO/MINIX/MEMORIA/index.html