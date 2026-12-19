# Agenda — redirecionamento

**Pasta:** `agenda/`
**Tipo observado:** Redirecionamento/legado — esta pasta encaminha o visitante; a implementação funcional não está presente aqui.

## Objetivo

Esta pasta contém apenas páginas que encaminham para novos endereços da ferramenta Agenda. A implementação funcional não está nesta pasta.

## Funcionalidades observadas

- A página informa a transferência da ferramenta e encaminha o visitante para outro caminho.

## Como funciona

1. Abrir o caminho legado.
2. Seguir o redirecionamento configurado nos arquivos HTML.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `index.html` | Página de redirecionamento para a ferramenta Agenda transferida. |
| `index2.html` | Página de redirecionamento para a página index2 da ferramenta transferida. |

## Tecnologias

- HTML
- redirecionamento por meta refresh
- redirecionamento por JavaScript

## Execução e publicação

As páginas direcionam o navegador aos caminhos indicados, mantendo query string e fragmento. Os arquivos não demonstram o funcionamento dos destinos.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `index.html` | Página de redirecionamento para a ferramenta Agenda transferida. (595 bytes) |
| `index2.html` | Página de redirecionamento para a página index2 da ferramenta transferida. (639 bytes) |

## Limitações e cuidados

- A aplicação original não está presente nesta pasta; há somente arquivos de transferência/redirecionamento.
- O destino configurado pode ser legado e deve ser conferido antes de ser divulgado como endereço atual.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `index.html`
- `index2.html`
