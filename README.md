# Stats Preview Card Component

Card de estatísticas com tema escuro e detalhes em roxo, desenvolvido como solução para o desafio [Stats preview card component](https://www.frontendmentor.io/challenges) do Frontend Mentor.

![Preview do projeto](./preview.jpg)

## 📌 Sobre o projeto

O componente apresenta um card com uma chamada principal, uma breve descrição, uma imagem em destaque e três indicadores de negócio:

| Indicador | Valor |
| --------- | ----- |
| Companies | 10k+  |
| Templates | 314   |
| Queries   | 12m+  |

O objetivo foi praticar a construção de um componente com hierarquia visual clara, seguindo um layout de referência (versões desktop e mobile), com HTML semântico e CSS organizado em arquivos separados.

## 🛠️ Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

- **HTML5** com `meta viewport` para responsividade
- **CSS3** organizado por blocos (metodologia BEM)
- **[Normalize.css](https://github.com/necolas/normalize.css) 8.0.1** para padronização entre navegadores
- **[Inter](https://fonts.google.com/specimen/Inter)** (Google Fonts) como fonte principal

## 🎨 Design

| Uso        | Cor       |
| ---------- | --------- |
| Fundo      | `#090b1a` |
| Card       | `#1c1a38` |
| Destaque   | `#aa5cdb` |
| Texto      | `#ffffff` |

Os arquivos de referência visual (desktop e mobile) estão na pasta `design/`.

## 📁 Estrutura do projeto

```
├── design/                 # Referências visuais (desktop e mobile)
├── fonts/
│   └── font.css            # Importação da fonte Inter
├── images/                 # Imagens do projeto
├── page/
│   └── page.css            # Ponto de entrada dos estilos
├── styles/
│   ├── blocks/
│   │   └── card.css        # Estilos do componente card
│   └── style.css           # Estilos complementares
├── vendor/
│   └── node_modules/
│       └── normalize.css/  # Biblioteca de normalização
├── index.html
├── package.json
└── preview.jpg
```

## 🚀 Como executar

Não há etapa de build. Para rodar localmente:

```bash
# Clone o repositório
git clone https://github.com/leandro-90/stats-preview-card-component-main.git

# Acesse a pasta
cd stats-preview-card-component-main
```

Depois, abra o `index.html` no navegador ou sirva a pasta com uma ferramenta como a extensão **Live Server** do VS Code.

> A fonte Inter é carregada via Google Fonts, então é necessário ter conexão com a internet.

## 📚 O que pratiquei

- Estruturação de um componente a partir de um layout de referência
- Organização de CSS em blocos (BEM) e arquivos separados
- Uso de tipografia e paleta de cores consistentes

## 🙏 Créditos

- Desafio criado pelo [Frontend Mentor](https://www.frontendmentor.io)
- Fonte [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts

## 👤 Autor

**Leandro Ferreira**

- GitHub: [@leandro-90](https://github.com/leandro-90)
- LinkedIn: [Leandro Ferreira](https://www.linkedin.com/in/leandro-ferreira-65012844a/)
- Discord: `leandro_f.98`
