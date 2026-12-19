# Colabora AI⁺

**Pasta:** `colaboraai/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web estática, em português, que apresenta uma plataforma de arrecadação para instituições. O conjunto inclui uma página promocional, formulários de cadastro, um painel administrativo no navegador e uma interface pública de doação por cotas. O código cliente envia e consulta dados por meio de uma API configurada como endpoint do Google Apps Script, mas sua disponibilidade e o funcionamento do serviço não são verificados aqui.

## Funcionalidades observadas

- Página inicial que apresenta a solução e seus benefícios; a interface anuncia gestão de campanhas, indicadores e recursos relacionados à LGPD, sem comprovar essas garantias.
- Formulário de cadastro de instituição com nome, responsável, segmento, e-mail e WhatsApp; o código envia esses dados em uma solicitação POST e, diante de uma resposta de sucesso, exibe ID e senha recebidos.
- Painel com formulário de login, criação e seleção de campanhas, visualização de doadores e indicadores calculados no navegador.
- Ações do painel para aprovar ou excluir reservas, excluir campanhas, abrir links de contato pelo WhatsApp e gerar planilha Excel ou relatório imprimível.
- Página de doação que consulta dados da instituição, campanha e reservas; permite selecionar cotas livres, informa o total calculado e envia uma solicitação de registro de doação.
- A interface da doação exibe uma chave PIX fornecida nos dados da campanha e direciona o doador ao WhatsApp para enviar uma mensagem com informações da reserva.

## Como funciona

1. A página inicial apresenta a proposta e oferece links para cadastro.
2. O cadastro envia os dados da instituição ao endpoint configurado. Se a resposta indicar sucesso, exibe as credenciais recebidas e oferece ações para copiá-las ou abrir o WhatsApp.
3. No painel, o usuário informa ID e senha. O código consulta a validação e, se a resposta for de sucesso, mostra a área de gestão e carrega campanhas.
4. A partir de uma campanha selecionada, o painel consulta reservas e monta um link público de doação com parâmetros de campanha e cliente.
5. Na página pública, o código carrega a campanha e as reservas, permite selecionar cotas disponíveis e envia os dados do doador e da seleção ao endpoint.
6. As ações de gestão enviam solicitações ao endpoint para alterar status ou excluir registros; exportações e cálculos de indicadores são executados no navegador.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página promocional com apresentação da solução e chamadas para cadastro. |
| `cadastro/index.html` | Formulário de cadastro de instituição e interface de exibição das credenciais recebidas. |
| `gestor/index.html` | Outra cópia da interface de cadastro, com fluxo e funções equivalentes no código apresentado. |
| `painel/index.html` | Painel administrativo no navegador com login, campanhas, reservas, indicadores, exportação e relatório. |
| `doar/index.html` | Interface pública de campanha para seleção e reserva de cotas. |

## Tecnologias

- HTML
- JavaScript no navegador
- Tailwind CSS via CDN
- Font Awesome via CDN
- Google Fonts
- SheetJS (XLSX) via CDN para exportação de planilhas
- Fetch API e APIs do navegador, incluindo Clipboard e impressão

## Integrações e dados

- Endpoint de API referido no código como Google Apps Script; o endereço foi redigido no material fornecido.
- Links de envio de mensagens pelo WhatsApp.
- Bibliotecas e fontes carregadas de CDNs externos.

## Execução e publicação

As páginas são documentos HTML com JavaScript executado no navegador. O cadastro, login, consulta e gestão de campanhas e reservas dependem de respostas do endpoint de API configurado. O cliente calcula indicadores com os dados recebidos e usa o SheetJS para exportar reservas. A página pública apresenta a chave PIX recebida para a campanha e encaminha o usuário ao WhatsApp; não há no código apresentado processamento de pagamento integrado.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página promocional com apresentação da solução e chamadas para cadastro. (9,932 bytes) |
| `cadastro/index.html` | Formulário de cadastro de instituição e interface de exibição das credenciais recebidas. (9,445 bytes) |
| `doar/index.html` | Interface pública de campanha para seleção e reserva de cotas. (13,755 bytes) |
| `gestor/index.html` | Outra cópia da interface de cadastro, com fluxo e funções equivalentes no código apresentado. (9,442 bytes) |
| `painel/index.html` | Painel administrativo no navegador com login, campanhas, reservas, indicadores, exportação e relatório. (22,460 bytes) |

## Limitações e cuidados

- A API é externa ao código fornecido e seu endpoint está redigido; não é possível verificar backend, persistência, autenticação efetiva, disponibilidade ou resultados das operações.
- Embora o painel apresente uma tela de login, a validação efetiva depende da resposta externa. O código mantém ID e senha em memória durante a sessão e os inclui em consultas; não se comprova a segurança do mecanismo.
- A confirmação de reserva no código não comprova pagamento. A aprovação é uma ação separada do painel.
- A interface anuncia recursos e propriedades como KPIs em tempo real, segurança e conformidade com a LGPD, mas essas afirmações não são verificáveis apenas pelo código cliente apresentado.
- Há diferença entre o link de painel mostrado pelo cadastro e o caminho da pasta de painel fornecida. O material não permite confirmar qual endereço publicado é válido.
- A página inicial aponta para cadastro.html, enquanto o material fornecido contém cadastro/index.html; não é possível confirmar a configuração de publicação ou resolução desses caminhos.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `cadastro/index.html`
- `gestor/index.html`
- `painel/index.html`
- `doar/index.html`
