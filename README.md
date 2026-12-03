# Press Start — Portal de Games

## Identificação
* **Aluna:** Giulia Wanderley Oliveira
* **Turma:** TDS-166
* **Tema:** Projeto 6 — Portal de Games
* **Link do site publicado (GitHub Pages):** `https://[seu-usuario].github.io/[nome-do-repositorio]/`

## Descrição Resumida do Site
O **Press Start** é um portal estático dedicado ao universo dos jogos eletrônicos, desenvolvido integralmente com **HTML5** e **CSS3** (sem uso de JavaScript, frameworks, Flexbox, Grid ou media queries), reunindo fichas descritivas, classificações por critérios, tabelas comparativas de hardware/plataformas e um glossário técnico.

### Relação das Páginas e Arquivos Desenvolvidos
* `index.html`: Página inicial com a apresentação do portal, link de acesso direto para os destaques e blocos de jogos em destaque com capas funcionando como links para as fichas.
* `jogos.html`: Catálogo completo com listas aninhadas agrupando os 10 jogos por plataformas e gêneros, seguido pelas fichas descritivas individuais e links externos para sites oficiais.
* `rankings.html`: Classificações organizadas em diferentes formatos de listas, incluindo o ranking mundial histórico em ordem regressiva (`<ol reversed>`), o ranking invertido do catálogo do portal, o Top 5 de mundos marcantes e a lista de critérios avaliados.
* `comparativos.html`: Tabelas comparativas de plataformas (com uso de `colspan` e `rowspan`), requisitos técnicos mínimos e recomendados para PC e comparativo de modos de jogo.
* `sobre.html`: Informações acadêmicas do projeto, glossário de termos essenciais do universo gamer (`FPS`, `RPG`, `DLC`, `NPC`, `Mundo Aberto` e `Survival Horror`) e referências.
* `estilos.css`: Folha de estilos principal do portal (paleta de cores escura/neon, tipografia, estilização de links, listas e tabelas zebradas).
* `estilos-alternativos.css`: Folha de estilos alternativa em tema claro mantendo a mesma estrutura HTML.
* `imagens/`: Diretório contendo o favicon, capas dos jogos e GIFs ilustrativos.

## Uso de Inteligência Artificial no Desenvolvimento
* **Ferramentas utilizadas:** Google Gemini.

### Situações em que a IA auxiliou no desenvolvimento
1. **Estruturação inicial e esqueleto do projeto:** Auxiliou na organização da árvore de diretórios e na criação da estrutura semântica base (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>` e `<footer>`) compartilhada entre as cinco páginas HTML.
2. **Completamento do catálogo e organização de dados:** Sugeriu títulos complementares (*The Witcher 3: Wild Hunt*, *Counter-Strike 2*, *Red Dead Redemption 2* e *God of War Ragnarök*) para compor o catálogo de 10 jogos junto às escolhas iniciais, além de estruturar os dados técnicos nas tabelas de requisitos mínimos e recomendados de PC.
3. **Implementação de recursos específicos de HTML e CSS:** Auxiliou na escrita da estrutura de listas aninhadas por plataforma/gênero, na aplicação da lista ordenada invertida (`<ol reversed>`) e na configuração das tabelas comparativas com mesclagem de células (`colspan` e `rowspan`) e alternância de cores (`:nth-child`).

### Situações em que houve correção ou adaptação das sugestões da IA
1. **Reordenação da página `jogos.html`:** Inicialmente, a IA posicionou as fichas descritivas antes das listas aninhadas de plataformas e gêneros. A estrutura foi adaptada para exibir primeiro as listas de navegação rápida por categoria no topo da página, seguidas pelas fichas detalhadas.
2. **Separação de responsabilidades entre páginas:** A IA sugeriu incluir tabelas na página `jogos.html`, mas o conteúdo foi reorganizado para concentrar apenas listas e fichas em `jogos.html`, deixar os rankings em `rankings.html` e centralizar todas as tabelas em `comparativos.html`.
3. **Inclusão do ranking mundial e preservação de classes CSS:** Na página `rankings.html`, a ordem foi ajustada para apresentar primeiro o ranking mundial histórico (baseado no Metacritic) antes do ranking interno do site, além de garantir que as classes originais de estilização de imagens (`class="capa-jogo"`) fossem mantidas intactas durante a refatoração do HTML.

## Referências
* **Informações oficiais dos jogos e estúdios:** Rockstar Games, Nintendo, Capcom (Resident Evil), Electronic Arts, CD Projekt Red (The Witcher), Valve (Counter-Strike 2) e Sony Interactive Entertainment (PlayStation).
* **Dados de avaliação crítica (Ranking Mundial):** Metacritic (compilação histórica de notas da crítica especializada).
* **Especificações técnicas de hardware:** Páginas oficiais de suporte e lojas digitais (Steam e Epic Games Store) para requisitos mínimos e recomendados de PC.
* **Imagens e ícones:** Capas promocionais oficiais dos respectivos jogos, GIFs e ícone personalizado armazenados localmente na pasta `imagens/`.