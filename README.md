# Pokédex

Uma Pokédex web com visual inspirado nos dispositivos clássicos da franquia Pokémon. Desenvolvida com **React**, **Tailwind CSS** e **PokéAPI**, a aplicação transforma a consulta de dados dos Pokémon em uma experiência que simula o uso de uma Pokédex física.

🔗 **Acesse a aplicação:** https://pokedex-opal-seven.vercel.app/

---

## Sobre o projeto

O projeto foi pensado para ir além de uma listagem convencional de Pokémon. Sua interface recria a identidade visual de uma Pokédex, com corpo vermelho, telas de consulta, indicadores luminosos, botões de navegação e uma área de informações organizada em diferentes categorias.

Os dados são obtidos em tempo real pela [PokéAPI](https://pokeapi.co/), permitindo consultar Pokémon pelo nome ou número e navegar pela Pokédex.

## Funcionalidades

### Consulta de Pokémon

- Busca por nome ou número.
- Navegação entre Pokémon com os controles **Anterior** e **Próximo**.
- Exibição da arte oficial, número, geração, nome e tipos.
- Informações de altura, peso e experiência base.

### Painel de informações

A Pokédex possui seis seções para explorar os dados:

| Seção | Informações |
| --- | --- |
| Informações | Nome, número, categoria, altura, peso e descrição |
| Estatísticas | Atributos base do Pokémon |
| Evoluções | Linha evolutiva e condições de evolução |
| Variações | Formas alternativas, Mega Evoluções e outras variações disponíveis |
| Habilidades | Habilidades comuns e ocultas, com descrições |
| Habitat | Habitat, geração, taxa de captura, fraquezas e resistências |

### Navegação da aplicação

- **Início:** tela principal da Pokédex.
- **Favoritos:** seção planejada para salvar Pokémon.
- **Time:** seção planejada para montar uma equipe.
- **Sobre:** informações sobre o projeto.

> As áreas de Favoritos e Time ainda estão em desenvolvimento. Os itens aparecem na navegação, mas o gerenciamento de favoritos e equipes ainda não está implementado.

## Tecnologias utilizadas

| Tecnologia | Utilização |
| --- | --- |
| React 19 | Construção da interface e gerenciamento de estado |
| JavaScript | Lógica da aplicação e consumo de dados |
| Tailwind CSS 3 | Estilização e layout responsivo |
| Vite | Ambiente de desenvolvimento e build |
| PokéAPI | Fonte dos dados dos Pokémon |
| Oxlint | Análise estática do código |

## Identidade visual

A interface combina elementos de uma Pokédex clássica com uma apresentação moderna:

- **Vermelho:** estrutura principal do dispositivo.
- **Azul:** controles e elementos de navegação.
- **Amarelo:** destaques e indicadores.
- **Verde:** telas e elementos de leitura.
- **Press Start 2P, VT323 e Rubik:** tipografias para títulos, telas e textos da interface.

## Como executar o projeto

### Pré-requisitos

- Node.js **20.19+** ou **22.12+**
- npm

### 1. Clone o repositório

```bash
git clone https://github.com/Dferreiraz/Pokedex.git
```

### 2. Acesse a pasta

```bash
cd Pokedex
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Inicie o servidor de desenvolvimento

```bash
npm run dev
```

Acesse o endereço informado no terminal para visualizar a aplicação.

### Outros comandos

```bash
npm run build    # Gera a versão de produção
npm run preview  # Executa uma prévia da build
npm run lint     # Analisa o código com Oxlint
```

## Estrutura do projeto

```text
Pokedex/
├── public/
│   └── favicon.png
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Footer.jsx
│   │   │   ├── Header.jsx
│   │   │   └── Sidebar.jsx
│   │   └── pokedex/
│   │       └── PokedexShell.jsx
│   ├── pages/
│   │   ├── About.jsx
│   │   ├── Favorites.jsx
│   │   └── Team.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

## API

Os dados são fornecidos pela **[PokéAPI](https://pokeapi.co/)**, uma API REST pública e gratuita com informações sobre Pokémon, espécies, habilidades, evoluções, tipos e muito mais.

- Documentação: https://pokeapi.co/docs/v2

## Objetivo

Este projeto faz parte dos meus estudos em desenvolvimento Front-End. O foco está na construção de uma interface rica em detalhes, componentização com React, consumo de APIs, gerenciamento de estados e estilização com Tailwind CSS.

---

Desenvolvido por **Dferreiraz**.
