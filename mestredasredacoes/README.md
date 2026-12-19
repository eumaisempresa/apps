# Mestre da Redação⁺

**Pasta:** `mestredasredacoes/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web em português para preparação de redação do ENEM. A interface apresenta cadastro e login de alunos, banco de temas, envio de foto de redação para avaliação, histórico de correções e exportação ou compartilhamento de resultados. O código implementa essas interações no navegador e chamadas a uma API externa, mas não comprova que o serviço externo ou seus dados estejam operacionais.

## Funcionalidades observadas

- A interface oferece cadastro de aluno com nome, escola, e-mail, WhatsApp e campo opcional para voucher.
- A interface apresenta login, recuperação e alteração de senha.
- Exibe contadores de dias restantes, temas disponíveis e correções, recebidos no fluxo de login.
- Apresenta temas agrupados por eixo, com teses, problematizações, repertórios e dicas quando fornecidos pela API.
- Permite selecionar uma foto de redação manuscrita, visualizar sua prévia e enviá-la para avaliação.
- Apresenta nota estimada, cinco competências, feedback, pontos críticos e plano de ação conforme a resposta recebida.
- Exibe o histórico de redações e um modal de análise de cada registro.
- Implementa exportação de resultados e itens do histórico para PDF e Excel, além de compartilhamento de resumo pelo WhatsApp.
- Oferece uma ação para solicitar upgrade e exibe aviso quando a conta está expirada ou sem saldo de correções.

## Como funciona

1. A pessoa pode preencher o formulário de cadastro ou entrar com e-mail e senha; o código envia esses dados à API configurada.
2. Após uma resposta de login bem-sucedida, o código mostra o painel do aluno, atualiza os contadores e solicita temas e histórico.
3. No banco de temas, a pessoa navega de um eixo para um tema e pode preencher o tema escolhido no formulário de redação.
4. O envio exige uma foto selecionada: o navegador a converte para Base64 e envia o conteúdo e o tema à API.
5. Se a API responder com sucesso, a aplicação apresenta o relatório, atualiza os contadores e solicita novamente o histórico.
6. No histórico, a pessoa pode abrir a análise e acionar os controles de exportação ou compartilhamento.
7. O código também implementa solicitações à API para recuperação e alteração de senha e pedido de upgrade.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Documento único com a interface HTML, estilos e lógica JavaScript da aplicação. |

## Tecnologias

- HTML
- CSS
- JavaScript no navegador
- Tailwind CSS via CDN
- html2pdf.js para geração de PDF
- SheetJS (XLSX) para exportação de planilhas

## Integrações e dados

- API externa configurada como endpoint do Google Apps Script; o código envia ações por POST e consulta temas e histórico por GET.
- Links externos para WhatsApp e links institucionais do Ecossistema EU⁺.

## Execução e publicação

Aplicação front-end servida como uma página HTML. A lógica JavaScript faz chamadas de rede para uma API externa para cadastro, login, recuperação e alteração de senha, temas, histórico, correção de redação e solicitação de upgrade. O navegador processa a prévia da imagem e sua conversão para Base64. PDF e Excel são gerados no cliente com bibliotecas carregadas por CDN; o compartilhamento abre o WhatsApp com uma mensagem preparada.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Documento único com a interface HTML, estilos e lógica JavaScript da aplicação. (55,713 bytes) |

## Limitações e cuidados

- A implementação da API externa não está incluída no arquivo analisado; portanto, não é possível confirmar comportamento, disponibilidade, armazenamento, autenticação ou envio de e-mails.
- A avaliação é descrita pela interface como simulada ou inteligente, mas o código cliente apenas envia a imagem e apresenta os campos devolvidos pela API; não comprova como a avaliação é realizada nem sua validade.
- Os temas, saldos, contas e registros do histórico dependem de respostas externas e não estão demonstrados como dados disponíveis.
- A página carrega Tailwind CSS, fontes e bibliotecas por CDNs, então esses recursos dependem de conexão e disponibilidade dos fornecedores.
- Há inserção de conteúdo recebido da API em HTML em alguns trechos; o código analisado não demonstra uma estratégia geral de sanitização desses valores.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
