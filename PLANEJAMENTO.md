# Planejamento do repositório

Lista de trabalho para orientar revisões, completar a biblioteca e apoiar futuras alterações com IA. A apresentação pública e as explicações básicas continuam nos READMEs; este arquivo concentra as pendências.

As tarefas estão abertas. Os problemas explicitamente identificados abaixo foram observados na leitura do código; os demais itens são verificações a realizar, não falhas confirmadas. Compilação bem-sucedida não equivale a validação funcional.

## 1. Revisar as implementações existentes

Ordem sugerida: arrays → listas → pilhas e filas → heap → árvores. As estruturas que reutilizam outras devem ser revisadas depois de suas dependências.

### Arrays

- [ ] [StaticArray](src/main/java/datastructures/array/StaticArray.java): conferir capacidade, índices, inserção em array cheio, remoção no início/meio/fim, deslocamentos e atualização do tamanho.
- [ ] [DynamicArray](src/main/java/datastructures/array/DynamicArray.java): corrigir `set`, que incrementa o tamanho ao substituir um elemento e insere em array vazio sem validar o índice. Conferir capacidade inicial zero/negativa, crescimento, redução e coerência entre as diferentes remoções.
- [ ] [SortedArray](src/main/java/datastructures/array/SortedArray.java): verificar preservação da ordenação após inserções e remoções, duplicatas, busca e limites de capacidade.
- [ ] [DynamicSortedArray](src/main/java/datastructures/array/DynamicSortedArray.java): verificar os mesmos contratos do array ordenado, incluindo crescimento e redução. Examinar a busca quando `compareTo` retorna zero e `equals` retorna falso: os limites podem deixar de avançar.

### Listas encadeadas

- [ ] [SinglyLinkedList](src/main/java/datastructures/list/SinglyLinkedList.java): conferir cabeça, cauda e tamanho após operações em lista vazia, unitária e com vários elementos; verificar remoção da cauda e reinserção após esvaziamento.
- [ ] [DoublyLinkedList](src/main/java/datastructures/list/DoublyLinkedList.java): conferir ligações anterior/próximo nos dois sentidos, manutenção das extremidades e remoções de cabeça, cauda e elementos internos.
- [ ] [CircularSinglyLinkedList](src/main/java/datastructures/list/CircularSinglyLinkedList.java): verificar `tail.next == head` quando não vazia, encerramento dos percursos e transições entre zero, um e vários nós.
- [ ] [CircularDoublyLinkedList](src/main/java/datastructures/list/CircularDoublyLinkedList.java): verificar circularidade nos dois sentidos, inclusive `head.previous` e a ligação de retorno da cauda, conforme os nomes de campos existentes; conferir remoções e lista unitária.
- [ ] Em todas as listas: esclarecer a pré-condição de `insertSorted`, hoje disponível junto com inserções livres; conferir busca de ausentes, duplicatas, limpeza e política para `null`.

### Pilhas

- [ ] [StackStaticArray](src/main/java/datastructures/stack/StackStaticArray.java): conferir LIFO, topo, limite de capacidade, limpeza e esvaziamento. Substituir `StackOverflowError` por uma exceção apropriada ao contrato de capacidade da coleção.
- [ ] [StackDynamicArray](src/main/java/datastructures/stack/StackDynamicArray.java): revisar após o array dinâmico; verificar redimensionamento, alternância entre `push`/`pop`, `peek` sem remoção e reutilização após `clear`.
- [ ] [StackLinkedList](src/main/java/datastructures/stack/StackLinkedList.java): revisar após a lista simples; conferir delegação, tamanho e comportamento em vazio.

### Filas

- [ ] [QueueStaticArray](src/main/java/datastructures/queue/QueueStaticArray.java): conferir FIFO, capacidade e retorno circular dos índices; alternar inserções e remoções até os índices passarem pelo fim do array várias vezes.
- [ ] [QueueDynamicArray](src/main/java/datastructures/queue/QueueDynamicArray.java): conferir capacidade inicial zero/negativa, crescimento e redução com conteúdo circular, preservação da ordem e redefinição de início/fim.
- [ ] [QueueLinkedList](src/main/java/datastructures/queue/QueueLinkedList.java): revisar após a lista simples; conferir remoção do último elemento, atualização da cauda e reutilização após esvaziamento.

### Heaps

- [ ] [MaxHeap](src/main/java/datastructures/heap/MaxHeap.java): revisar após corrigir `DynamicArray.set`, usado no reposicionamento dos elementos. Conferir subida/descida, construção por `heapify`, prioridades repetidas e remoções até esvaziar.
- [ ] Esclarecer o contrato de `top`: atualmente remove o elemento, enquanto o nome pode sugerir apenas consulta.
- [ ] Examinar a construção por `Map`: chaves iguais não representam múltiplas entradas; decidir se essa restrição corresponde ao contrato desejado.
- [ ] [MinHeap](src/main/java/datastructures/heap/MinHeap.java): ainda é uma classe vazia; implementar antes da revisão funcional.

### Árvores

- [ ] [ArrayBinaryTree](src/main/java/datastructures/tree/ArrayBinaryTree.java): corrigir `hasLeftChild` e `hasRightChild`, que reconhecem posições vazias como filhos existentes; completar a remoção com um filho e impedir uso de uma posição já anulada durante a remoção. Conferir capacidade inicial, índices e tamanho.
- [ ] [DynamicBinaryTree](src/main/java/datastructures/tree/DynamicBinaryTree.java): conferir remoção da raiz, folhas e nós com um filho, atualização de pais e tamanho. Decidir e documentar a restrição atual que rejeita remover nós com dois filhos.
- [ ] [BinarySearchTree](src/main/java/datastructures/tree/BinarySearchTree.java): conferir inserção com e sem duplicatas, busca, mínimo/máximo e remoção com zero, um e dois filhos, incluindo a raiz e a substituição pelo predecessor. Verificar consistência entre `equals` e `compareTo`.
- [ ] Rever a API das árvores: há `isLeaf` público recebendo `Node` privado e percursos/buscas privados; decidir quais operações devem estar acessíveis ao usuário sem expor nós internos.
- [ ] [AVLTree](src/main/java/datastructures/tree/AVLTree.java): ainda é uma classe vazia; implementar antes da revisão funcional.

### Grafos

- [ ] [AdjacencyListGraph](src/main/java/datastructures/graph/AdjacencyListGraph.java): classe vazia; implementar a representação e depois revisar as operações.
- [ ] [AdjacencyMatrixGraph](src/main/java/datastructures/graph/AdjacencyMatrixGraph.java): classe vazia; implementar a representação e depois revisar as operações.

### Verificações comuns durante cada revisão

- [ ] Conferir estrutura vazia, um elemento, vários elementos, ausentes, duplicatas e argumentos inválidos, quando aplicáveis.
- [ ] Confirmar que cada operação preserva as propriedades da estrutura e a contagem de elementos.
- [ ] Adicionar testes de comportamento em `src/test/java/datastructures/`, espelhando os pacotes. Configurar JUnit no Maven quando iniciar essa etapa.
- [ ] Comparar sequências de operações com coleções Java equivalentes quando os contratos coincidirem.
- [ ] Registrar a conclusão e os testes realizados no item correspondente, sem marcar todas as variantes como revisadas por compartilhar uma dependência.

## 2. Completar e implementar as próximas estruturas

### Concluir a base atual

- [ ] Terminar heap: estabilizar `MaxHeap` e implementar `MinHeap` com contratos compatíveis.
- [ ] Terminar árvores binárias: concluir `ArrayBinaryTree` e definir as operações públicas das representações existentes.
- [ ] Implementar AVL: altura, fator de balanceamento, rotações simples/duplas e rebalanceamento após inserção e remoção.
- [ ] Implementar grafos por lista e matriz de adjacência. Definir orientação, pesos, identidade dos vértices, laços e arestas repetidas antes de codificar.
- [ ] Nos grafos, implementar inclusão/remoção de vértices e arestas, consulta de vizinhos e percursos necessários ao uso da estrutura. Manter o estudo independente de algoritmos no repositório Python.
- [ ] Implementar tabela hash em uma nova pasta `hash/`: definir contrato chave/valor, colisões, atualização de chave existente, remoção, fator de carga e redimensionamento.
- [ ] Começar com uma estratégia de colisão, como encadeamento separado; adicionar endereçamento aberto como variante posterior, se fizer parte do estudo.

### Estruturas posteriores

Lista de possibilidades para aprofundamento, sem compromisso de implementar todas nem pretensão de esgotar o tema.

- [ ] Deque: operações nas duas extremidades, com representação circular ou encadeada.
- [ ] Conjunto baseado em hash: reutilizar a tabela hash quando fizer sentido.
- [ ] Union-find: conjuntos disjuntos, compressão de caminhos e união por tamanho ou rank.
- [ ] Trie: inserção, busca, prefixos e remoção.
- [ ] Árvore rubro-negra: outra abordagem de balanceamento de árvores de busca.
- [ ] Árvores B e B+: organização com múltiplas chaves por nó.
- [ ] Fenwick tree e segment tree: consultas e atualizações em intervalos.
- [ ] Heaps especializados, como binomial ou Fibonacci, conforme houver interesse e necessidade de estudo.

## 3. Padronizações pendentes

Estas decisões ainda precisam ser consolidadas. Os padrões abaixo orientam trabalho futuro; não autorizam uma refatoração geral automática.

| Tema | Situação atual | Direcionamento |
| --- | --- | --- |
| Nomes da API | Há `getSize`, `find`, `search`, `delete`, `top`, `peek` e nomes específicos de variantes. | Definir um vocabulário consistente por tipo abstrato, preservando `push/pop` e `enqueue/dequeue`; separar consulta de remoção e mapear chamadas antes de renomear. |
| Argumentos | Métodos como `set` recebem valor antes do índice. | Escolher uma convenção para operações indexadas e aplicá-la de modo consistente. |
| Retornos e ausência | Remoções retornam ora booleano, ora elemento; vazio/ausência podem gerar `null`, `false` ou exceção. | Definir contratos por operação, sem forçar o mesmo retorno em operações de naturezas diferentes. |
| Exceções | Há `RuntimeException`, `IllegalStateException`, exceções de coleções e `StackOverflowError`. | Usar exceções específicas: índice inválido, argumento inválido, estrutura vazia e capacidade excedida; manter coerência entre variantes equivalentes. |
| Capacidade | Construtores alocam arrays sem uma política explícita para zero e negativos. | Definir se zero é permitido, garantir crescimento funcional e escolher capacidade mínima e política de redução. |
| Nulos, duplicatas e igualdade | As regras não estão uniformemente explícitas; `equals` e `compareTo` são usados em conjunto. | Definir regras por estrutura; em estruturas ordenadas, garantir progresso das buscas e coerência da comparação. |
| Genéricos | Listas e algumas pilhas/filas exigem `Comparable` mesmo para armazenamento básico. | Separar armazenamento de ordenação e avaliar `Comparator` para operações ordenadas, sem comprometer o objetivo didático. |
| Encapsulamento | Existem métodos públicos com parâmetro de nó privado e campos sem modificador explícito em árvore. | Manter representação interna encapsulada e oferecer uma API utilizável sem acesso aos nós privados. |
| Apresentação | Algumas listas imprimem diretamente com `System.out`, enquanto arrays recebem `Consumer`. | Escolher uma forma coerente de percorrer/consultar conteúdo; evitar acoplar a lógica da estrutura à impressão no console. |
| Código e idioma | Classes em inglês, alguns identificadores em português, formatação variável e nomes como `heapfy` e `numberOfChildrens`. | Manter identificadores e documentação em inglês, com exceção deste PLANEJAMENTO.md em português, e formatação consistente; corrigir nomes durante revisões controladas. |
| Arrays genéricos | Existem tipos crus e conversões não verificadas. | Reduzir tipos crus; concentrar conversões inevitáveis e justificar supressões locais, sem ocultar avisos indiscriminadamente. |
| Contratos comuns | Variantes equivalentes não compartilham interfaces. | Avaliar interfaces pequenas para pilha e fila quando ajudarem a comparar e testar variantes; evitar abstrações sem uso concreto. |
| Testes e build | Não há suíte automatizada nem dependência de teste configurada; o Maven Wrapper está incompleto. | Configurar testes, decidir entre completar ou retirar o Wrapper incompleto e adicionar CI de compilação/testes quando a base estiver pronta. |
| Documentação | READMEs simples junto às classes. | Preservar esse formato público: conceito, classes e organização. Manter pendências apenas neste planejamento; atualizar links após renomeações. |

## 4. Direcionamento para futuras alterações com IA

- Trabalhar em uma estrutura ou padronização por vez, conforme a solicitação.
- Ler a implementação e suas dependências antes de alterar; distinguir falha confirmada de hipótese a verificar.
- Preservar mudanças locais e não alterar estruturas não relacionadas sem necessidade.
- Ao mudar contratos ou nomes, atualizar imports, consumidores, documentação e testes afetados no mesmo trabalho.
- Não substituir implementações didáticas por coleções prontas apenas para simplificar o código.
- Manter Java 21, projeto Maven único e pacotes sob `datastructures`, salvo decisão posterior explícita.
- Não adicionar exemplos separados, roadmap nos READMEs ou pasta `docs/` como parte de uma revisão.
- Validar a mudança com compilação e testes relevantes; registrar o resultado antes de marcar o item como concluído.
