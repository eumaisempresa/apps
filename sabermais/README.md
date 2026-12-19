# Saber+ — Ambiente de aprendizagem e gestão AILs

**Pasta:** `sabermais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML para o Saber+, apresentado como ambiente personalizado de aprendizagem, com uma página institucional, interfaces de cadastro e acesso de alunos e um console de gestão. O código implementa interações no navegador e chamadas a um endpoint Google Apps Script, mas não comprova que o serviço remoto, contas ou operações estejam disponíveis.

## Funcionalidades observadas

- Página institucional descreve possibilidades como trilhas, biblioteca de materiais, caderno de insights e gestão de comunidades; esclarece que os recursos dependem da configuração de cada projeto.
- Formulário de cadastro coleta nome, e-mail, WhatsApp e profissão, valida campos e aceite dos termos no navegador e envia os dados a um endpoint externo.
- Após resposta de sucesso do endpoint, a interface de cadastro exibe credenciais retornadas e monta um link de WhatsApp para compartilhá-las.
- Interface de login de alunos solicita e-mail e senha e contém fluxos para recuperação de senha e alteração de senha via chamadas externas.
- Painel de aprendizagem inclui seleção de curso e aula, indicação de progresso, marcação de conclusão, conteúdo de aula e campo de anotações.
- A interface do aluno contém fluxo de interesse e abertura de checkout quando a resposta remota inclui um link.
- Console de gestão apresenta filtros, tabela de alunos, exportação CSV, links de contato pelo WhatsApp e ação para solicitar liberação manual de curso.
- Interfaces têm estilos responsivos e carregam fontes e ícones de provedores externos.

## Como funciona

1. A página principal apresenta o Saber+ e direciona para contato ou para a seção de arquitetura.
2. Em cadastro, o usuário preenche e envia o formulário; o código faz validações locais e envia um pedido ao endpoint configurado. A tela de sucesso só é mostrada se a resposta indicar sucesso.
3. No login, as credenciais são enviadas ao endpoint; se ele retornar autorização, o navegador grava dados de sessão no localStorage e carrega o menu de cursos.
4. No ambiente de aprendizagem, a seleção de curso e aula aciona requisições de conteúdo. O código também envia pedidos para salvar progresso e anotações.
5. O console de gestão pede autenticação ao endpoint e, em caso de autorização, carrega os dados do painel; filtros e exportação CSV são executados no navegador.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página institucional e apresentação das possibilidades do Saber+; links para contato e conteúdo conceitual. |
| `cadastro/index.html` | Formulário de cadastro, validação no navegador e interface de confirmação condicionada à resposta do serviço externo. |
| `login/login.html` | Interface do aluno para login, cursos, aulas, progresso, anotações e ações que dependem do endpoint externo. |
| `gestor/index.html` | Console de gestão com autenticação solicitada ao serviço externo, filtros, tabela, exportação e ações de relacionamento. |

## Tecnologias

- HTML
- CSS
- JavaScript executado no navegador
- Fetch API
- localStorage
- Geração de arquivo CSV no navegador
- Google Fonts
- Font Awesome

## Integrações e dados

- Google Apps Script é referido no código como destino das chamadas de cadastro, autenticação, dados de cursos e alunos, progresso, anotações e outras ações; o endpoint foi redigido nas evidências.
- Links e mensagens preparados para WhatsApp.
- Links externos de contato, redes sociais e checkout retornado pelo serviço remoto.

## Execução e publicação

São páginas HTML estáticas com CSS e JavaScript embutidos. Parte das interações ocorre localmente, como validação de formulário, filtragem dos dados já carregados e geração de CSV. Cadastro, autenticação, recuperação de senha, dados de cursos e gestão dependem de respostas do endpoint externo indicado no código; as evidências não permitem verificar sua disponibilidade nem o funcionamento do backend.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página institucional e apresentação das possibilidades do Saber+; links para contato e conteúdo conceitual. (22,733 bytes) |
| `cadastro/index.html` | Formulário de cadastro, validação no navegador e interface de confirmação condicionada à resposta do serviço externo. (18,659 bytes) |
| `gestor/index.html` | Console de gestão com autenticação solicitada ao serviço externo, filtros, tabela, exportação e ações de relacionamento. (15,650 bytes) |
| `login/login.html` | Interface do aluno para login, cursos, aulas, progresso, anotações e ações que dependem do endpoint externo. (38,183 bytes) |

## Limitações e cuidados

- Os recursos descritos na página institucional são possibilidades de configuração, não funcionalidades confirmadas para todos os projetos.
- A presença de formulários e chamadas fetch comprova a implementação de solicitações no cliente, não o sucesso de cadastro, autenticação, pagamento, envio de mensagens ou persistência de dados.
- O código do cliente usa localStorage para manter dados de sessão; as evidências não demonstram as propriedades de segurança ou a arquitetura de autenticação do serviço remoto.
- O console constrói partes de sua tabela com dados recebidos do endpoint. Não há evidência suficiente para avaliar a segurança, a qualidade ou a origem desses dados.
- Fontes e ícones dependem de recursos externos.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `gestor/index.html`
- `login/login.html`
