# Me olhando do Espaço

**Pasta:** `meolhandodoespaco/`
**Tipo observado:** Aplicação — o código contém interface e/ou lógica da ferramenta; integrações e disponibilidade não foram testadas.

## Objetivo

Aplicação web em português para cadastrar um usuário e uma propriedade e consultar uma interface de mapas, clima, eventos ambientais e análises. O código comprova a interface e chamadas a serviços externos, mas não comprova que esses serviços ou dados estejam disponíveis ou operacionais.

## Funcionalidades observadas

- Interface de cadastro e acesso por email; o código envia esses dados a uma API externa.
- Painel com indicadores para propriedade, dados climáticos, eventos e análises.
- Mapa Leaflet com seleção de ponto, busca de local, tentativa de geolocalização e formulário de propriedade.
- Controles para exibir imagens NASA GIBS e escolher uma data.
- Telas de clima, eventos ambientais, análises e informações da conta.
- Ações para solicitar atualização de dados NASA e gerar análises.

## Como funciona

1. A pessoa escolhe entre primeiro acesso e acesso por email.
2. Após uma resposta bem-sucedida da API, a interface guarda os dados do usuário na sessão do navegador e solicita dados iniciais.
3. O usuário navega pelas seções e pode selecionar um ponto no mapa para cadastrar ou alterar uma propriedade.
4. As ações de coleta e análise enviam solicitações à API externa; a interface apresenta os dados recebidos.

## Arquivos e componentes

| Arquivo | Papel observado |
|---|---|
| `Index.html` | Documento único com HTML, estilos e JavaScript da interface, navegação, formulários, mapa e chamadas de API. |

## Tecnologias

- HTML, CSS e JavaScript no navegador
- Leaflet 1.9.4 para mapa
- OpenStreetMap para camada de mapa
- Nominatim para busca de lugares
- NASA GIBS via WMS para camada de imagens

## Integrações e dados

- API externa identificada no código como Google Apps Script Web App, com operações de cadastro, acesso por email, inicialização, propriedades, coleta NASA e análise.
- NASA POWER e NASA EONET são indicados na interface como fontes para clima e eventos; o código apresentado delega as operações de coleta à API externa.
- NASA GIBS é solicitado diretamente pelo navegador como camada WMS.
- OpenStreetMap e Nominatim são acessados pelo navegador.

## Execução e publicação

A interface é servida como uma página web. O JavaScript constrói solicitações JSONP para a API externa e usa chamadas HTTP do navegador para busca de lugares e imagens. A tela de autenticação e o cadastro não demonstram autenticação segura: o acesso por email é enviado à API, e os dados do usuário retornado são armazenados em sessionStorage. Não há código de servidor ou implementação da API incluído no arquivo fornecido.

## Inventário de arquivos desta pasta

| Caminho | Papel ou tipo |
|---|---|
| `Index.html` | Documento único com HTML, estilos e JavaScript da interface, navegação, formulários, mapa e chamadas de API. (22,637 bytes) |

## Limitações e cuidados

- Os nomes e controles na interface descrevem funções pretendidas; não comprovam disponibilidade, precisão ou funcionamento dos serviços externos.
- A implementação da API Google Apps Script não está entre os arquivos fornecidos; portanto, não é possível verificar sua persistência, lógica de autenticação, coleta de dados ou análise.
- A camada NASA GIBS é criada após a seleção de uma data; sua disponibilidade e resposta dependem do serviço externo e da rede.
- O código usa geolocalização do navegador, sujeita à permissão do usuário e ao suporte do ambiente.
- O mapa de base depende de tiles do OpenStreetMap e a busca depende do Nominatim.
- Não foram executados testes funcionais nem validadas contas, integrações ou serviços externos.
- Não inclua credenciais privadas no HTML/JavaScript entregue ao navegador; valores sensíveis foram omitidos desta documentação.

## Base desta documentação

Documentação derivada da inspeção dos arquivos abaixo; funcionalidades e disponibilidade não foram testadas em produção:

- `Index.html`
