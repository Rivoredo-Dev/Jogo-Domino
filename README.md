# Jogo de Dominó - C++ (MVC)

Jogo de dominó para terminal em C++, feito em grupo na PUC-SP (agosto de 2025). O código é dividido no padrão **MVC (Model-View-Controller)**.

## Arquitetura
- **Model** (`Dom_Model`): as peças e o estado do jogo.
- **View** (`Dom_View`): menus e mensagens exibidas no terminal.
- **Controller** (`Dom_Controller`): o fluxo da partida, ligando as regras às telas.
- **Principal** (`Dom_PROJETO.cpp`): cria as peças e abre o menu inicial.

## Como executar
Requer um compilador C++ (por exemplo, `g++`). O `Dom_PROJETO.cpp` já inclui os outros arquivos, então basta compilar ele:

```bash
g++ Dom_PROJETO.cpp -o jogo_domino
./jogo_domino
```

## Autores (Grupo BGJP)
Bruno Barreto Ferreira Leão, Guilherme Pereira de Rivoredo, João Paulo Vieira Costa e Pedro Henrique Freire Pereira.
