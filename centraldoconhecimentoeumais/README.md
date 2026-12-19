# Central do Conhecimento EU+ — Painel do Drive

**Pasta:** `centraldoconhecimentoeumais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web de página única, em português, para navegar por áreas e mapeamentos de pastas e documentos do Drive. A interface inclui busca, criação de itens, agenda de revisões e assistente de IA. O código implementa chamadas a um Web App do Google Apps Script configurado no HTML, mas os arquivos fornecidos não incluem o backend nem comprovam a disponibilidade dos serviços ou dos dados.

## Funcionalidades observadas

- Interface com áreas Central, Projetos, Produtos e Biblioteca.
- Busca textual que filtra os dados carregados no navegador.
- Exibição hierárquica de pastas e subpastas; links para abrir itens no Drive quando há URLs nos dados.
- Ações na interface para criar pastas e arquivos, incluindo Google Docs, Sheets, Slides, texto e Markdown.
- Agenda de revisões com interface para listar, programar, editar, concluir e excluir revisões.
- Assistente de IA flutuante, com histórico de conversa na sessão e ações para apontar documento ou pasta como contexto.
- Interface para atualizar ou reprocessar mapeamentos por área.
- Tela de acesso por senha, renovação de sessão e botão para sair.

## Como funciona

1. A página apresenta uma tela de acesso por senha.
2. Após uma resposta de login considerada válida pelo código, a aplicação abre e solicita os dados da área Central; as demais áreas carregam seus dados ao serem acessadas.
3. Os resultados são armazenados em cache no navegador e renderizados em listas ou árvores; a busca filtra os dados já carregados.
4. Ações de criação, agenda, atualização do mapeamento e assistente enviam solicitações ao endpoint configurado no código.
5. O assistente pode receber IDs de documentos ou pastas selecionados e envia contexto e parte do histórico de conversa na solicitação.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página única com estrutura HTML, estilos CSS e JavaScript do cliente; contém telas, modais, navegação, renderização e chamadas ao backend. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Fetch API
- localStorage
- Google Fonts: IBM Plex Serif, IBM Plex Sans e IBM Plex Mono

## Integrações e dados

- Google Apps Script Web App: o cliente envia ações por requisições GET; o endpoint está redigido na evidência fornecida.
- Google Drive e uma planilha: são integrações esperadas pelas ações e pelos textos da interface, mas a implementação do servidor não foi fornecida.
- Assistente de IA: o cliente envia perguntas, histórico e IDs de contexto ao mesmo endpoint configurado; o processamento da IA não está incluído.

## Execução e publicação

O HTML contém a implementação do cliente. Ela monta solicitações com uma ação, token e payload serializado na query string, interpreta respostas JSON e usa tokens e prazos de sessão armazenados em localStorage. Entre as ações chamadas estão login, carregamento de dados, criação de itens, operações de revisão, remapeamento, consulta de status e perguntas à IA. O código permite concluir que essas chamadas estão implementadas no navegador, mas não que o servidor, as permissões, os dados ou as operações estejam funcionais.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página única com estrutura HTML, estilos CSS e JavaScript do cliente; contém telas, modais, navegação, renderização e chamadas ao backend. (68,050 bytes) |

## Limitações e cuidados

- A interface descreve funcionalidades como criação no Drive, revisões em planilha e análise por IA; a operação efetiva dessas funções depende do backend, que não está entre os arquivos fornecidos.
- Os textos de interface e as chamadas do cliente não comprovam que o Web App esteja publicado, acessível ou configurado corretamente.
- Os dados, contas, permissões de Drive, autenticação e ambiente de produção não foram verificados.
- A busca filtra os registros já carregados pelo cliente; o código fornecido não demonstra busca em tempo real diretamente no Drive.
- A tela de configuração informa que a conexão está configurada, mas esse texto, por si só, não confirma a disponibilidade do serviço.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
