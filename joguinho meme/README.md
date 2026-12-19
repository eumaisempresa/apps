# CRASH

**Pasta:** `joguinho meme/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Jogo casual para navegador, em português, no qual a pessoa escolhe um personagem e coloca bonequinhos na área de jogo para acumular pontos e avançar de fase.

## Funcionalidades observadas

- Menu com escolha entre dez personagens ilustrados.
- Área de jogo em canvas com pontuação, fase e personagem selecionado.
- Controles descritos na interface: toque para colocar bonequinhos e clique em raio ou bomba para usar power-ups.
- Meta indicada na interface: chegar a 67 pontos para passar de fase.
- Efeitos visuais de partículas e fogos de artifício, além de música sintetizada durante a celebração de avanço de fase.
- Layout adaptado à tela, com suporte visual a áreas seguras de dispositivos móveis.

## Como funciona

1. A página apresenta o menu CRASH e permite escolher um entre dez personagens.
2. Ao escolher, oculta o menu, exibe a interface de jogo, gera obstáculos e posiciona o objeto móvel no centro da tela.
3. O jogo atualiza a área de canvas com os elementos e indicadores da partida.
4. Ao atingir a meta de pontos, a lógica prevê uma celebração e o início de uma nova fase.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página única com marcação, estilos e lógica JavaScript do jogo. |

## Tecnologias

- HTML
- CSS
- JavaScript
- Canvas 2D
- Web Audio API

## Execução e publicação

A implementação fornecida é autocontida em um arquivo HTML, sem integração externa indicada. O código inicializa um canvas, cria personagens e elementos de jogo e usa a Web Audio API para gerar sons. A interface descreve controles por toque/clique e a meta de pontuação; isso não comprova, por si só, que todos os controles ou o ciclo completo de jogo funcionem corretamente em todos os navegadores e dispositivos.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página única com marcação, estilos e lógica JavaScript do jogo. (20,023 bytes) |

## Limitações e cuidados

- A evidência disponível mostra somente parte do conteúdo de index.html; não permite confirmar todos os detalhes da lógica de atualização, controles, colisões ou avanço de fase.
- A interface menciona raios e bombas como power-ups, e o código exibido contém funções para seus efeitos, mas o trecho disponível não comprova integralmente como são acionados durante a partida.
- Não há evidência de persistência de progresso, serviços remotos, contas ou autenticação.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
