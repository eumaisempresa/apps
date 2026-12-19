# Fluent⁺ — EU⁺ Executivo

**Pasta:** `fluentmais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML para apresentar o Fluent⁺, exibir um formulário de cadastro e oferecer interfaces de aluno e gestor. O código completo de páginas arquivadas implementa uma interface de missões e chat que se comunica com um endpoint externo, mas os arquivos fornecidos não comprovam que esse serviço esteja disponível ou operacional. As extrações de painel e gestor permitem descrever suas interfaces, não confirmar seu funcionamento.

## Funcionalidades observadas

- Interface de apresentação do serviço, com descrição de benefícios e links de contato.
- Formulário de cadastro com nome, e-mail, WhatsApp e nível estimado de inglês; o código envia esses dados, junto a um plano de trial, a um endpoint externo.
- Painel do aluno com login por e-mail e senha, recuperação de senha e carregamento de missões após autenticação.
- Missões filtráveis por nível e categoria; planos elegíveis também exibem uma opção de chat livre.
- Chat para prática de inglês com envio de texto ou voz, respostas, correções, feedbacks e quizzes conforme o retorno do backend.
- Síntese de fala no navegador, reconhecimento de voz via Web Speech API e consulta de palavras selecionadas ao serviço dictionaryapi.dev.
- Exibição de mensagens restantes, estados de limite/expiração e chamadas para solicitar upgrade por WhatsApp; o histórico do chat livre é mantido em `sessionStorage`.
- Central administrativa com autenticação por senha de gestor, consulta de alunos, visualização de plano/status e ações para atualizar plano, resetar senha, excluir aluno ou iniciar contato de upgrade via WhatsApp.

## Como funciona

1. A página inicial apresenta a proposta do Fluent⁺ e encaminha o visitante ao cadastro.
2. O formulário coleta dados de cadastro e envia uma requisição ao endpoint externo. Se a resposta indicar sucesso, a interface exibe uma confirmação e oferece links para continuar.
3. No painel atual, o aluno entra com e-mail e senha; o backend valida o acesso e retorna informações de conta, plano e limites. A interface então busca as missões, que podem ser filtradas antes de iniciar uma simulação.
4. Mensagens digitadas ou captadas por voz são enviadas ao backend. A interface trata respostas de sucesso, fallback, bloqueio e falha de conexão; a disponibilidade real depende do serviço externo.
5. Na central de gestor, a senha informada é validada ao solicitar a lista de alunos. Após sucesso, o painel permite atualizar plano na planilha, solicitar reset de senha, excluir cadastro e gerar link de WhatsApp para upgrade. O token de gestor fica em `sessionStorage` durante a sessão.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página de apresentação do Fluent⁺, com chamada para cadastro e canais de contato. |
| `cadastro/index.html` | Formulário de cadastro e tela de confirmação; o JavaScript envia uma requisição a um endpoint externo. |
| `arquivados/index.html` | Versão arquivada da interface de aluno, com login, missões, chat, voz, leitura em voz alta e consulta de dicionário. |
| `arquivados/index2.html` | Outra versão arquivada da interface de aluno, com login, missões, chat e recursos de voz e dicionário. |
| `painel/index.html` | Interface do aluno com autenticação, filtros de missões, chat, recursos de voz, dicionário e controles de limite de plano. |
| `gestor/index.html` | Central administrativa com autenticação de gestor, tabela de alunos e ações de administração de planos, senhas e cadastros. |

## Tecnologias

- HTML, CSS e JavaScript no navegador
- Fetch API para requisições HTTP nas páginas com código disponível
- Web Speech API: SpeechRecognition ou webkitSpeechRecognition e speechSynthesis
- sessionStorage para histórico de chat na implementação arquivada
- Google Fonts

## Integrações e dados

- Endpoint externo referido no código como Google Apps Script, com endereço redigido nos dados fornecidos.
- API pública dictionaryapi.dev para consulta de entradas em inglês na implementação arquivada.
- Links externos para WhatsApp, e-mail, portal e redes sociais na página de apresentação e nas interfaces.

## Execução e publicação

As páginas fornecidas são implementações de front-end. Cadastro, autenticação, recuperação de senha, carregamento de missões, chat e administração dependem de um endpoint externo; sua disponibilidade e o funcionamento em produção não foram testados. A interface do gestor executa operações que podem alterar ou excluir registros, portanto deve ser usada somente por pessoa autorizada e após confirmar o ambiente e os dados envolvidos.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página de apresentação do Fluent⁺, com chamada para cadastro e canais de contato. (14,932 bytes) |
| `arquivados/index.html` | Versão arquivada da interface de aluno, com login, missões, chat, voz, leitura em voz alta e consulta de dicionário. (31,243 bytes) |
| `arquivados/index2.html` | Outra versão arquivada da interface de aluno, com login, missões, chat e recursos de voz e dicionário. (33,594 bytes) |
| `cadastro/index.html` | Formulário de cadastro e tela de confirmação; o JavaScript envia uma requisição a um endpoint externo. (11,461 bytes) |
| `gestor/index.html` | Central administrativa com autenticação, listagem de alunos e operações de gestão. (23,310 bytes) |
| `painel/index.html` | Painel do aluno com login, missões, chat e recursos de voz e dicionário. (36,032 bytes) |

## Limitações e cuidados

- A página inicial descreve recursos como análise de fala, histórico de evolução e controle de dados; essas alegações comerciais não são comprovadas pelo código da página inicial.
- As funções de login, cadastro e chat nas páginas com JavaScript dependem de um endpoint externo cuja operação não é verificada pelos arquivos.
- As páginas em `arquivados/` são versões distintas e não devem ser tomadas como prova do comportamento das páginas atuais.
- O reconhecimento de voz e a síntese de fala dependem do suporte do navegador e das permissões aplicáveis.
- A autenticação por senha no navegador não substitui controles seguros no servidor. Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; endpoints e tokens sensíveis foram omitidos desta documentação.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `arquivados/index.html`
- `arquivados/index2.html`
- `painel/index.html`
- `gestor/index.html`
