# EU⁺ Publica+

**Pasta:** `publicamais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML para apresentação do Publica+, cadastro de clientes e gestão administrativa. A página principal divulga a organização de conteúdo de laboratório e roadmap; cadastro e gestor contêm código de interface que tenta se comunicar com uma API externa cuja URL está indicada como espaço reservado.

## Funcionalidades observadas

- Página de apresentação com funcionalidades, etapas de uso e planos descritos na interface.
- Formulário de cadastro com nome, e-mail e seleção entre planos Free, Básico, Premium e Personalizado.
- Tela de sucesso de cadastro que prevê exibir um identificador e oferecer confirmação pelo WhatsApp.
- Tela de gestor com login por senha, listagem, busca e filtros de clientes, indicadores, alteração de plano e status.
- Interface de configurações para visualizar e adicionar tipos, status e origens.
- Animações de revelação ao rolar a página inicial.

## Como funciona

1. Na página inicial, os links levam a seções da própria página, ao cadastro ou ao endereço relativo do painel.
2. No cadastro, a pessoa informa nome e e-mail, escolhe um plano e envia os dados por uma requisição POST ao endereço definido em API_URL.
3. Quando a resposta do cadastro indica sucesso, o código oculta o formulário e mostra os dados retornados pela API, além de um link de WhatsApp.
4. No gestor, o código envia a senha informada para verificação; em caso de resposta bem-sucedida, tenta carregar clientes e configurações.
5. A interface do gestor filtra e renderiza os clientes recebidos e envia requisições para alterar plano ou status.
6. As páginas descrevem um fluxo comercial de cadastro, configuração inicial pela equipe EU⁺ e operação por painel; essa descrição não comprova que o processo ou os serviços estejam disponíveis.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página pública de apresentação, com descrição de recursos, planos e links para cadastro e painel. |
| `cadastro/index.html` | Formulário de cadastro com seleção de plano e código cliente para enviar dados a uma API externa. |
| `gestor/index.html` | Interface administrativa para clientes e configurações, com operações remotas previstas no código. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- Fetch API
- sessionStorage
- IntersectionObserver
- Google Fonts: Cormorant Garamond e DM Sans

## Integrações e dados

- O código de cadastro e gestor prevê chamadas a um Google Apps Script, mas API_URL contém um texto de espaço reservado, não um endereço configurado.
- A tela de cadastro utiliza, se houver resposta apropriada, um link de WhatsApp retornado pela API.
- A página inicial contém links externos para o portal EU⁺ e para contato via WhatsApp.

## Execução e publicação

São três documentos HTML com CSS e JavaScript no próprio arquivo. A página inicial apresenta conteúdo estático e animações no navegador. Cadastro e gestor dependem de respostas de API para concluir as operações descritas no código; como o endereço da API está apenas como espaço reservado, os arquivos fornecidos não demonstram uma integração operacional. O gestor também guarda a senha informada em sessionStorage durante a sessão.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página pública de apresentação, com descrição de recursos, planos e links para cadastro e painel. (22,349 bytes) |
| `cadastro/index.html` | Formulário de cadastro com seleção de plano e código cliente para enviar dados a uma API externa. (8,708 bytes) |
| `gestor/index.html` | Interface administrativa para clientes e configurações, com operações remotas previstas no código. (22,384 bytes) |

## Limitações e cuidados

- Recursos, preços, limites, envio de senha por e-mail ou WhatsApp, configuração pela equipe e acesso imediato são afirmações exibidas na interface, não serviços comprovados pelos arquivos.
- O endereço da API não está configurado nos arquivos de cadastro e gestor. Assim, não é possível confirmar criação de contas, autenticação, carregamento ou alteração de dados.
- A tela de gestor envia a senha em parâmetros de consulta para verificar o acesso e a mantém em sessionStorage após a autenticação declarada pela API; os arquivos não comprovam a segurança ou validade desse mecanismo.
- A função de adicionar opções faz uma requisição, mas atualiza também a visualização local sem verificar o resultado da resposta. Remover uma opção é explicitamente apenas local e não altera a planilha.
- A pasta do painel é mencionada por links relativos, mas não está entre os arquivos fornecidos.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `gestor/index.html`
