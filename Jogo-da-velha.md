```python
'''
Essa função retorna um tabuleiro vazio
'''
def criar_tabuleiro():
    tabuleiro = [
        [None, None, None],
        [None, None, None],
        [None, None, None]
    ]
    return tabuleiro

'''
Imprimir tabuleiro
'''
def imprimir_tabuleiro(tabuleiro):
    for linha in range(3):
        output = ''
        for coluna in range(3):
            if tabuleiro[linha][coluna] != None:
                output += str(tabuleiro[linha][coluna])[0] + ' '
            else:
                output += '- '
        print(output)

'''
Essa função deve retornar verdadeiro caso seja possível realizar alguma jogada no tabuleiro
'''
def tem_jogada(tabuleiro):
    return True

'''
Verifica se a jogada realizada é válida
'''
def jogada_valida(tabuleiro, linha, coluna):
    return True

tabuleiro = criar_tabuleiro()
imprimir_tabuleiro(tabuleiro)

player_1 = input('Nome do jogador #1: ')
player_2 = input('Nome do jogador #2: ')

player_atual = True # True = player #1 | False = player #2
while tem_jogada(tabuleiro):
    linha = int(input('Qual a linha que você deseja jogar? '))
    coluna = int(input('Qual a coluna que você deseja jogar? '))
    
    if jogada_valida(tabuleiro, linha, coluna):
        tabuleiro[linha][coluna] = player_atual
        player_atual = not player_atual
        imprimir_tabuleiro(tabuleiro)
    else:
        print('Jogada inválida')
```