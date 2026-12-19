# AgroPec — Inteligência Agropecuária

**Pasta:** `agropec/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web em português para monitoramento agrícola e pecuário. A interface apresenta recursos de cadastro e consulta de propriedades, clima, análises automáticas, bases estaduais e conta. O código implementa chamadas a uma API configurada no frontend e consultas a serviços externos, mas as evidências não comprovam que esses serviços estejam operacionais.

## Funcionalidades observadas

- Interface de primeiro acesso e entrada por email. O código envia os dados dos formulários às operações `cadastrarUsuario` e `loginEmail` da API; não comprova autenticação operacional.
- Cadastro e edição de propriedade com estado, atividade, cultura, fase, município, tipo de rebanho e coordenadas. O código envia os dados para as operações `cadastrarPropriedade` ou `atualizarPropriedade`.
- Mapa interativo com seleção de coordenadas, camada de mapa simples do OpenStreetMap e camada opcional de imagem NASA GIBS.
- Localização de endereço por CEP: o código consulta ViaCEP e Nominatim, quando a função é acionada.
- Painel geral com contagens de propriedades, registros climáticos, análises e alertas recebidos pela API.
- Tela de clima com cálculos de temperatura, chuva, umidade e índice THI sobre os dados recebidos, além de textos de interpretação baseados em regras no frontend.
- Solicitação de coleta de dados NASA e de geração de análise por chamadas à API.
- Consulta de análises, recomendações e dados de culturas e pecuária por estado, conforme os dados fornecidos à aplicação.
- Tela de conta com nome, email, perfil e estados permitidos exibidos a partir dos dados de usuário.

## Como funciona

1. A página abre na tela de acesso, com formulários de primeiro acesso e entrada por email.
2. Após resposta bem-sucedida da API, o código guarda o objeto de usuário em `sessionStorage` e solicita os dados iniciais pela operação `bootstrap`.
3. A navegação permite acessar visão geral, propriedade, clima, análises automáticas, base estadual e conta.
4. Ações de cadastro, coleta e análise enviam parâmetros à API configurada; a interface atualiza os dados ou apresenta uma mensagem de erro conforme a resposta.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Documento único com estrutura, estilos e JavaScript da interface, navegação, cálculos locais e integrações declaradas. |

## Tecnologias

- HTML, CSS e JavaScript no navegador, reunidos em um arquivo.
- Leaflet 1.9.4 para mapas.
- JSONP por elemento `script` para chamadas à API configurada no frontend.
- sessionStorage para manter o objeto de usuário durante a sessão.

## Integrações e dados

- API referenciada no código como endpoint do Google Apps Script; o endereço foi redigido na evidência.
- NASA GIBS para uma camada cartográfica opcional.
- OpenStreetMap para o mapa simples.
- ViaCEP e Nominatim para busca de endereço e geocodificação por CEP.

## Execução e publicação

O frontend envia operações e parâmetros por JSONP à API configurada e aguarda respostas com o campo `sucesso`; há timeout de 45 segundos. Os resultados iniciais são usados para montar as telas. Parte dos indicadores climáticos e interpretações é calculada localmente a partir dos registros recebidos. A implementação da API e a disponibilidade das integrações externas não estão comprovadas pelo arquivo fornecido.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Documento único com estrutura, estilos e JavaScript da interface, navegação, cálculos locais e integrações declaradas. (21,759 bytes) |

## Limitações e cuidados

- Os recursos e estados de conexão apresentados na interface não comprovam disponibilidade ou funcionamento de NASA, API, autenticação, cadastro, coleta ou análises.
- O endpoint da API não está disponível na evidência. Sem essa implementação, não é possível confirmar regras de acesso, armazenamento, fontes dos dados ou execução das operações no servidor.
- Os cálculos climáticos e regras de interpretação visíveis estão no frontend; a própria interface descreve o THI como alerta, não diagnóstico.
- A função de salvar propriedade referencia campos `plat` e `plon`, mas esses elementos não aparecem no HTML fornecido da tela de propriedade. A evidência, portanto, não demonstra o preenchimento funcional dessas coordenadas por esse fluxo.
- O arquivo carrega Leaflet de um CDN e usa serviços externos de mapas e geocodificação; seu funcionamento depende de disponibilidade e conectividade desses serviços.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
