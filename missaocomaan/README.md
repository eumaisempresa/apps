# COMAAN — Casa de Oração Missão Apostólica Antioquia

**Pasta:** `missaocomaan/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Site institucional estático da COMAAN, com páginas para apresentar a igreja e seus ministérios. O código inclui navegação para três páginas de ministérios, formulários que montam mensagens para envio pelo WhatsApp e uma janela com chave PIX e ação de cópia. Esses recursos são implementados no navegador; a documentação não confirma que os links externos ou os serviços estejam operacionais.

## Funcionalidades observadas

- Página inicial com apresentação da igreja, missão, valores, ministérios e links para redes sociais e WhatsApp.
- Páginas informativas para Escola de Ester, Escola Sacerdócio Real e Turminha da Bênção.
- Formulários de triagem nas páginas Escola de Ester e Escola Sacerdócio Real, com campos condicionais e geração de mensagem para abrir no WhatsApp.
- Janela de contribuição na página inicial, com chave PIX exibida e função JavaScript que tenta copiá-la para a área de transferência.
- Layout responsivo e navegação entre a página inicial e as páginas dos ministérios.

## Como funciona

1. A pessoa acessa index.html para conhecer a COMAAN e seus ministérios.
2. Os links da seção de ministérios levam às páginas locais da Escola de Ester, do Sacerdócio Real ou da Turminha da Bênção.
3. Nas páginas das escolas, a pessoa pode abrir a sanfona, preencher a ficha e enviar; o script monta uma mensagem com os dados e abre um endereço de envio do WhatsApp.
4. Na página inicial, os botões de contribuição abrem uma janela com a chave PIX; a ação de cópia usa a API de área de transferência do navegador.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página institucional principal; contém apresentação, links para ministérios, mídia social, janela PIX e scripts de abertura, fechamento e cópia. |
| `escoladeester/index.html` | Página informativa da Escola de Ester com formulário de triagem e geração de mensagem para WhatsApp. |
| `escoladeester/imagens/logo-escola-de-ester.png` | Imagem de logo referenciada na página da Escola de Ester. |
| `sacerdocioreal/index.html` | Página informativa da Escola Sacerdócio Real com formulário de triagem e geração de mensagem para WhatsApp. |
| `sacerdocioreal/logo-sacerdocio.jpg` | Imagem de logo listada para a página do Sacerdócio Real; o HTML fornecido referencia outro caminho relativo para essa imagem. |
| `turminhadabencao/index.html` | Página informativa sobre o ministério infantil Turminha da Bênção. |
| `turminhadabencao/material-aula-1.pdf` | Arquivo PDF listado; seu conteúdo não é caracterizado pelo material fornecido. |
| `image_7b033a.png` | Imagem de logo referenciada no cabeçalho da página inicial. |

## Tecnologias

- HTML
- CSS embutido
- JavaScript no navegador
- Google Fonts
- Font Awesome por CDN

## Integrações e dados

- Links externos para WhatsApp, YouTube, Instagram e Facebook.
- Abertura de URL de envio do WhatsApp com os dados preenchidos nos formulários das páginas das escolas.
- API de área de transferência do navegador para a ação de copiar a chave PIX.
- Fontes e ícones carregados de serviços externos.

## Execução e publicação

Conjunto de páginas HTML estáticas, sem código de servidor ou dependências de build evidenciados. Os scripts comprovam interações no navegador: alternância de acordeão e campos condicionais, montagem de mensagens para WhatsApp e tentativa de cópia da chave PIX. O envio depende da abertura do WhatsApp pelo navegador; não há evidência de processamento ou armazenamento dos dados pela aplicação.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `image_7b033a.png` | Imagem de logo referenciada no cabeçalho da página inicial. (3,559 bytes) |
| `index.html` | Página institucional principal; contém apresentação, links para ministérios, mídia social, janela PIX e scripts de abertura, fechamento e cópia. (22,269 bytes) |
| `escoladeester/index.html` | Página informativa da Escola de Ester com formulário de triagem e geração de mensagem para WhatsApp. (27,902 bytes) |
| `escoladeester/imagens/logo-escola-de-ester.png` | Imagem de logo referenciada na página da Escola de Ester. (34,230 bytes) |
| `sacerdocioreal/index.html` | Página informativa da Escola Sacerdócio Real com formulário de triagem e geração de mensagem para WhatsApp. (29,532 bytes) |
| `sacerdocioreal/logo-sacerdocio.jpg` | Imagem de logo listada para a página do Sacerdócio Real; o HTML fornecido referencia outro caminho relativo para essa imagem. (5,967 bytes) |
| `turminhadabencao/index.html` | Página informativa sobre o ministério infantil Turminha da Bênção. (7,551 bytes) |
| `turminhadabencao/material-aula-1.pdf` | Arquivo PDF listado; seu conteúdo não é caracterizado pelo material fornecido. (2 bytes) |

## Limitações e cuidados

- Os formulários solicitam dados pessoais e os incluem na mensagem aberta para envio pelo WhatsApp. O código apresentado não indica armazenamento próprio no site.
- A Escola Sacerdócio Real contém uma expressão incorreta na formatação da data (`partes[Partes[0]`), que pode interromper o script de envio quando uma data é informada.
- A página do Sacerdócio Real referencia `imagem/logo-sacerdocio.jpg`, enquanto o arquivo de imagem listado está em `sacerdocioreal/logo-sacerdocio.jpg`; a correspondência do caminho não está demonstrada.
- A página da Turminha da Bênção é informativa e não apresenta formulário de inscrição no HTML fornecido.
- O arquivo PDF da Turminha da Bênção está listado, mas o conteúdo fornecido não permite avaliar seu material.
- Links, números de destino, chave PIX, contas de redes sociais e serviços externos são apenas referências no código; sua validade ou operação não foi verificada.
- Na página inicial, a cópia usa a API de área de transferência sem tratamento de falha; o resultado pode depender do navegador e do contexto de execução.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `escoladeester/index.html`
- `escoladeester/imagens/logo-escola-de-ester.png`
- `sacerdocioreal/index.html`
- `sacerdocioreal/logo-sacerdocio.jpg`
- `turminhadabencao/index.html`
- `turminhadabencao/material-aula-1.pdf`
- `image_7b033a.png`
