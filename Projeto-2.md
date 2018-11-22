# Implementação

| [Repositório](https://github.com/AnnyCaroline/SC/tree/master/proj2) | Enunciado |
|-------------|--|

## Compilação (para todas as etapas)
```
 $ make
```

## Etapa 1 - Criação de processos, fork/wait, geração de números aleatórios, tempo, dormir

- O processo pai:
    - Cria 3 processos-filho através da *system call* ```fork()```. Sugestão: armazenar o pid de cada processo em uma posição de um *array* de *int* no pai;
    - Em seguida, aguarda o término de cada um dos filhos (```wait()```);
    - A cada filho que termina o processo pai, imprime na tela uma mensagem do tipo, "Filho X, pid Y, terminou";
    - Depois que os três filhos terminarem o pai imprime na tela, "Todos os filhos terminaram. Processamento teve duração de Z ms";
    - No caso dos processos criados através de ```fork()```, vamos utilizar sinais (```signal```) como mecanismo do Unix de comunicação entre processos filhos com o pai. Ou seja, o processo filho vai enviar um ```signal``` para o processo pai - o processo pai já deve estar "aguardando" (bloqueado) este evento através de um ```wait()```, como já definido anteriormente.

- Cada processo: 
    - Executa a sua rotina 100 vezes;
    - Após cada paço da rotina o filho deve exibir uma mensagem na tela, com as informações de sue número (0, 1 ou 2), pid, paço onde se encontra (e outras informações que se entenda por relevantes); e aguarda um tempo aleatório;
    - A cada "dormida" (variando entre 5 e 100ms) o tempo esperado aleatório em milissegundos também deve ser apresentado na tela;
    - Cada processo deve cronometrar/calcular o tempo gasto médio de **execução** da rotina, e o desvio padrão. Exibir este vlaor na tela antes de terminar;
    - Quando a rotina terminar, cada processo "avisa" ao processo "pai" que já terminou. **O pai deve avisar que está ciente de que o filho X terminou**.

**Lembre-se:** os processos devem ser programados de forma que se **imponha o "intercalamento" aleatório dos mesmos** (caso contrário eles podem executar em sequência). Ou seja, o "dormir" de cada processo deve ser aleatório (usar o *random* e *srand* corretamente).

## Etapa 2 - Memória compartilhada, variáveis compartilhadas

Este programa usa como base o programa da etapa 1. As seções relativas a esta etapa (etapa 2) e a anterir estão sinalizadas por meio de comentários.

- O processo pai:
    - Cria uma área de memória compartilhada(*shmem*) suficiente para conter duas variáveis inteiras (*int*);
    > Para armazenar as duas variáveis foi utilizado um array de duas posições.
    - Inicializada a primeira variável compartilhada com 0 e a segunda com 300;
    - Antes de terminar, exibe o valor final das duas variáveis compartilhadas e libera todos os recursos;

- Cada processo:
    - Exibe, junto às demais informações, o valor das variáveis compartilhadas;
    - Executa em sua rotina (lembrando, que, segundo a etapa 1, cada rotina é executada 100 vezes por processo):
        - Lê a primeira variável compartilhada;
        - Copia para uma variável local;
        - Dorme um tempo;
        - Copia o valor da variável local para a primeira variável compartilhada;
        - > Apesar de não estar no enunciado, acrescentei mais uma "dormida"
        - Decrementa a variável compartilhada (diretamente na memória compartilhada);
        - Dorme mais um tempo;

        > Ao executar uma rotina, isto é, ao executar uma iteração do loop de 100 paços, um número entre 5 e 100 é sorteado (isso foi tratado na etapa 1). Esse número foi utilizado nessa etapa como o tempo, em ms, para as dormidas citadas acima.

## Etapa 3 - # Semáforos
Na etapa 2 foi identificado um problema de inconsistência. Ao final da execução, a primeira variável compartilhada é diferente de 300 (o resultado esperado). Além disso, as variáveis compartilhadas exibidas dentro da rotina dos processos filhos mostram valores também incosistentes.

Duas soluções utilizandos semáforos *mutex* foram propostas. Em ambas os semáforos são inicializados no processo pai, antes da criação dos processos filhos.

A primeira utiliza um único semáforo mutex para envolver toda a rotina dos processos filhos, enquanto que a segunda utiliza dois semáforos, um para envolver a rotina de incremento da primeira variável, e o segundo para a rotina de decremento da segunda variável. Como esperado, a segunda solução, por permitir um maior grau de concorrência, possui um menor tempo de execução.

|                   | consistente | média   | tempo 1  | tempo 2 | tempo 3 |
|-------------------|-------------|---------|----------|---------|---------|
| etapa 2           | não         | 16,890s | 16.464s  | 17.585s | 16.622s |
| etapa 3 - 1 mutex | sim         | 49,817s | 49.824s  | 49.590s | 50.036s |
| etapa 3 - 2 mutex | sim         | 19,456s | 19.561 s | 19.085s | 19.722s |

## Etapa 4 - Troca de mensagens

Nesta etapa, o mecanismos de *wait/signal* do Unix usados para garantir a sincronização entre processos filhos e pai foi substituído pela troca de mensagens.

Agora, cada processo filho, ao final de sua atividade, envia uma mensagem para o pai através de uma fila de mensagens. O pai, ao invés de aguardar 3 signals, um de cada filho, aguarda ler 3 mensagens da fila.

### Links
- https://gist.github.com/Mark-htmlgogogo/e024c36541646373581472348657304d

## Etapa 5 - Produzindo starvation alterando a prioridade dos processos

Nesta etapa a chamada *setpriority* foi utilizada para alterar a prioridade dos processos filhos a fim de "forçar" umasituação de starvation. 

//citar a prioridade usada por cada processo.

//Comparar os tempos envolvidos