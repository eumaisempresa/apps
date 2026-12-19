# Eu na Universidade

**Pasta:** `eunauniversidade/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web de preparação para o ENEM, com área de treino para estudantes e painel de gestão. O código implementa a interface e o envio de operações a uma API configurada externamente; a implementação dessa API não está entre os arquivos fornecidos.

## Funcionalidades observadas

- Interface de cadastro, login, recuperação de acesso, troca obrigatória de senha no primeiro acesso e alteração de senha.
- Área de treino com seleção de matéria e modos de treino novo, reforço de erros e revisão de acertos.
- Exibição de questões, alternativas, imagens, correção, explicação e dica após o envio de uma resposta.
- Acompanhamento de desempenho por mês, matéria e evolução mensal.
- Opções de aumentar o texto da questão e ouvi-la por síntese de voz do navegador.
- Interface de acesso completo com opções de planos e solicitação de pagamento por PIX ou cartão.
- Painel de gestão com interfaces para analisar pagamentos, acompanhar clientes, criar planos e preparar questões de simulação.
- Geração local de uma linha TSV para copiar uma questão de simulação para uma planilha.

## Como funciona

1. A página principal apresenta cadastro e login; após autenticação, o código consulta a API para carregar dados do usuário, matérias, desempenho e questões.
2. No treino, o estudante seleciona uma matéria ou modo, recebe uma questão, envia uma alternativa e pode consultar a correção. O código solicita a atualização da performance após a resposta.
3. Se a API retornar uma condição de bloqueio de acesso, o código abre a interface de planos e permite solicitar pagamento.
4. A área de gestão apresenta login e, após a resposta de uma chamada administrativa, carrega listas de pagamentos e clientes. As ações de aprovação, exclusão, comunicação e cadastro são enviadas à API.
5. O formulário de questão de simulação monta uma linha TSV no navegador; a interface orienta o gestor a copiá-la para uma planilha.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Estrutura da interface principal: autenticação, treino, desempenho, modais de senha e pagamento. |
| `app.js` | Comportamento da aplicação principal, incluindo chamadas à API, autenticação no cliente, treino, desempenho, pagamentos e recursos do navegador. |
| `styles.css` | Estilos e apresentação responsiva da aplicação principal. |
| `gestor/index.html` | Estrutura da interface do painel de gestão. |
| `gestor/app.js` | Comportamento do painel de gestão, incluindo chamadas administrativas à API e geração de TSV no navegador. |
| `gestor/styles.html` | Conteúdo de estilos fornecido para o painel de gestão. |
| `config.gs` | Arquivo de configuração listado entre os arquivos fornecidos; seu conteúdo não está disponível nas evidências apresentadas. |

## Tecnologias

- HTML, CSS e JavaScript no navegador
- Fetch API e JSON para requisições
- localStorage na aplicação principal e sessionStorage no painel de gestão
- SpeechSynthesis API para leitura em voz alta
- Clipboard API para copiar o PIX

## Integrações e dados

- API HTTP configurada por meio de window.EU_CONFIG.API_URL; o código envia operações como login, cadastro, consulta de questões e desempenho, pagamentos e ações administrativas.
- Links para WhatsApp construídos no painel de gestão e uso de links de e-mail por mailto.
- Interface preparada para links de checkout Asaas e solicitações de pagamento; o código também permite encaminhar comprovante por WhatsApp.

## Execução e publicação

A aplicação é executada no navegador. Os arquivos de cliente fazem requisições POST com JSON para o endereço definido em window.EU_CONFIG.API_URL. O código também espera configuração de links legais na aplicação principal. Não há, entre as evidências fornecidas, implementação do serviço de API nem confirmação de configuração, implantação ou funcionamento de serviços externos.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `app.js` | Comportamento da aplicação principal, incluindo chamadas à API, autenticação no cliente, treino, desempenho, pagamentos e recursos do navegador. (13,250 bytes) |
| `config.gs` | Arquivo de configuração listado entre os arquivos fornecidos; seu conteúdo não está disponível nas evidências apresentadas. (416 bytes) |
| `index.html` | Estrutura da interface principal: autenticação, treino, desempenho, modais de senha e pagamento. (6,252 bytes) |
| `styles.css` | Estilos e apresentação responsiva da aplicação principal. (10,299 bytes) |
| `gestor/app.js` | Comportamento do painel de gestão, incluindo chamadas administrativas à API e geração de TSV no navegador. (9,109 bytes) |
| `gestor/index.html` | Estrutura da interface do painel de gestão. (5,391 bytes) |
| `gestor/styles.html` | Conteúdo de estilos fornecido para o painel de gestão. (5,356 bytes) |

## Limitações e cuidados

- Os recursos descritos nas interfaces — como cadastro, envio de senha por e-mail, acesso gratuito por matéria, liberação após pagamento e confirmação de pagamentos — dependem de respostas e regras da API; os arquivos disponíveis não comprovam que essas operações estejam funcionando.
- As chamadas de autenticação e administração no cliente não comprovam a existência de contas, autenticação segura, autorização no servidor ou dados reais.
- A configuração de API e dos links legais é referenciada por JavaScript, mas não há evidência fornecida do conteúdo que define esses valores.
- O arquivo gestor/index.html referencia styles.css, enquanto o arquivo de estilos do gestor listado é gestor/styles.html; as evidências não mostram como essa diferença é resolvida na execução.
- A geração TSV da questão de simulação ocorre no navegador e não demonstra gravação automática em planilha.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `app.js`
- `index.html`
- `styles.css`
- `gestor/app.js`
- `gestor/index.html`
- `gestor/styles.html`
