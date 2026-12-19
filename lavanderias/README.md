# Lavanderia · Gestão

**Pasta:** `lavanderias/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web de gestão de lavanderia, com interface em português para acompanhar clientes, pedidos e etapas de produção e, para o perfil Dono, produtos/planos e movimentações financeiras. O código implementa uma interface que envia operações a uma API externa; os arquivos fornecidos não comprovam que essa API ou os dados estejam disponíveis.

## Funcionalidades observadas

- Login e recuperação de senha por e-mail: recursos apresentados pela interface e associados a chamadas de API; o funcionamento do serviço de autenticação não é verificável aqui.
- Painel com indicadores de clientes, produção e financeiro, seleção de competência, comparação de despesas e opção de imprimir/salvar o painel como PDF pelo navegador.
- Cadastro, busca, edição e histórico de clientes, com opções de registrar pagamentos e recargas de planos.
- Registro e edição de pedidos, filtros por etapa, avanço de status, cancelamento e relatório de produção para impressão.
- Cadastro e edição de planos, serviços avulsos e produtos de despesa, além de formulários para receitas e despesas.
- Menu condicionado ao perfil: a interface limita Produtos e Financeiro ao perfil Dono; há também opção de criação de usuário de operação nesse perfil.
- Atalhos para iniciar conversa no WhatsApp com clientes que tenham número cadastrado.

## Como funciona

1. A página exibe uma tela de login. Se houver token e usuário salvos no armazenamento local, o código tenta validar a sessão chamando o painel antes de abrir a aplicação.
2. Após a entrada, a navegação inferior abre Painel, Clientes e Produção; Produtos e Financeiro são incluídos para o perfil Dono.
3. As telas buscam dados e enviam ações de cadastro, edição e atualização à API configurada no código. Os resultados e erros são apresentados na interface.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página única com marcação, estilos e JavaScript da interface, lógica de navegação, estado local e chamadas à API. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Fetch API
- localStorage
- window.print() para relatórios imprimíveis/PDF

## Integrações e dados

- API externa chamada por requisições HTTP POST com ações e parâmetros em JSON; o código menciona um endpoint Google Apps Script, mas o endereço está redigido nas evidências.
- Links wa.me para abrir conversas no WhatsApp.
- Google Fonts (Fraunces e Inter).

## Execução e publicação

Aplicação front-end executada no navegador. O código persiste token e dados básicos do usuário em localStorage e chama a API externa para autenticação, carregamento e alteração de dados. Não há, entre os arquivos fornecidos, implementação do servidor nem evidência de que a API, contas, envio de e-mails ou armazenamento remoto estejam operacionais.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página única com marcação, estilos e JavaScript da interface, lógica de navegação, estado local e chamadas à API. (78,918 bytes) |

## Limitações e cuidados

- Os recursos descritos correspondem ao que a interface e o JavaScript cliente implementam ou solicitam; não comprovam que as operações sejam concluídas no serviço remoto.
- A tela de login, recuperação de senha e gerenciamento de usuários dependem da API externa; seu comportamento no servidor não pode ser confirmado.
- O controle de perfil no código cliente condiciona a navegação e algumas ações da interface, mas não comprova autorização efetiva no servidor.
- A exportação de relatórios chama a impressão do navegador; não há implementação de geração de arquivo PDF independente do navegador.
- A dependência de fontes é carregada de Google Fonts quando disponível.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
