# ArrecadaMais — arrecadação missionária COMAAN+ e Missão Josué

**Pasta:** `arrecadamais/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Conjunto de páginas HTML independentes para exibir campanhas de arrecadação por cotas numeradas e oferecer interfaces públicas de reserva e painéis administrativos. O código implementa chamadas a um endpoint externo para consultar e enviar dados, mas os arquivos fornecidos não incluem a implementação desse serviço; portanto, não é possível confirmar sua disponibilidade ou operação.

## Funcionalidades observadas

- Interface pública COMAAN+ para consultar campanha e prêmios, ver cotas disponíveis, reservadas ou pagas, selecionar números e calcular o total.
- Interface pública Missão Josué com seleção de cotas, formulário de nome e WhatsApp, envio de pré-reserva e opções para copiar a chave PIX e iniciar o envio do comprovante por WhatsApp.
- Painel gestor COMAAN+ com interface para criar e encerrar campanhas, consultar reservas, exibir indicadores, alterar status, exportar dados para Excel e imprimir relatório.
- Painel administrativo Missão Josué com interface para gerenciar campanhas e reservas, alterar status, exportar tabela para Excel e imprimir relatório visual.
- As páginas apresentam telas de senha para as áreas administrativas; a verificação mostrada no código compara a entrada com um valor definido no próprio cliente.

## Como funciona

1. A página pública lê o identificador da campanha pela query string e solicita ao endpoint externo os dados da campanha e a grade de números.
2. A pessoa seleciona números disponíveis, informa nome e WhatsApp e envia uma solicitação de pré-reserva por POST.
3. Após uma resposta com o status esperado, a interface mostra ações de PIX e WhatsApp; o código do cliente não confirma recebimento de pagamento.
4. Nos painéis, após a verificação local da senha, a interface consulta campanhas e reservas no endpoint e envia solicitações para criar campanhas, alterar status ou encerrar campanhas.
5. Os painéis montam indicadores e relatórios a partir dos dados recebidos e oferecem exportação ou impressão no navegador.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `publico.html` | Página pública de campanhas e reservas COMAAN+. |
| `gestor/index.html` | Painel administrativo COMAAN+ para campanhas, reservas, indicadores, exportação e relatório. |
| `missaojosue/adm/index.html` | Painel administrativo da Missão Josué para campanhas, reservas, indicadores, exportação e relatório. |
| `missaojosue/publico/index.html` | Página pública de campanhas e reservas da Missão Josué. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Tailwind CSS via CDN
- Font Awesome via CDN
- SheetJS (XLSX) via CDN nas páginas administrativas

## Integrações e dados

- Endpoint externo indicado no código como Google Apps Script para consultas e operações de campanhas e reservas.
- Links do WhatsApp para contato e envio de comprovante.
- A página pública COMAAN+ inclui ação de copiar uma chave PIX; a página Missão Josué inclui ação semelhante.

## Execução e publicação

Páginas HTML executadas no navegador. O JavaScript usa fetch para solicitar dados e enviar ações a um endpoint externo, além de gerar links de WhatsApp, copiar texto para a área de transferência, criar arquivos XLSX e acionar a impressão do navegador. A implementação do endpoint externo não está entre os arquivos fornecidos. A autenticação mostrada nos painéis é uma comparação local no JavaScript, não uma comprovação de controle de acesso no servidor.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `publico.html` | Página pública de campanhas e reservas COMAAN+. (18,864 bytes) |
| `gestor/index.html` | Painel administrativo COMAAN+ para campanhas, reservas, indicadores, exportação e relatório. (31,961 bytes) |
| `missaojosue/adm/index.html` | Painel administrativo da Missão Josué para campanhas, reservas, indicadores, exportação e relatório. (27,991 bytes) |
| `missaojosue/publico/index.html` | Página pública de campanhas e reservas da Missão Josué. (18,479 bytes) |

## Limitações e cuidados

- Os textos e controles da interface descrevem o fluxo pretendido; as páginas, por si só, não comprovam que campanhas, reservas ou pagamentos funcionem em produção.
- A implementação do serviço externo, seus dados e sua disponibilidade não podem ser verificados pelos arquivos fornecidos.
- O fluxo de PIX exibido é orientativo: o código gera ações para copiar uma chave e enviar mensagem/comprovante, mas não integra nem comprova pagamento automático.
- A senha dos painéis é comparada no código do navegador; isso não deve ser interpretado como autenticação segura ou validação de autorização no servidor.
- As interfaces solicitam nome e telefone/WhatsApp. A nota de privacidade apresentada é texto da interface, não evidência de práticas efetivas de tratamento ou proteção de dados.
- As páginas dependem de bibliotecas carregadas por CDN e, para dados e operações, de conectividade com o endpoint externo.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `publico.html`
- `gestor/index.html`
- `missaojosue/adm/index.html`
- `missaojosue/publico/index.html`
