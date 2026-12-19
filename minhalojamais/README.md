# Minha Loja + — Virtuosas Brechó +

**Pasta:** `minhalojamais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML para um catálogo de brechó, uma área administrativa demonstrativa e um formulário de cadastro de loja. O catálogo implementa busca, filtros e carrinho no navegador; a área administrativa exibe dados fixos e oferece ações de navegação e cópia de texto. O cadastro tenta enviar informações a um endpoint externo, mas os arquivos não comprovam que esse serviço esteja disponível ou operacional.

## Funcionalidades observadas

- Catálogo com 50 produtos gerados no próprio JavaScript, com preço, tamanho, categoria, estoque e imagens referenciadas externamente.
- Busca por termos no nome e tamanho, com normalização de acentos, e filtros por categoria.
- Carrinho com quantidades limitadas ao estoque informado, total do pedido e persistência em localStorage.
- Interface de pedido com seleção de forma de pagamento, cópia de informação de PIX e tentativa de abrir uma mensagem de reserva via WhatsApp.
- Área administrativa com seções de dashboard, estoque, reservas, clientes e gerador de post para Instagram.
- Formulário de cadastro com campos para loja, responsável, segmento, WhatsApp e e-mail.

## Como funciona

1. A página principal monta os produtos no navegador e renderiza o catálogo após o carregamento.
2. A pessoa pode pesquisar ou selecionar uma categoria; os controles de quantidade atualizam o carrinho guardado em localStorage.
3. Ao abrir o carrinho, a interface mostra itens e total. A finalização monta uma mensagem e tenta abrir o WhatsApp; o código limpa o carrinho após essa tentativa.
4. A área administrativa troca entre seções da interface e preenche tabelas com dados definidos diretamente no arquivo. A ação de lembrete tenta abrir o WhatsApp; a de post copia um prompt fixo para a área de transferência.
5. O formulário valida alguns campos obrigatórios e tenta enviar os dados por POST a um endpoint externo. Em caso de resposta com sucesso, mostra informações recebidas e redireciona para o catálogo.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Catálogo do brechó, busca e filtros, carrinho e tentativa de envio de reserva via WhatsApp. |
| `adm/index.html` | Interface administrativa com dashboard, tabelas de exemplo, lembretes via WhatsApp e cópia de prompt para Instagram. |
| `cadastro/index.html` | Formulário de cadastro de loja com tentativa de envio a um endpoint externo. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- localStorage
- Fetch API
- Clipboard API
- URLs externas para imagens e fontes

## Integrações e dados

- WhatsApp por links wa.me gerados pelo navegador.
- Endpoint externo identificado como Google Apps Script no código do cadastro; o endereço foi redigido nas evidências.
- Imagens referenciadas em picsum.photos e fontes importadas do Google Fonts.

## Execução e publicação

As três páginas são documentos HTML com estilos e scripts embutidos. Não há evidência de servidor ou de fontes de desenvolvimento separadas. O catálogo gera dados de exemplo no cliente; a área administrativa usa dados estáticos; o cadastro depende de uma resposta externa para completar o fluxo.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Catálogo do brechó, busca e filtros, carrinho e tentativa de envio de reserva via WhatsApp. (11,861 bytes) |
| `adm/index.html` | Interface administrativa com dashboard, tabelas de exemplo, lembretes via WhatsApp e cópia de prompt para Instagram. (7,583 bytes) |
| `cadastro/index.html` | Formulário de cadastro de loja com tentativa de envio a um endpoint externo. (5,541 bytes) |

## Limitações e cuidados

- Os nomes, preços, estoques, vendas, clientes e reservas apresentados no código são dados fixos ou gerados localmente; não comprovam um inventário ou operação comercial reais.
- A interface sugere funções administrativas, mas não há código apresentado para autenticação, persistência administrativa, gestão efetiva de clientes ou integração entre as páginas.
- O endpoint do cadastro está redigido nas evidências; não é possível verificar o destino, a disponibilidade ou o funcionamento do serviço.
- A finalização de pedido apenas tenta abrir o WhatsApp e não comprova que a mensagem foi enviada ou que a reserva foi registrada.
- O texto da mensagem de finalização contém interpolação malformada no código, portanto os dados de tamanho, quantidade e reserva podem não ser formatados como pretendido.
- O botão de PIX tenta copiar um valor para a área de transferência; isso não processa pagamento.
- Não há evidência de que as credenciais ou informações exibidas após o cadastro correspondam a uma conta operacional.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `adm/index.html`
- `cadastro/index.html`
