# SanFall

Simulador interativo de física baseado em **autômatos celulares (falling-sand)** escrito em **C++17** com **Raylib**, demonstrando queda por gravidade e dispersão lateral aleatória de partículas de areia em tempo real.

## Stack e Arquitetura

- **Linguagem**: C++17 (`CMAKE_CXX_STANDARD 17`).
- **Gráficos e Loop Principal**: [Raylib](https://www.raylib.com/) (janela 800×600 a 60 FPS).
- **Build System**: CMake (mínimo 3.10).

### Funcionamento da Simulação
- O espaço de simulação é representado por um grid unidimensional (`std::vector<int>`) de `80 × 60` células (`cellSize = 10px`).
- `PutSand()`: converte a posição do cursor para coordenadas do grid e insere partículas de areia.
- `UpdatePhysics()`: percorre o grid de baixo para cima (`y = rows - 2` até `0`) movendo cada partícula para baixo se a célula estiver livre, ou deslizando na diagonal (esquerda/direita com escolha aleatória quando ambas estão livres).
- `Render()`: desenha cada célula ocupada na tela e exibe o contador de FPS.

## Estrutura de Pastas

```text
SanFall/
├── CMakeLists.txt    # Configuração do build CMake e linkagem com Raylib
└── src/
    └── main.cpp      # Loop principal, entrada do mouse, física celular e renderização
```

## Como Executar Localmente

### Pré-requisitos
- Compilador C++ com suporte a C++17 (`g++` ou `clang++`)
- CMake 3.10+
- Biblioteca **Raylib** instalada no sistema (ex.: `pacman -S raylib` no Arch Linux ou `apt install libraylib-dev` no Debian/Ubuntu)

### Compilação e Execução

```bash
cmake -S . -B build
cmake --build build
./build/SandFall
```
