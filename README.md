# Soma-Rápida

Aplicação web para leitura e organização de comprovantes de compra a partir de fotos, utilizando inteligência artificial para extrair estabelecimento, data, categoria, itens, valores e total da despesa.

## Prévia do projeto

![Captura de tela do aplicativo Soma-Rápida](./assets/preview.png)

![alt text](image.png)

## Tecnologias e bibliotecas utilizadas

- **HTML5** (estrutura da interface, input de imagem e área de exibição do resumo)
- **CSS3** (variáveis CSS `:root`, gradientes, `backdrop-filter`, layout em cartão e estilos separados em `css/`)
- **JavaScript (ES6+)** (`script.js` com função assíncrona `lerFoto()` para leitura do arquivo e injeção dinâmica do resumo)
- **Puter.js (`v2`)** (`puter.ai.chat` para análise da imagem do comprovante via IA)
- **Google Fonts** (`Orbitron` e `Share Tech`)

## Funcionalidades

- **Seleção/fotografia de comprovante:** botão de upload (`input[type="file"]` com `accept="image/*"`) para enviar uma foto ou imagem da nota/comprovante.
- **Indicador de carregamento:** exibe `assets/imagem/loading.gif` enquanto o comprovante está sendo analisado.
- **Resumo estruturado do comprovante:** injeta na tela um bloco formatado com estabelecimento, data, categoria, lista de itens com valores e total.
- **Painel de total gasto:** área de destaque para acompanhamento do valor total.

## Estrutura de pastas

```text
├── index.html
├── script.js
└── css/
    ├── geral.css
    ├── sections.css
    └── footer.css