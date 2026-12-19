# Minha Loja + (EU+ Negócio)

**Pasta:** `minhalojamais2/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML para exibir um catálogo de produtos com carrinho e formulário de cadastro de loja. O catálogo usa produtos fictícios gerados no próprio código; o cadastro tenta enviar os dados preenchidos para um endpoint externo, mas os arquivos fornecidos não permitem confirmar que esse serviço esteja operacional.

## Funcionalidades observadas

- Catálogo com nome da loja, campo de busca, filtros por categoria e cartões de produto com tamanho, preço e estoque.
- Carrinho com ajuste de quantidades, cálculo de total e persistência no armazenamento local do navegador.
- Seleção de forma de pagamento, botão para copiar uma chave PIX configurada no código e opção de preparar o pedido para envio pelo WhatsApp.
- Formulário de cadastro com nome da loja, responsável, segmento, WhatsApp e e-mail.
- A interface de cadastro anuncia um período de teste Premium de sete dias; isso é uma descrição da interface, não uma funcionalidade comprovada.

## Como funciona

1. Na página principal, o usuário pesquisa ou filtra os produtos e adiciona unidades ao carrinho.
2. O carrinho apresenta os itens e o total, permite alterar quantidades e oferece opções de pagamento.
3. Ao finalizar, o código monta uma mensagem com os itens e tenta abrir o WhatsApp usando o telefone configurado. Em seguida, limpa o carrinho local.
4. Na página /cadastro/, o usuário preenche o formulário e aciona o envio. O código faz uma requisição POST para um endpoint externo e, em caso de resposta com sucesso, apresenta os dados recebidos e redireciona para uma página de administração.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página de catálogo, busca e categorias, carrinho, escolha de pagamento e preparação de pedido para WhatsApp. |
| `cadastro/index.html` | Formulário de cadastro de loja com tentativa de envio dos dados a um endpoint externo. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- localStorage
- Fetch API
- Google Fonts importadas externamente

## Integrações e dados

- WhatsApp via link wa.me montado no navegador.
- Clipboard API para copiar o valor PIX configurado.
- Endpoint externo referido como Google Apps Script no código de cadastro.

## Execução e publicação

São duas páginas estáticas com lógica executada no navegador. O catálogo gera 50 produtos fictícios no próprio JavaScript e mantém o carrinho em localStorage. O formulário de cadastro envia os dados por POST e depende de uma resposta JSON específica para exibir sucesso ou erro. O código não comprova que o endpoint, o WhatsApp, a cópia para a área de transferência ou qualquer serviço externo estejam disponíveis ou funcionando.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página de catálogo, busca e categorias, carrinho, escolha de pagamento e preparação de pedido para WhatsApp. (12,353 bytes) |
| `cadastro/index.html` | Formulário de cadastro de loja com tentativa de envio dos dados a um endpoint externo. (6,097 bytes) |

## Limitações e cuidados

- Os produtos e seus dados são exemplos gerados no código, não um catálogo obtido de uma fonte de dados externa.
- Os campos de loja, telefone, endereço e PIX do catálogo estão configurados no próprio arquivo; a página não demonstra carregamento dinâmico de dados de uma loja.
- A seleção de pagamento e o botão PIX não comprovam processamento de pagamentos. O código apenas copia um valor configurado, e a mensagem enviada pelo WhatsApp contém a forma de pagamento escolhida.
- O cadastro depende de um endpoint externo. A resposta bem-sucedida, a criação efetiva da loja e o redirecionamento posterior não podem ser confirmados apenas pelo código fornecido.
- A página de cadastro anuncia geração de ID e senha após o sucesso, mas esses valores dependem da resposta externa; não há implementação local de autenticação ou gestão de contas nos arquivos fornecidos.
- A limpeza do carrinho após a tentativa de abrir o WhatsApp ocorre no código, sem confirmação de que a mensagem tenha sido enviada.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
