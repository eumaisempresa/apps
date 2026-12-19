# FireBrazil

**Pasta:** `firebrazil/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web em português para monitoramento experimental de focos de incêndio no Brasil. A interface apresenta acesso por login ou cadastro e um painel com mapa, indicadores, cidades com registros e orientações de emergência.

## Funcionalidades observadas

- A interface oferece formulários de login e cadastro, incluindo campos de dados pessoais e consentimento.
- O painel descreve indicadores de focos ativos, região mais afetada, intensidade média (FRP) e cidades identificadas.
- A interface inclui mapa com marcadores consultáveis, lista de cidades, botão para atualizar dados e contatos de emergência.
- O código fornecido implementa chamadas HTTP a um serviço de dados, valida a resposta JSON e trata erros de conexão, HTTP e formato.
- O código fornecido inclui funções para normalizar campos, extrair registros de diferentes estruturas JSON e agrupar registros por cidade e estado.
- O código fornecido inicializa um mapa Leaflet centrado no Brasil e configura uma camada de base do OpenStreetMap.

## Como funciona

1. A página exibe inicialmente uma área de acesso com alternância entre os formulários de login e cadastro.
2. A área do painel contém indicadores, mapa, lista de cidades, informações de emergência e um botão para atualizar dados.
3. O código pode solicitar dados ao serviço configurado e espera uma resposta JSON com sucesso e registros em estruturas como dados ou focos.
4. Os registros com município informado podem ser agrupados e ordenados para exibição na lista de cidades.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Documento único da aplicação: contém estrutura HTML, estilos, formulários, painel e código JavaScript do navegador. |

## Tecnologias

- HTML
- CSS
- JavaScript
- Leaflet 1.9.4
- OpenStreetMap

## Integrações e dados

- Serviço de dados acessado por HTTP, descrito no código como Google Apps Script; o endereço está redigido na evidência.
- Biblioteca Leaflet e seus estilos, carregados de unpkg.com.
- Camadas de mapa do OpenStreetMap.

## Execução e publicação

A aplicação é uma página web executada no navegador. O código mostrado faz requisições ao serviço de dados configurado, desabilita o cache nessas requisições e espera uma resposta JSON com a propriedade sucesso. Também contém código para inicializar o mapa e preparar a apresentação de registros. As evidências não demonstram que o serviço remoto, o cadastro, o login, os dados ou a implantação estejam operacionais.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Documento único da aplicação: contém estrutura HTML, estilos, formulários, painel e código JavaScript do navegador. (20,094 bytes) |

## Limitações e cuidados

- Login e cadastro são recursos descritos pela interface; as evidências fornecidas não comprovam autenticação efetiva, persistência de contas ou funcionamento desses fluxos.
- O painel apresenta o estado do sistema como operacional na interface, mas isso não comprova disponibilidade ou funcionamento em produção.
- A URL do serviço de dados está redigida; não é possível verificar o destino, a implantação ou a disponibilidade do serviço.
- A interface atribui os focos a sensores orbitais da NASA FIRMS, mas as evidências não comprovam a origem, atualidade ou validação dos dados.
- A própria interface alerta que as detecções são indicativas e não substituem a comunicação aos serviços oficiais de emergência.
- O código limita a consulta a 3.000 registros no navegador e a quantidade de marcadores a 1.200.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
