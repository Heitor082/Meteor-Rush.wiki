## 1. Visão Geral
**Tecnologia Utilizada:** Python + Pygame  
**Descrição:** Criação de um jogo chamado "Meteor Rush", baseado no gênero de Space Shooter, utilizando a biblioteca pygame.  
**Objetivo:** Criar um jogo Space Shooter de forma funcional e com as mecânicas básicas(Movimentação de personagem e elementos, colisões e pontuação).
## 2. Descrição Detalhada do Projeto
### O que é Space Shooter?
O gênero "Space Shooter" (atirador espacial) é um tipo de jogo de ação que se passa num ambiente espacial, onde o jogador controla uma nave espacial e tem como objetivo derrotar inimigos e completar missões, geralmente disparando lasers e outros tipos de armas.
### 2.1 Funcionalidades Principais
* **Motor do Jogo:**

    Geração aleatória de naves

    Movimentação(Livre pela tela)

    Mecânica de ataques com disparo de projéteis

    Detecção de colisões

    Sistema de pontuação
* **Interface Gráfica:**

    Renderização da tela(1200x675)

    Display de pontuação

    Telas de início/jogando/game over.
* **Extras:**
    Efeitos sonoros (Botões, músicas de fundo, disparo, destruição, game over).
### 2.2 Arquitetura do Código
Asteroid Destruction/                
├── main.py            # Lógica principal (estado do jogo, loop principal)                  
├── botao.py          # Funcionamento dos botões                                    
├── jogador.py          # Movimentação do player 
├──inimigo.py
├──tiro.py                  
└── assets/            # Renderização gráfica (Pygame)                                             
    ├─── background          
    ├─── jogador                        
    └──  botoes     
                         
## 3. Etapas de Entrega (Cronograma Detalhado)
### Etapa 1: Protótipo Básico
* Configuração do ambiente (Python 3.12.9, Pygame 2.6.1).
* Estrutura inicial do projeto (Telas principais).
* Implementação da tela e renderização básica.
* Movimentação manual do player (sem colisões).
### Etapa 2: Lógica do Jogo
* Sistema de geração de asteroides.
* Detecção de colisões e limites da tela.
* Lógica de destruição e pontuação.
* Controles do jogador (teclado).
### Etapa 3: Polimento
* Menu inicial e telas auxiliares (controles/pausa/game over).
* Efeitos sonoros
### Etapa 4: Testes e Entrega Final
* Testes de usabilidade (feedback de jogadores).
* Correção de bugs.
* Documentação final.
## 4. Requisitos técnicos
### 4.1 Exemplo de dependências (requirements.txt)
pygame = 2.6.1                          
python = 3.12.9