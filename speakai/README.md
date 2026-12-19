# Speak AI⁺

**Pasta:** `speakai/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Site estático em português brasileiro com uma página de apresentação e telas de cadastro, acesso do aluno e gestão. O código dessas telas implementa chamadas a um endpoint do Google Apps Script, mas o endereço está redigido no material fornecido; portanto, não é possível confirmar a integração ou a operação dos serviços.

## Funcionalidades observadas

- Página institucional com descrição do produto, chamada para cadastro e links para canais externos.
- Formulário de cadastro que coleta nome, e-mail, WhatsApp e nível estimado de inglês.
- Tela do aluno com campos de login, conversa por texto e entrada de voz via Web Speech API, se disponível no navegador.
- Painel de gestão com interface para listar alunos, alterar planos, iniciar ações de upgrade por WhatsApp, solicitar redefinição de senha e exclusão.
- Interfaces com layout responsivo e identidade visual escura com detalhes dourados.

## Como funciona

1. A página inicial apresenta o Speak AI⁺ e direciona o botão de ingresso para a página de cadastro.
2. O cadastro envia os dados preenchidos ao endpoint configurado no código. Se a resposta indicar sucesso, a interface exibe o e-mail informado e oferece links para WhatsApp e para a página do aluno.
3. Na página do aluno, o usuário informa e-mail e senha. Após resposta de sucesso do endpoint, a tela de conversa é exibida; mensagens de texto ou transcrições de voz são enviadas ao backend.
4. Na página do gestor, a senha informada é enviada em uma solicitação de listagem. Se a resposta indicar sucesso, o painel renderiza os registros; as ações disponíveis enviam solicitações de edição, redefinição ou exclusão.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página institucional, apresentação dos recursos e links de contato. |
| `cadastro/index.html` | Formulário de cadastro e interface de confirmação. |
| `aluno/index.html` | Interface de login e conversa do aluno, com entrada de texto e voz. |
| `gestor/index.html` | Interface de acesso e painel de gestão de alunos e planos. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- Fetch API
- Web Speech API (SpeechRecognition ou webkitSpeechRecognition)
- sessionStorage no painel de gestão
- Google Fonts

## Integrações e dados

- Google Apps Script por requisições HTTP GET e POST, previsto no código; o endpoint está redigido e a integração não pode ser verificada.
- WhatsApp por links wa.me gerados para contato ou envio de mensagem iniciado pelo usuário.
- Links para site institucional, LinkedIn e Instagram.
- Web Speech API do navegador para reconhecimento de fala, quando suportada.

## Execução e publicação

As quatro páginas são documentos HTML com estilos e scripts embutidos; não há fontes de backend entre os arquivos fornecidos. As funções de negócio dependem das respostas esperadas de um endpoint externo não identificável no material. O funcionamento de cadastro, autenticação, persistência, gestão de contas e envio de mensagens não está confirmado. O reconhecimento de voz é implementado no cliente, mas depende do suporte do navegador.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página institucional, apresentação dos recursos e links de contato. (14,923 bytes) |
| `aluno/index.html` | Interface de login e conversa do aluno, com entrada de texto e voz. (15,280 bytes) |
| `cadastro/index.html` | Formulário de cadastro e interface de confirmação. (11,434 bytes) |
| `gestor/index.html` | Interface de acesso e painel de gestão de alunos e planos. (23,316 bytes) |

## Limitações e cuidados

- Os recursos descritos na página institucional, como análise adaptada, histórico Shadow Tracker e controle de dados, são afirmações da interface; não há implementação correspondente demonstrada nos arquivos fornecidos.
- A tela do aluno prevê login e interação com um backend, mas não há backend nem endpoint utilizável disponível para confirmar autenticação ou processamento das mensagens.
- O painel apresenta ações para gerir registros e planos, mas elas dependem do serviço externo e não comprovam que essas operações sejam realizadas.
- O texto do cadastro promete envio automático de credenciais por e-mail; o código fornecido apenas espera uma resposta do endpoint e não demonstra o envio pelo próprio site.
- A opção de WhatsApp abre uma conversa com texto pré-preenchido; o código não envia a mensagem automaticamente.
- Não há evidência suficiente para afirmar que os serviços, dados, contas, autenticação ou ambiente de produção estejam operacionais.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `aluno/index.html`
- `gestor/index.html`
