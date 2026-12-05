# Stats Preview Card Component

Um cartão de estatísticas de negócio com hierarquia visual clara, imagem de destaque e uma paleta escura com acentos roxos. Projeto de estudo de HTML e CSS baseado no desafio [Stats preview card component](https://www.frontendmentor.io/challenges/stats-preview-card-component-8JqbgoU62), do Frontend Mentor.

<p align="center">
  <img src="./preview.jpg" alt="Prévia do Stats Preview Card Component" width="720">
</p>

## Visão geral

A interface reúne uma chamada principal, uma descrição e três indicadores em um único cartão:

| Indicador | Valor |
| --- | ---: |
| Companies | 10k+ |
| Templates | 314 |
| Queries | 12m+ |

### Identidade visual

| Elemento | Cor |
| --- | --- |
| Plano de fundo | `#090b1a` |
| Cartão | `#1c1a38` |
| Destaque | `#aa5cdb` |
| Texto principal | `#ffffff` |

O texto usa a família Inter, carregada pelo Google Fonts, com tamanho base de 15 px.

## Tecnologias

- HTML5
- CSS3
- [Normalize.css](https://necolas.github.io/normalize.css/) 8.0.1
- [Inter](https://fonts.google.com/specimen/Inter)

## Executar localmente

O projeto é estático e não requer etapa de build:

1. Clone ou baixe este repositório.
2. Abra `index.html` no navegador ou sirva a pasta com uma extensão como **Live Server**, no Visual Studio Code.

O Normalize.css já está disponível em `vendor/`. A fonte Inter é obtida do Google Fonts e requer conexão com a internet.

## Organização dos arquivos

```text
.
├── design/                 # Referências visuais para desktop e mobile
├── fonts/
│   └── font.css            # Importação da família tipográfica
├── images/                 # Imagens do cartão e favicon
├── page/
│   └── page.css            # Entrada e composição dos estilos
├── styles/
│   ├── blocks/
│   │   └── card.css        # Estilos do componente
│   └── style.css           # Estilos complementares
├── vendor/
│   └── node_modules/
│       └── normalize.css/  # Normalização entre navegadores
├── index.html              # Marcação da página
├── package.json            # Dependência do Normalize.css
├── package-lock.json       # Versões resolvidas das dependências
└── preview.jpg             # Prévia do projeto
```

## Créditos

- Desafio e referências visuais: [Frontend Mentor](https://www.frontendmentor.io/)
- Tipografia: [Inter, Google Fonts](https://fonts.google.com/specimen/Inter)

Para publicar sua versão, substitua “Your Name Here” pelo seu nome ou perfil no rodapé de `index.html`.
