# AILs Central de Clientes Venda+

**Pasta:** `centraldeclientesvendamais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Interface de gestão de clientes e operação comercial com áreas para carteira, indicadores, preços, auditoria, produtos, cotações, importação de relatórios e gestão. O código inclui um painel operacional React com dados de exemplo e integração opcional por requisições a um Apps Script; a presença do código não comprova que esse serviço ou seus dados estejam disponíveis.

## Funcionalidades observadas

- Interface com abas para Importação, Gerencial, Tabela de Preços, Carteira, Auditoria, Produtos, Cotação e Gestão.
- Na carteira, o código implementa pesquisa por cliente, código ou ramo, filtros por status e representante, indicadores e, para o perfil ADMIN, edição de dados do cliente.
- O código calcula indicadores da carteira visível e apresenta distribuições por representante e ramo.
- A auditoria apresenta grupos de clientes conforme critérios implementados no código, como status e dados de ramo ou mix.
- A área de produtos permite pesquisar registros de exemplo por produto, categoria ou nível.
- A cotação permite preencher dados do cliente, adicionar produtos, alterar quantidade e preço negociado e gerar texto para visualização, cópia, Excel ou PDF.
- O código inclui exportação de dados para CSV, XLSX e PDF, além de ações de contato que podem abrir o WhatsApp.
- A interface de importação aceita planilhas XLSX, XLS, CSV e TSV; o código lê a primeira planilha, verifica o limite de linhas recebido como propriedade e envia as linhas a um Apps Script.
- O código prevê ações administrativas no Apps Script para carregar dados, editar clientes, gerir vendedores, salvar variáveis e criar um snapshot HTML.
- Há uma página HTML separada em painel/ com conteúdo demonstrativo, dados fixos e abas; seu botão de processamento de relatório apenas exibe um alerta, não processa o arquivo.

## Como funciona

1. O painel operacional React inicia na aba Carteira e usa registros locais de exemplo para clientes e produtos.
2. Os controles da interface alternam entre as oito abas e permitem consultar ou editar os dados conforme o código e o perfil recebido como propriedade.
3. Ao conectar ao Apps Script, o código solicita uma senha por prompt e tenta obter um token; se o token estiver presente, busca dados remotos conforme o perfil.
4. A importação lê o arquivo no navegador e envia os registros ao Apps Script. As operações de edição, gestão e persistência também fazem chamadas a esse serviço.
5. As exportações de CSV, XLSX e PDF são geradas no navegador a partir dos registros disponíveis.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `operational/index.html` | Código-fonte TypeScript/React do painel operacional: abas, dados de exemplo, filtros, importação, exportação, cotações e chamadas opcionais ao Apps Script. |
| `painel/index.html` | Página HTML independente de demonstração, com dados estáticos, navegação por abas e recursos majoritariamente informativos. |
| `css/index.html` | Folha de estilos CSS, incluindo temas da interface pública e operacional, painéis, tabelas e layouts responsivos. |
| `index.html` | Documento principal identificado por título e metadados; a extração semântica disponível não informa conteúdo visível, scripts ou estrutura funcional. |

## Tecnologias

- HTML
- CSS
- TypeScript
- React
- SheetJS (xlsx)
- jsPDF
- lucide-react
- APIs do navegador: FileReader, fetch, Blob, URL e clipboard

## Integrações e dados

- Apps Script por requisições HTTP, configurado por propriedades recebidas pelo componente.
- WhatsApp por link wa.me, aberto pelo navegador quando há telefone.
- Google Fonts para tipografia.
- CDNs de bibliotecas externas declaradas em painel/index.html.

## Execução e publicação

A documentação descreve o comportamento codificado, não uma implantação operacional. O painel React depende de propriedades externas, incluindo URL do Apps Script, limites e, conforme o fluxo, um token. O código contém dados locais de exemplo e implementa tentativas de comunicação remota, mas os arquivos fornecidos não comprovam disponibilidade do serviço, autenticação válida, persistência remota ou dados reais.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Documento principal identificado por título e metadados; a extração semântica disponível não informa conteúdo visível, scripts ou estrutura funcional. (1,744,204 bytes) |
| `css/index.html` | Folha de estilos CSS, incluindo temas da interface pública e operacional, painéis, tabelas e layouts responsivos. (38,124 bytes) |
| `operational/index.html` | Código-fonte TypeScript/React do painel operacional: abas, dados de exemplo, filtros, importação, exportação, cotações e chamadas opcionais ao Apps Script. (49,686 bytes) |
| `painel/index.html` | Página HTML independente de demonstração, com dados estáticos, navegação por abas e recursos majoritariamente informativos. (9,826 bytes) |

## Limitações e cuidados

- index.html tem mais de 1 MB e foi fornecido apenas por extração semântica, que mostra título e metadados, mas não permite concluir o conteúdo funcional dessa página.
- Não há evidência fornecida do código do Apps Script nem de configuração de implantação; as chamadas remotas podem falhar ou não estar configuradas.
- Na interface React, o perfil, os limites e a URL do serviço são recebidos externamente; o código não comprova como são definidos nem se o controle de acesso remoto é efetivo.
- Os registros de clientes e produtos visíveis no código são exemplos embutidos; não devem ser interpretados como base atual ou dados de produção.
- A página painel/index.html é uma demonstração independente: seus números e registros são fixos, e o botão de importação não lê nem processa o arquivo selecionado.
- Algumas ações exibidas como disponíveis não realizam a operação anunciada no código, incluindo o botão de atualização de status e o botão de baixar planilha modelo.
- O botão de copiar para WhatsApp na tabela de preços apenas mostra uma mensagem de confirmação; não copia conteúdo.
- A área Gestão exibe controles e regras, mas há campos de variáveis com edição não implementada e dados preenchidos como exemplos.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `operational/index.html`
- `painel/index.html`
- `css/index.html`
- `index.html`
