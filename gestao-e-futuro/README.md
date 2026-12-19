# Gestão e Futuro⁺

**Pasta:** `gestao-e-futuro/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Portal web de revista digital sobre liderança, gestão e inteligência artificial, acompanhado de uma interface de gestão editorial. O código implementa carregamento de matérias e tópicos por requisições a um Google Apps Script; não há evidência fornecida sobre a disponibilidade ou o funcionamento desse serviço externo.

## Funcionalidades observadas

- Portal público com abas para edições e matérias e para fórum de liderança.
- Cartões de matérias e leitor em janela modal no portal principal.
- Página de leitura com campos para título, resumo, conteúdo, citação, nota do editor, aprendizados, práticas e tags.
- Painel editorial com tela de acesso, lista de artigos e formulário de publicação.
- Formulário com contadores de caracteres ou palavras e cálculo estimado do tempo de leitura.
- Ação de análise por IA, identificada na interface como análise com Gemini.
- Layout responsivo e identidade visual escura com detalhes dourados; a página de matéria usa uma área de leitura clara.
- O fórum exibe um comentário fixo de exemplo e oferece controles para abrir comentários e redigir uma resposta.

## Como funciona

1. Ao carregar index.html, o JavaScript solicita matérias ao endpoint configurado e monta cartões. Selecionar “Ler Matéria Completa” abre o conteúdo correspondente em um modal.
2. A aba do fórum solicita tópicos ao endpoint e apresenta os resultados. O botão de comentários alterna a visibilidade da área de interação.
3. materia.html lê o parâmetro id da URL, solicita a lista de matérias e renderiza os dados correspondentes, ou apresenta mensagens de erro e de matéria não encontrada.
4. Em gestor/index.html, o usuário insere uma senha; a interface envia uma solicitação de login e, se receber status de sucesso, mostra o painel e grava valores de sessão no sessionStorage.
5. No painel, o usuário pode solicitar a lista de artigos, preencher um formulário, pedir análise por IA ou enviar uma nova publicação ao endpoint configurado.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Portal público de edições e matérias, leitor em modal e interface de fórum. |
| `materia.html` | Modelo de leitura de uma matéria, preenchido no navegador a partir do id da URL e de dados obtidos externamente. |
| `gestor/index.html` | Interface de gestão editorial para acesso, listagem e envio de publicações. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- Fetch API
- sessionStorage
- Google Fonts

## Integrações e dados

- Google Apps Script, chamado pelo navegador para login, listagem de matérias, fórum, análise e publicação; o endpoint aparece redigido nos arquivos fornecidos.
- Gemini é mencionado na interface e na operação de análise solicitada ao Apps Script; a implementação do serviço de IA não está entre os arquivos fornecidos.
- Google Fonts para as famílias tipográficas referenciadas.

## Execução e publicação

São páginas estáticas com lógica executada no navegador. O portal público e a página de matéria fazem requisições fetch ao endpoint configurado; o painel envia solicitações POST para login, análise e publicação e uma solicitação de listagem. A interface de acesso grava um marcador e a senha inserida no sessionStorage após resposta de sucesso. O código disponível não inclui a implementação do Apps Script, portanto não comprova o funcionamento das operações externas, a persistência dos dados nem a segurança da autenticação.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Portal público de edições e matérias, leitor em modal e interface de fórum. (20,121 bytes) |
| `materia.html` | Modelo de leitura de uma matéria, preenchido no navegador a partir do id da URL e de dados obtidos externamente. (26,035 bytes) |
| `gestor/index.html` | Interface de gestão editorial para acesso, listagem e envio de publicações. (24,504 bytes) |

## Limitações e cuidados

- Na página `gestor/index.html`, o link gerado para a matéria usa `materia.html?id=...` relativo à pasta `gestor/`; não há `gestor/materia.html` na pasta, portanto esse caminho pode falhar.
- Os recursos apresentados como publicação, análise por IA e consulta a matérias dependem de um serviço externo cuja implementação e disponibilidade não são demonstradas.
- A resposta do fórum não é enviada pelo código mostrado: enviarResposta apenas verifica se o campo não está vazio, mostra um alerta de envio para moderação e limpa o campo.
- O comentário de exemplo exibido no fórum está fixo no HTML gerado; não é carregado como comentário associado a cada tópico.
- A tela de login depende de uma resposta do endpoint. O marcador de sessão autenticada é armazenado no navegador, e a senha é mantida no sessionStorage pelo código; isso, por si só, não comprova uma autenticação segura.
- Os arquivos inserem valores recebidos externamente em alguns trechos via innerHTML. A segurança e a validação desses dados não podem ser confirmadas sem a implementação e os dados do serviço externo.
- A interface contém textos de sucesso e nomes de recursos, mas eles não comprovam que publicação, moderação, contas, serviços ou dados estejam operacionais.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `materia.html`
- `gestor/index.html`

**Origem observada:** repositório `eumaisempresa/ails`, pasta `gestao-e-futuro/`.
