Pilha são estruturas de dados lineares, onde o último elemento adicionado na Pilha será o primeiro à ser removido (LIFO - Last In, First Out). Todas as operações na Pilha ocorrem através da manipulação do elemento que está no topo da Pilha.

![alt text](https://raw.githubusercontent.com/gustavo-ifpb/esd/master/assets/stack.jpg "Fonte: https://dev.to/rinsama77/data-structure-stack-and-queue-4ecd")

Fonte: https://dev.to/rinsama77/data-structure-stack-and-queue-4ecd

> **Importante!** Para simplificar as operações, iremos construir nossa Pilha utilizando uma variável do tipo Lista.

### Criar uma pilha
Para criar uma pilha vazia, basta atribuir à uma variável o valor [].

```python
class Stack:

   def __init__(self):
      self.data = []

...
```

### Empilhar (push)
Para adicionar um novo elemento na pilha, iremos implementar o método push que receberá como parâmetro o elemento à ser empilhado.

```python
...

   def push(self, e):
      self.data.append(e)

...
```

### Desempilhar (pop)
Para remover o elemento que está no topo da pilha, iremos implementar o método pop retornando o elemento que foi removido.

```python
...

   def pop(self):
      if len(self.data) > 0:
         return self.data.pop()
      return None

...
```

> **Importante!** Como o método pop() pode gerar uma excessão de IndexError caso a lista esteja vazia, então é importante que seja verificado o tamanho da lista antes de remover algum elemento.