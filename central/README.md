# EU⁺ Central do Gestor

**Pasta:** `central/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web administrativa em português para gestão de rede comercial, ferramentas e planos, clientes, assinaturas, pagamentos e regras de comissão. Inclui uma tela de login com opções de e-mail e senha ou link por e-mail. A interface e o código demonstram integrações com Supabase, mas não comprovam que o serviço, os dados, a autenticação ou o ambiente estejam operacionais.

## Funcionalidades observadas

- A interface apresenta um dashboard com indicadores, pagamentos recentes e resumo operacional; o código consulta dados e calcula alguns indicadores a partir das tabelas do Supabase.
- O código permite listar, filtrar, cadastrar, editar, ativar ou inativar membros da rede comercial e promover membros entre níveis previstos.
- O código permite cadastrar e editar ferramentas e planos, além de alterar seus status.
- O código permite cadastrar e editar clientes, associá-los a um vendedor e gerar um identificador EU seguido por seis dígitos com base nos IDs carregados.
- O código permite registrar assinaturas de clientes, consultar as assinaturas existentes e exibir ferramenta, plano e status.
- A interface apresenta pagamentos recentes e dados financeiros; o código consulta pagamentos e calcula a receita confirmada do mês, sem implementar processamento de pagamentos.
- O código permite consultar e salvar percentuais e regras de comissão para vendedor, líder, gerente e diretor.
- A tela de login oferece autenticação por e-mail e senha e solicitação de link por e-mail; o código também verifica uma sessão existente e redireciona usuários conforme o papel detectado.
- A página administrativa chama uma verificação de acesso que restringe a entrada ao papel presidência.

## Como funciona

1. login.html verifica se existe sessão e, quando há, tenta identificar o papel do usuário para redirecioná-lo.
2. O usuário pode informar e-mail e senha ou solicitar um link de acesso por e-mail.
3. A detecção de papel consulta primeiro a rede_comercial e depois clientes; os destinos configurados incluem as páginas administrativa, gestor e cliente.
4. admin.html verifica o papel presidência e, se a verificação retornar um perfil, carrega registros e indicadores para as abas do painel.
5. Ações de cadastro e edição enviam operações ao Supabase; após sucesso, a página recarrega os dados do painel.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `admin.html` | Painel administrativo com abas de dashboard, rede comercial, ferramentas e planos, clientes e financeiro; contém interface, lógica de consulta e operações de gravação. |
| `login.html` | Tela de acesso com formulário de e-mail e senha e opção de solicitar link por e-mail. |
| `supabase.js` | Inicializa o cliente Supabase e implementa funções de autenticação, detecção de papel, redirecionamento e proteção de página. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Supabase JavaScript SDK v2 via CDN
- Supabase Auth e consultas ao banco via cliente Supabase
- Google Fonts

## Integrações e dados

- Supabase: autenticação e operações nas tabelas rede_comercial, clientes, ferramentas, planos, assinaturas, pagamentos e config_comissoes.
- CDN jsDelivr para carregar o SDK JavaScript do Supabase.
- Google Fonts para as famílias tipográficas Cormorant Garamond e DM Sans.

## Execução e publicação

Aplicação composta por páginas HTML com JavaScript executado no navegador. admin.html carrega supabase.js, valida o papel da sessão e usa o cliente Supabase para consultar e alterar registros. login.html usa as funções de autenticação definidas em supabase.js. As funcionalidades descritas são comprovadas pelo código fornecido; não há evidência de execução, disponibilidade do serviço, configuração do banco, existência dos registros ou sucesso de autenticação.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `admin.html` | Painel administrativo com abas de dashboard, rede comercial, ferramentas e planos, clientes e financeiro; contém interface, lógica de consulta e operações de gravação. (32,259 bytes) |
| `login.html` | Tela de acesso com formulário de e-mail e senha e opção de solicitar link por e-mail. (8,124 bytes) |
| `supabase.js` | Inicializa o cliente Supabase e implementa funções de autenticação, detecção de papel, redirecionamento e proteção de página. (6,291 bytes) |

## Limitações e cuidados

- O código referencia páginas gestor.html e cliente.html como destinos de redirecionamento, mas elas não estão entre os arquivos fornecidos; suas implementações e disponibilidade não podem ser confirmadas.
- O painel financeiro consulta dados de pagamentos, mas não implementa cobrança ou processamento por gateway.
- A listagem de pagamentos é limitada aos 50 registros mais recentes; o dashboard mostra até oito desses registros.
- O identificador de cliente é calculado com base nos IDs já carregados no navegador; não há evidência de geração atômica ou proteção contra duplicidade concorrente.
- A proteção de acesso à página é implementada no cliente; os arquivos fornecidos não demonstram políticas de autorização do banco ou controles no servidor.
- A existência e o funcionamento do projeto no Supabase, das contas, dos dados e da entrega de e-mails não podem ser confirmados a partir do código.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `admin.html`
- `login.html`
- `supabase.js`
