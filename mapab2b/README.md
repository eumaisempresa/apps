# Mapa B2B ES — Grupo Coutinho

**Pasta:** `mapab2b/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Página HTML única que apresenta a interface de um mapa de empresas no Espírito Santo, com filtros, indicadores, listagem e opção de exportação. O código prevê carregar dados e opções de filtro de um endpoint do Google Apps Script e gerar dados de demonstração em caso de falha no carregamento principal.

## Funcionalidades observadas

- Descritos na interface: mapa, filtros por município, categoria, ramo, porte, situação, fonte e nome; painel de indicadores; lista de empresas; exportação identificada como Excel.
- Comprovados pelo código: filtragem local dos registros recebidos, atualização dos indicadores e gráficos, exibição de até 100 cartões de empresas e geração de planilha XLSX a partir dos registros filtrados.
- Comprovados pelo código: marcadores agrupados no mapa, pop-ups com campos da empresa, botões para abrir WhatsApp ou e-mail quando há dados disponíveis e cópia de telefone ou e-mail.
- Comprovados pelo código: se a solicitação principal de dados falhar, gerarDemo() cria 150 registros fictícios. Essa alternativa não comprova a existência ou a qualidade de uma base real.

## Como funciona

1. A página começa mostrando um formulário de senha.
2. Ao tentar entrar, o código consulta um endpoint externo. Se a resposta indicar sucesso, inicia a interface e tenta carregar filtros e empresas.
3. Se a solicitação de login falhar por erro de rede, o código inicia a interface para qualquer senha não vazia; portanto, o fluxo não comprova autenticação efetiva.
4. Os registros carregados — ou os dados fictícios gerados quando falha o carregamento principal — são filtrados no navegador e usados para atualizar mapa, indicadores e lista.
5. A exportação monta uma planilha com os registros filtrados e solicita ao navegador que salve um arquivo XLSX.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página autocontida com estrutura, estilos, interface e lógica JavaScript do mapa B2B. |

## Tecnologias

- HTML, CSS e JavaScript no navegador
- Leaflet e Leaflet.markercluster, carregados por CDN
- SheetJS/XLSX, carregada por CDN
- Google Fonts, carregadas externamente

## Integrações e dados

- Endpoint externo identificado no código como Google Apps Script, com ações previstas para login, dados e filtros; o endereço foi redigido na evidência.
- Tiles cartográficos CartoDB e atribuição a OpenStreetMap/CARTO.
- Links de WhatsApp e e-mail e API de área de transferência do navegador.

## Execução e publicação

A evidência contém apenas index.html. A página tenta buscar dados e filtros de um endpoint externo e mantém lógica de processamento e apresentação no cliente. O código inclui uma função de geração de dados fictícios como alternativa à falha na busca de empresas.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página autocontida com estrutura, estilos, interface e lógica JavaScript do mapa B2B. (34,036 bytes) |

## Limitações e cuidados

- Há um caractere de sinal de menos Unicode na coordenada inicial do mapa, onde o código JavaScript aparenta exigir o sinal ASCII. Isso causa erro de sintaxe no bloco de script e impede sua execução como fornecido.
- O fluxo de login não demonstra autenticação segura: em caso de falha de rede, qualquer senha não vazia permite iniciar a interface.
- A URL do endpoint está redigida; não é possível verificar sua implementação, disponibilidade, conteúdo ou operação.
- Os dados de demonstração são sintetizados aleatoriamente e não representam empresas verificadas.
- Os valores de faturamento são estimativas derivadas dos limites de porte definidos no código, não valores financeiros observados.
- A interface e o código não comprovam que serviços externos, dados reais, contas ou ambiente de produção estejam operacionais.
- Leaflet, agrupamento de marcadores e exportação dependem de bibliotecas externas carregadas por CDN.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
