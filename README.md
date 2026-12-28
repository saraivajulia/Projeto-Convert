# Conversor de Moedas

Um conversor de moedas simples e responsivo desenvolvido com HTML, CSS e JavaScript puro. A aplicação permite converter valores de **Dólar Americano (USD)**, **Euro (EUR)** e **Libra Esterlina (GBP)** para **Real Brasileiro (BRL)** diretamente no navegador.

## Funcionalidades

- **Seleção de moeda:** suporte para USD (`US$`), EUR (`€`) e GBP (`£`).
- **Filtro de entrada:** validação em tempo real usando expressão regular (`/\D+/g`) para aceitar apenas números.
- **Cálculo e cotação unitária:** exibe tanto a cotação da moeda selecionada (ex.: `US$ 1 = R$ 5,67`) quanto o total convertido.
- **Formatação brasileira:** formatação automática dos valores para o padrão `pt-BR` (`R$`) com `toLocaleString`.
- **Tratamento de erros:** verificação de valores inválidos (`isNaN`) e bloco `try/catch` para manter a experiência estável.

## Tecnologias Utilizadas

- **HTML5:** estrutura semântica do formulário e da interface.
- **CSS3:** estilização, layout e exibição dinâmica do resultado (`show-result`).
- **JavaScript (ES6+):** manipulação do DOM, eventos (`input` e `submit`), Regex e formatação de moedas.

## Estrutura de Pastas

```text
Projeto-Convert/
├── img/               # Ícones e logotipo da aplicação
├── index.html         # Estrutura principal da página
├── styles.css         # Estilos e layout
└── script.js          # Lógica de conversão e interatividade
