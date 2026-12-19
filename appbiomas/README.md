# Monitor MapBiomas Alerta

**Pasta:** `appbiomas/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Painel web em português para exibir alertas de desmatamento em uma lista e em um mapa. A interface solicita dados cadastrais antes de liberar o painel e apresenta indicadores de área total, quantidade de alertas e bioma mais afetado. O código implementa uma tentativa de cadastro via requisição a um endpoint do Google Apps Script, mas não comprova que o serviço ou os dados estejam operacionais.

## Funcionalidades observadas

- Interface de cadastro com nome e e-mail obrigatórios e campos opcionais de profissão, idade e WhatsApp.
- Mapa centrado inicialmente no Brasil, com camada de tiles do OpenStreetMap e agrupamento de marcadores.
- Lista de alertas com área, município, estado e bioma.
- Indicadores calculados no navegador: soma das áreas, quantidade de alertas e bioma com maior número de ocorrências.
- Ao selecionar um alerta com coordenadas válidas, o mapa se aproxima de sua localização.

## Como funciona

1. Ao carregar a página, o código inicializa o mapa e a camada de agrupamento de marcadores.
2. A interface apresenta um formulário de cadastro sobreposto ao painel.
3. Ao enviar o formulário, o navegador envia os campos para o endpoint configurado no código e interpreta uma resposta JSON.
4. Se a resposta indicar sucesso, o código oculta o formulário e renderiza os dados de alerta recebidos; caso contrário, exibe uma mensagem de erro.
5. A renderização preenche a lista, cria marcadores quando há coordenadas válidas e atualiza os indicadores.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Documento único com estrutura, estilos e JavaScript do painel, formulário de cadastro, inicialização do mapa e processamento dos alertas. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Leaflet 1.9.4
- Leaflet.markercluster 1.5.3
- OpenStreetMap
- Google Fonts (Inter)
- Font Awesome 6.4.0

## Integrações e dados

- O código tenta enviar o cadastro por GET a um endpoint do Google Apps Script, cujo endereço está redigido na evidência.
- A interface carrega bibliotecas e estilos externos de Leaflet, Leaflet.markercluster, Google Fonts e Font Awesome.
- O mapa usa tiles do OpenStreetMap.

## Execução e publicação

Aplicação estática executada no navegador. O JavaScript implementa a chamada de cadastro, o tratamento da resposta e a renderização dos alertas recebidos; os dados do painel dependem da resposta dessa chamada. A evidência não inclui o código do Apps Script nem confirma disponibilidade do endpoint, persistência dos dados, autenticação ou funcionamento em produção.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Documento único com estrutura, estilos e JavaScript do painel, formulário de cadastro, inicialização do mapa e processamento dos alertas. (11,845 bytes) |

## Limitações e cuidados

- O formulário é apresentado como cadastro para liberar o painel, mas o código fornecido não comprova um mecanismo de autenticação.
- O rótulo da interface informa que os dados serão salvos em uma planilha; isso não comprova que a gravação ocorra.
- Em caso de resposta bem-sucedida, a interface pode exibir uma senha retornada pelo serviço junto ao nome do usuário.
- Os valores dos indicadores são calculados a partir da lista recebida; não há fonte de dados independente incluída no arquivo.
- A renderização insere campos dos alertas em HTML; a evidência não mostra sanitização desses valores.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
