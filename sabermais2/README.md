# Saber⁺ — EU⁺ Executivo

**Pasta:** `sabermais2/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas estáticas para apresentar a plataforma Saber⁺, exibir planos e curso, oferecer cadastro e interfaces de painel para alunos e gestores. O código implementa chamadas a um endpoint do Google Apps Script para operações de cadastro, autenticação, consulta e atualização, mas os endpoints estão redigidos e não há evidência de que os serviços estejam disponíveis ou operacionais.

## Funcionalidades observadas

- Interface inicial apresenta o curso sobre inteligência artificial, módulos e planos Free, Freemium, Básico, Premium e Personalizado.
- A página de cadastro solicita nome, e-mail, WhatsApp, cargo, empresa e plano; o código gera um identificador e uma senha provisória e envia os dados em uma requisição POST.
- A página do gestor contém uma tela de autenticação, cartões de KPIs, tabela de alunos, seletor de plano e ações para abrir mensagens predefinidas por WhatsApp ou e-mail.
- O painel do aluno contém telas de login e recuperação de senha, seletor de curso, cronograma de aulas, conteúdo, indicadores de leitura e opção de marcar aulas como concluídas.
- O código do painel do aluno calcula o progresso e guarda a conclusão de aulas em localStorage.
- A interface do painel inclui anotações, suporte via WhatsApp, links sociais e uma chamada para upgrade.
- A interface divulga sincronização de anotações em nuvem e envio de credenciais por e-mail; esses resultados são apresentados pela interface, mas não são comprovados pelos arquivos.

## Como funciona

1. A página inicial direciona os visitantes ao cadastro ou ao painel do aluno.
2. No cadastro, o navegador valida os campos obrigatórios, gera valores provisórios e envia os dados ao endpoint configurado; após a resolução da requisição, exibe o resultado e monta um link de WhatsApp.
3. No painel do gestor, a senha informada é enviada para validação. Se a resposta indicar autorização, o código solicita os dados do painel; alterações de plano são enviadas por POST.
4. No painel do aluno, as credenciais são enviadas para validação. Em caso de autorização, o código carrega o menu e, ao selecionar uma aula, solicita seu conteúdo. Aulas concluídas são registradas localmente no navegador.
5. Recuperação de senha e carregamento ou salvamento de dados dependem de respostas do endpoint externo configurado.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página inicial, apresentação do curso, módulos e planos, com links para cadastro e painel. |
| `cadastro/index.html` | Formulário de cadastro e código cliente para gerar identificador e senha provisória, enviar dados e montar link de WhatsApp. |
| `gestor/index.html` | Interface de administração com autenticação, indicadores, listagem de alunos e alteração de plano. |
| `painel/index.html` | Interface de aluno com autenticação, cursos e aulas, conteúdo, progresso local, anotações e canais de contato. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- Fetch API
- localStorage
- Google Fonts

## Integrações e dados

- Google Apps Script: o código prevê chamadas para cadastro, validação de acesso, carregamento do painel e de aulas, alteração de senha e atualização de plano; os endereços estão redigidos.
- Google Docs e planilha: mencionados como fontes de conteúdo e dados em operações do painel, mas sua implementação está fora dos arquivos fornecidos.
- WhatsApp: links wa.me e api.whatsapp.com são montados no navegador para compartilhar acesso, enviar suporte ou contatar alunos.
- Asaas: a interface contém um link de upgrade de exemplo, não uma integração de pagamento comprovada.
- LinkedIn e Instagram: links estáticos definidos pelo código do painel.

## Execução e publicação

Os arquivos fornecidos são páginas HTML estáticas com CSS e JavaScript incorporados; não há código de servidor nem dependências de build identificadas. Algumas interações são comprovadas no cliente — por exemplo, geração de valores provisórios, chamadas fetch, exibição condicional da interface e armazenamento de conclusão em localStorage. Autenticação, persistência de cadastro e anotações, dados do gestor, envio de e-mail e conteúdo remoto dependem de um serviço externo cuja implementação e funcionamento não são demonstrados.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página inicial, apresentação do curso, módulos e planos, com links para cadastro e painel. (16,850 bytes) |
| `cadastro/index.html` | Formulário de cadastro e código cliente para gerar identificador e senha provisória, enviar dados e montar link de WhatsApp. (10,352 bytes) |
| `gestor/index.html` | Interface de administração com autenticação, indicadores, listagem de alunos e alteração de plano. (13,922 bytes) |
| `painel/index.html` | Interface de aluno com autenticação, cursos e aulas, conteúdo, progresso local, anotações e canais de contato. (46,900 bytes) |

## Limitações e cuidados

- Os textos da interface descrevem capacidades como sincronização em nuvem, envio de e-mail e acesso a dados reais; isso não comprova que essas capacidades funcionem.
- Os endereços do Google Apps Script estão redigidos; não é possível verificar as chamadas, as respostas ou a disponibilidade do serviço.
- O modo no-cors do cadastro não permite ao navegador confirmar o resultado da operação no servidor; o código exibe sucesso quando a promessa da requisição é resolvida.
- A conclusão de aulas é armazenada em localStorage, não sendo evidência de sincronização entre dispositivos ou usuários.
- Os arquivos mostram interfaces de login, mas não permitem confirmar a segurança ou a implementação da autenticação no serviço externo.
- O endereço Asaas no código é de exemplo, portanto não comprova um fluxo de pagamento funcional.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `gestor/index.html`
- `painel/index.html`
