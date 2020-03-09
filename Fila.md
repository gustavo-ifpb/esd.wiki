Fila são estruturas de dados lineares, onde o primeiro elemento adicionado na Fila será o primeiro à ser removido (FIFO - First In, First Out).

![alt text](https://raw.githubusercontent.com/gustavo-ifpb/esd/master/assets/queue.png "Fonte: https://dev.to/rinsama77/data-structure-stack-and-queue-4ecd")

Fonte: https://dev.to/rinsama77/data-structure-stack-and-queue-4ecd

> **Importante!** Para simplificar as operações, iremos construir nossa Fila utilizando uma variável do tipo Lista.

### Criar uma fila
Para criar uma fila vazia, basta atribuir à uma variável o valor [].

```python
class Queue:

   def __init__(self):
      self.data = []

...
```

### Enfileirar (push)
Para adicionar um novo elemento na fila, iremos implementar o método push que receberá como parâmetro o elemento à ser enfileirado.

```python
...

   def push(self, e):
      self.data.append(e)

...
```

### Desenfileirar (pop)
Para remover o elemento que está no início da fila, iremos implementar o método pop retornando o elemento que foi removido.

```python
...

   def pop(self):
      if len(self.data) > 0:
         return self.data.pop(0)
      return None

...
```

> **Importante!** Como o método pop() pode gerar uma excessão de IndexError caso a lista esteja vazia, então é importante que seja verificado o tamanho da lista antes de remover algum elemento.