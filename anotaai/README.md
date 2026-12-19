# Anota Aí+

**Pasta:** `anotaai/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de três páginas HTML para cadastro de negócios, acesso a um painel de clientes e uma área de gestão master. A interface apresenta recursos de cadastro e consulta, enquanto o código implementa chamadas a um endpoint do Google Apps Script, cujo endereço foi redigido nas evidências.

## Funcionalidades observadas

- Cadastro de empresa, responsável, segmento, e-mail corporativo e WhatsApp, com opção de especificar outro segmento.
- Tela de recuperação de senha por e-mail.
- Exibição de identificador de cliente, e-mail e senha retornados após cadastro bem-sucedido; botão para compartilhar esses dados pelo WhatsApp.
- Tela de login do painel com indicadores de clientes, ativos, inativos e saldo total, além de tabela de clientes.
- Tela de login administrativo com tabela de empresas, responsáveis, planos, status e datas de início, e botão para sincronizar os dados.
- Botões “Gerenciar” aparecem nas tabelas, mas não há implementação de ação associada a eles no código fornecido.

## Como funciona

1. Na página de cadastro, o envio do formulário monta parâmetros e carrega um script externo com ação de cadastro e callback.
2. Se a resposta do callback indicar sucesso, a página oculta o formulário e mostra os dados retornados. O botão de WhatsApp monta uma mensagem com esses dados.
3. A recuperação de senha chama o endpoint com o e-mail informado e apresenta a mensagem retornada.
4. No painel, o login chama uma ação externa; em caso de sucesso, a página exibe a área principal e solicita os dados associados ao identificador retornado.
5. Na gestão master, o login solicita dados administrativos; após sucesso, a página exibe a tabela. O botão de sincronização repete a solicitação.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `cadastro/index.html` | Formulário de cadastro e telas de confirmação e recuperação de senha. |
| `painel/index.html` | Login e interface do painel de clientes. |
| `gestor/index.html` | Login administrativo e interface de gestão master. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Bootstrap 5.3.0 por CDN
- Google Fonts por CDN

## Integrações e dados

- Chamadas JSONP por inserção dinâmica de elementos script para um endpoint Google Apps Script, com ações de cadastro, recuperação de senha, login e consulta de dados.
- Link para compartilhamento via WhatsApp usando wa.me.

## Execução e publicação

As três páginas podem ser abertas separadamente no navegador. O código depende de respostas do endpoint externo para concluir cadastro, recuperação de senha, autenticação e carregamento de dados. O endpoint está redigido nas evidências; portanto, não é possível verificar sua implementação nem confirmar que as integrações ou serviços estejam operacionais.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `cadastro/index.html` | Formulário de cadastro e telas de confirmação e recuperação de senha. (11,360 bytes) |
| `gestor/index.html` | Login administrativo e interface de gestão master. (5,575 bytes) |
| `painel/index.html` | Login e interface do painel de clientes. (7,912 bytes) |

## Limitações e cuidados

- A oferta de sete dias de acesso premium é texto apresentado na interface; o código fornecido não comprova a concessão desse acesso.
- Os fluxos de login e cadastro dependem de respostas externas e não demonstram, por si só, que existam contas, dados ou autenticação funcionais.
- Os botões “Gerenciar” são exibidos, mas não têm comportamento funcional implementado no JavaScript fornecido.
- As páginas inserem valores retornados externamente com innerHTML nas linhas das tabelas; o código não mostra uma etapa de sanitização desses valores.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `cadastro/index.html`
- `painel/index.html`
- `gestor/index.html`
