# VENDA⁺

**Pasta:** `vendamais2/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web em português voltada à gestão de pré-pedidos para representantes comerciais. A pasta contém uma página de apresentação, uma tela de cadastro, um painel do representante e uma área de gestão. O código implementa fluxos de interface e tentativas de comunicação com um endpoint Google Apps Script, mas não comprova que esse serviço ou os dados estejam disponíveis.

## Funcionalidades observadas

- A página de apresentação descreve cadastro de marcas, clientes e produtos, emissão de pré-pedidos e envio por WhatsApp.
- A área do representante oferece interfaces para marcas, produtos, clientes, pré-pedidos e plano.
- O código calcula preço unitário, totais de pedidos e desconto geral; inclui filtros, edição de registros, seleção de status e geração de mensagens para WhatsApp.
- O painel do representante inclui formulários de login e recuperação de senha, além de chamadas para buscar e salvar dados.
- A área de gestão apresenta interfaces para consultar representantes, filtrar registros, alterar planos e preparar mensagens com modelos para WhatsApp.
- A tela de cadastro valida nome, WhatsApp, e-mail e ramo de atuação antes de tentar enviar os dados.
- O código inclui dados de demonstração usados quando algumas chamadas de rede falham.

## Como funciona

1. A página inicial direciona visitantes ao cadastro ou ao painel.
2. No cadastro, a pessoa preenche dados de contato e ramo de atuação; após validação, o código envia uma requisição e exibe uma tela de sucesso se a resposta indicar sucesso.
3. Na área do representante, o código tenta autenticar e carregar dados. Se a chamada de carregamento falhar, preenche a interface com registros demonstrativos.
4. No painel, os registros podem ser geridos pelas telas de marcas, produtos, clientes, pré-pedidos e plano; as alterações tentam ser enviadas ao serviço remoto.
5. Na área de gestão, a tela de login tenta listar representantes; em caso de falha, uma senha não vazia permite abrir o modo de demonstração.
6. Mensagens de pedidos e modelos de comunicação são preparados como links do WhatsApp, que abrem o serviço em outra aba.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página de apresentação com descrição do produto, planos e links para cadastro e painel. |
| `cadastro/index.html` | Formulário de cadastro, validação no navegador e tentativa de envio ao serviço remoto. |
| `painel/index.html` | Painel do representante com interfaces de gestão de marcas, produtos, clientes, pedidos e plano. |
| `gestor/index.html` | Área de gestão de representantes, comunicação, planos e indicadores financeiros apresentados pela interface. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Fetch API
- IntersectionObserver
- Links wa.me para preparar mensagens no WhatsApp
- Google Fonts

## Integrações e dados

- O código contém chamadas fetch a um endpoint Google Apps Script, cujo endereço foi redigido nas evidências.
- Links wa.me são usados para abrir mensagens pré-preenchidas no WhatsApp.
- As páginas carregam fontes externas do Google Fonts.

## Execução e publicação

São páginas HTML independentes com estilos e scripts embutidos, sem framework de interface ou sistema de build evidenciado. O código do cadastro e dos painéis tenta consultar ou alterar dados por meio de um endpoint remoto, mas não há evidência do serviço correspondente nem de seu funcionamento. Há também caminhos demonstrativos locais que exibem dados fictícios quando determinadas chamadas falham.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página de apresentação com descrição do produto, planos e links para cadastro e painel. (31,105 bytes) |
| `cadastro/index.html` | Formulário de cadastro, validação no navegador e tentativa de envio ao serviço remoto. (19,060 bytes) |
| `gestor/index.html` | Área de gestão de representantes, comunicação, planos e indicadores financeiros apresentados pela interface. (38,067 bytes) |
| `painel/index.html` | Painel do representante com interfaces de gestão de marcas, produtos, clientes, pedidos e plano. (58,922 bytes) |

## Limitações e cuidados

- Os recursos descritos na página de apresentação — incluindo envio por e-mail, geração de PDF, acesso seguro, limites de planos e disponibilidade comercial — são afirmações da interface e não estão comprovados como serviços operacionais.
- A interface de cadastro só considera o cadastro realizado quando recebe uma resposta com sucesso do endpoint; o funcionamento desse endpoint não pode ser confirmado pelos arquivos fornecidos.
- Na área do representante, a falha da consulta de dados pode levar a uma tela com conteúdo de demonstração. Isso não comprova que os dados exibidos sejam reais ou persistidos.
- Na área de gestão, o código contém um fluxo de demonstração em que uma senha não vazia permite abrir a interface se a tentativa de rede falhar. Isso não comprova autenticação efetiva.
- A função de alteração de plano atualiza a interface local mesmo que a tentativa de envio remoto falhe; a mudança não deve ser considerada persistida.
- A interface financeira calcula valores a partir dos registros disponíveis no navegador; não há comprovação de pagamentos, faturamento ou assinaturas reais.
- Não há evidência suficiente para afirmar que contas, autenticação, recuperação de senha, envio de e-mail, persistência ou qualquer integração externa estejam operacionais.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `gestor/index.html`
- `painel/index.html`
