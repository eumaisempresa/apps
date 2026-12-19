# Comunica⁺

**Pasta:** `comunicamais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML com uma apresentação comercial, formulário de cadastro, painel de conteúdo e área de gestão. O código inclui chamadas previstas a um endpoint do Google Apps Script, além de caminhos de demonstração executados quando as chamadas falham. A existência das integrações ou de serviços operacionais não é confirmada pelos arquivos.

## Funcionalidades observadas

- A página inicial descreve uma proposta de gerar nove versões de conteúdo a partir de um tema, com persona e linguagem próprias para cada canal.
- O painel apresenta formulário de login, campo para tema, cartões de resultado, cópia de texto e opção de preparar o conjunto de conteúdos para compartilhamento no WhatsApp.
- O código do painel define nove canais e cria resultados simulados para eles quando a chamada ao endpoint falha.
- O cadastro apresenta campos de nome, e-mail, WhatsApp e profissão; valida esses valores no navegador e, no caminho de demonstração, gera dados de acesso e uma data de trial localmente.
- A área de gestão apresenta indicadores, pesquisa de clientes, edição de plano, status e fim do trial, além de mensagens pré-formatadas para abrir no WhatsApp.
- A navegação de histórico na área de gestão exibe apenas um aviso de funcionalidade futura.

## Como funciona

1. A página inicial oferece links para cadastro e painel.
2. No cadastro, o navegador valida os campos e tenta enviar os dados ao endpoint configurado; se a chamada falhar, apresenta uma simulação local de cadastro.
3. No painel, o login tenta autenticar pelo endpoint. Em caso de falha de rede, o código aceita qualquer credencial não vazia e cria uma sessão de demonstração no sessionStorage.
4. Após o login, o usuário informa um tema. O painel tenta solicitar a geração ao endpoint e, em caso de falha, monta textos de demonstração para os nove canais.
5. Os textos exibidos podem ser copiados ou reunidos em uma URI do WhatsApp para compartilhamento iniciado pelo navegador.
6. Na área de gestor, a tela de acesso consulta o endpoint; em caso de falha, o código entra no modo de demonstração e carrega um cliente de exemplo. As alterações tentam ser enviadas ao endpoint, mas também são aplicadas ao estado local da página.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página de apresentação com descrição de funcionalidades e planos, e links para cadastro e painel. |
| `cadastro/index.html` | Formulário de cadastro e fluxo de demonstração local. |
| `painel/index.html` | Interface de login e geração, visualização, cópia e compartilhamento de conteúdos. |
| `gestor/index.html` | Interface de gestão de clientes, planos e mensagens de WhatsApp. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Fetch API
- sessionStorage
- Clipboard API
- URI do WhatsApp

## Integrações e dados

- O código prevê chamadas POST a um endpoint do Google Apps Script para cadastro, autenticação, consulta e atualização de clientes e geração de conteúdo; o endereço está redigido na evidência.
- A página inicial descreve uso de Gemini, Google Sheets e Google Workspace, mas os arquivos fornecidos não comprovam que esses serviços estejam configurados ou operacionais.
- O compartilhamento com WhatsApp é iniciado pelo navegador por meio de links wa.me; não há evidência de envio automatizado pela API do WhatsApp.

## Execução e publicação

Páginas estáticas com lógica executada no navegador. As telas dependem de um endpoint externo para os fluxos reais previstos no código; quando há falha de rede, cadastro, acesso de gestor, login do painel e geração de conteúdo recorrem a comportamentos de demonstração locais. Não há evidência suficiente para confirmar backend, persistência, autenticação efetiva, envio de e-mail ou geração por IA em operação.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página de apresentação com descrição de funcionalidades e planos, e links para cadastro e painel. (13,386 bytes) |
| `cadastro/index.html` | Formulário de cadastro e fluxo de demonstração local. (10,505 bytes) |
| `gestor/index.html` | Interface de gestão de clientes, planos e mensagens de WhatsApp. (27,553 bytes) |
| `painel/index.html` | Interface de login e geração, visualização, cópia e compartilhamento de conteúdos. (17,574 bytes) |

## Limitações e cuidados

- Os planos, limites, histórico permanente, suporte, custos e benefícios são apresentados na interface, mas não são comprovados como implementados ou disponíveis.
- A alegação de envio de credenciais por e-mail aparece no texto do cadastro, porém não há implementação de envio de e-mail demonstrada nos arquivos.
- O caminho de demonstração do painel permite entrar com qualquer credencial não vazia quando a requisição falha; ele não comprova autenticação.
- No caminho de demonstração do cadastro, os dados de acesso são gerados localmente e não comprovam a criação de conta no servidor.
- A área de gestão contém dados de exemplo no caminho de demonstração e pode alterar apenas o estado local quando a atualização remota falha.
- Os textos exibidos pelo painel no modo de demonstração são marcados como simulação e não são resultados comprovados de Gemini.
- A página inicial descreve recursos comerciais que podem não corresponder às funções demonstradas pelo código.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `painel/index.html`
- `gestor/index.html`
