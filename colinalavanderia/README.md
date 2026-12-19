# Lavanderia Colinas

**Pasta:** `colinalavanderia/`
**Tipo observado:** Página de apresentação — apresenta uma solução; não presumir que o produto descrito esteja operacional.

## Objetivo

Página institucional em português da Lavanderia Colinas, com informações para clientes residenciais e empresas e formulário de solicitação de orçamento que prepara uma mensagem para envio pelo WhatsApp.

## Funcionalidades observadas

- A interface apresenta a lavanderia, seus serviços e uma imagem da estrutura.
- A interface descreve atendimento empresarial para salões, clínicas, restaurantes, cafeterias, pousadas, hotéis, Airbnb e uniformes.
- A interface oferece perfil residencial ou empresarial e opções de serviços, incluindo planos de lava e passa e passadoria exclusiva.
- O link de contratos B2B seleciona o perfil empresarial e leva à seção do formulário.
- O formulário coleta o nome e, conforme o perfil, informações da empresa e necessidade ou detalhes de serviços residenciais.
- O código valida o nome como obrigatório; no perfil empresarial, também torna obrigatório o nome da empresa. No perfil residencial, exige a seleção de ao menos um serviço.
- Ao enviar o formulário, o código compõe uma mensagem com os dados selecionados e tenta abrir o WhatsApp com o texto preenchido.
- A página contém links para localização, Instagram, Facebook e para o site creditado no rodapé.

## Como funciona

1. A pessoa consulta a apresentação e pode abrir o endereço indicado no botão “Como Chegar”.
2. Na seção de orçamento, escolhe uso pessoal ou empresarial; o link B2B também pode fazer essa seleção.
3. No perfil residencial, pode abrir os painéis de serviços e selecionar opções. No perfil empresarial, aparecem campos para nome da empresa e descrição da necessidade.
4. Ao enviar, o JavaScript verifica os requisitos, monta uma mensagem com as informações preenchidas e abre uma URL de envio do WhatsApp em outra aba.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página completa, com marcação, estilos CSS, formulário e lógica JavaScript no próprio arquivo. |
| `logo.png` | Imagem usada como logotipo na navegação. |
| `imagem_lavanderia.png` | Imagem principal da estrutura da lavanderia. |

## Tecnologias

- HTML
- CSS embutido, com regras responsivas
- JavaScript no navegador
- Google Fonts: Montserrat e Poppins

## Integrações e dados

- O botão “Como Chegar” aponta para um link do Google Maps.
- O envio do formulário tenta abrir o endpoint de compartilhamento do WhatsApp com uma mensagem codificada.
- Links externos para Instagram, Facebook e EU+ Empreendedor.

## Execução e publicação

A pasta contém uma página estática e seus arquivos de imagem. A lógica de alternância dos perfis e painéis, limpeza de campos e composição da mensagem está implementada em JavaScript no navegador. O envio depende da abertura do WhatsApp pelo navegador; não há no código evidência de envio por servidor, armazenamento de pedidos ou confirmação de atendimento.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `imagem_lavanderia.png` | Imagem principal da estrutura da lavanderia. (3,560,717 bytes) |
| `index.html` | Página completa, com marcação, estilos CSS, formulário e lógica JavaScript no próprio arquivo. (30,139 bytes) |
| `logo.png` | Imagem usada como logotipo na navegação. (911,000 bytes) |

## Limitações e cuidados

- Os serviços, endereços, perfis e links são informações e opções apresentados pela página; o código não comprova que estejam atualizados ou operacionais.
- O formulário não envia os dados a um backend: após a validação no navegador, tenta abrir o WhatsApp com o conteúdo preenchido.
- Não há evidência de autenticação, contas de usuário, persistência de dados ou integração de pagamentos.
- A referência a processamento, faturamento e demais serviços para empresas é conteúdo da interface, não comprovação de execução operacional.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `logo.png`
- `imagem_lavanderia.png`
