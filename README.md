# Sudoku no terminal com Java

**Exercício de programação orientada a objetos · Interface de texto**

O menu permite iniciar um tabuleiro, inserir e remover números, consultar o estado da partida e exibir a solução.

## Compilar e abrir

Com o JDK e um terminal compatível com UTF-8, execute na raiz do projeto.

```sh
javac -encoding UTF-8 Main.java SudokuGame.java SudokuSolver.java
java Main
```

Sem argumentos, a aplicação usa o tabuleiro padrão. Escolha `4` para ver o jogo atual, `2` para inserir um número em uma posição livre e `5` para consultar o estado. A opção `7` exibe a solução e `8` encerra o programa.

## Organização

- [Main.java](Main.java) · Entrada da aplicação e interação pelo menu.
- [SudokuGame.java](SudokuGame.java) · Estado e operações do tabuleiro.
- [SudokuSolver.java](SudokuSolver.java) · Código da solução do desafio.

## Menu

| Opção | Ação |
|---|---|
| 1 | Iniciar um novo jogo |
| 2 | Inserir um número |
| 3 | Remover um número |
| 4 | Exibir o tabuleiro |
| 5 | Consultar o estado da partida |
| 6 | Limpar o jogo |
| 7 | Mostrar a solução |
| 8 | Sair |

## Verificação manual

Inicie o tabuleiro padrão e anote uma posição vazia. Insira um número e confira o tabuleiro. Remova a jogada e verifique se a posição voltou ao estado inicial. Em seguida, compare o comportamento ao tentar alterar um número já fornecido no desafio.
