Dicionários são estruturas de dados do tipo chave-valor. Cada chave de um dicionário possui um valor associado que pode ser de qualquer tipo de dado, inclusive outro dicionário.

### Criar um dicionário
Para criar um dicionário vazio, basta atribuir à uma variável o valor {}.

```python
agenda = {}
```

Assim como em Listas, você também poderá criar um dicionário com elementos pré-definidos. Neste caso, nós iremos colocar dentro das chaves **{}** as nossas chaves e valores, onde cada conjunto de chave-valor estará separado por vírgulas. No exemplo abaixo, temos um conjunto de chaves e valores que representam os dados de um contato telefônico.

```python
contato = { 
  'nome': 'Maria Josefina', 
  'telefone': '88 8888 8888', 
  'idade': 25, 
  'altura': 1.55 
}
```

### Adicionar uma chave-valor
Para adicionar um novo valor à um dicionário, é preciso informar o valor da chave que estará associada ao valor informado. Sendo assim, nós informamos a nova chave entre colchetes **[]**, seguido do valor que será armazenado.

> Uma chave deverá ser **única** no dicionário.

```python
agenda['0001'] = contato
```

No exemplo de código acima, nós estamos adicionando o dicionário **contato**, criado anteriormente, no dicionário **agenda**, definindo a chave '0001' para ele.

### Atualizar o valor de uma chave
Para atualizar o valor de uma chave, basta realizar a mesma operação feita para adicionar uma nova chave, porém com a diferença de que a chave já existe no dicionário.

```python
agenda['0001']['telefone'] = '83 8888 8888'
```

### Acessar um valor
Para acessar um determinado valor de um dicionário, nós temos que pesquisar essa informação baseada na sua chave. Por exemplo, para imprimir o nome e telefone do contato Maria Josefina, é preciso executar o seguinte código.

```python
print(f"Nome: {agenda['0001']['nome']} ({agenda['0001']['telefone']})")
```
```shell
Nome: Maria Josefina (83 8888 8888)
```

### Remover um chave-valor
Para remover uma chave e seu respectivo valor de um dicionário, você pode utilizar dois comandos.

> Lembre-se que antes de remover uma chave, você deve verificar se a mesma está presente no dicionário. Para verificar se uma determinada chave está no dicionário, utilize a palavra reservada **in**

```python
if '0001' in agenda:
   agenda.pop('0001')

if '0001' in agenda:
   del agenda['0001']
```

### Exibir todas as chaves
Para exibir todas as chaves presentes no dicionário, é só utilizar o método **keys()**

```python 
agenda['0001'].keys()
```
```shell
['nome', 'telefone', 'idade', 'altura']
```

### Exibir todas os valores
Para exibir todas os valores presentes no dicionário, é só utilizar o método **values()**

```python 
agenda['0001'].values()
```
```shell
['Maria Josefina', '83 8888 8888', 25, 1.55]
```

### Percorrendo um dicionário
Para percorrer os valores de um dicionário, você poderá utilizar o laço de repetição **for**. Lembre-se que ao percorrer um dicionário, você estará percorrendo por suas chaves.

```python
for k in agenda['0001']:
   print(k)
```
```shell
nome
telefone
idade
altura
```

Uma das formas de exibir todas as chaves e seus respectivos valores é percorrer pelas chaves e imprimir os valores armazenados na chave selecionada.

```python
for k in agenda['0001']:
   print(f"{agenda['0001'][k]}: {agenda['0001'][k]}")
```
```shell
nome: Maria Josefina
telefone: 83 8888 8888
idade: 25
altura: 1.55
```

***

## Projeto

#### Temas
##### Tema #1 - Biblioteca
O sistema proposto, deve ser capaz de gerenciar o cadastro de livros, alunos e empréstimos. O sistema deve respeitar os seguintes requisitos:
* Cada *livro* deverá ter a informação do isbn, título, autores, ano de publicação e quantidade disponível;
* Um aluno deve ter matrícula, nome, curso e ano;
* O sistema deve saber quando um determinado livro está emprestado e por quem;
* O sistema deve armazenar as informações em um ou mais dicionários.

##### Tema #2 - Refeitório
O sistema proposto, deve ser capaz de gerenciar o cadastro de alunos e refeições. O sistema deve respeitar os seguintes requisitos:
* Um aluno deve ter matrícula, nome, curso e ano;
* O sistema deve saber quando e qual refeição (almoço ou jantar) um determinado aluno realizou no refeitório;
* O sistema deverá informar quantos alunos realizaram refeições no refeitório;
* O sistema deve armazenar as informações em um ou mais dicionários.

##### Tema #3 - Loja
O sistema proposto, deve ser capaz de gerenciar o cadastro de produtos, clientes e vendas. O sistema deve respeitar os seguintes requisitos:
* Cada produto deve ter um código de barras, nome e quantidade no estoque;
* Um cliente deve ter cpf, nome e telefone;
* O sistema deve ser capaz de realizar a venda de 0 ou mais produtos para um determinado cliente;
* O sistema deve armazenar as informações em um ou mais dicionários.

##### Tema #4 - Ônibus
O sistema proposto, deve ser capaz de gerenciar o cadastro de alunos, ônibus e viagens. O sistema deve respeitar os seguintes requisitos:
* Um aluno deve ter matrícula, nome, curso e ano;
* Um ônibus deve ter uma placa, modelo e quantidade de passageiros;
* Uma viagem é composta por uma data, um ônibus e seus passageiros;
* O sistema deve armazenar as informações em um ou mais dicionários.

#### Observações
* Grupos de no máximo 4 integrantes (1 grupo de 5)
* Entrega: 09/02/2020 (00h)