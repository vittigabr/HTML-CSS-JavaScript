# Calculadora

## Sobre a atividade

Implementação de uma calculadora visual para praticar eventos JavaScript, manipulação do DOM e operações matemáticas. A interface permite montar uma expressão utilizando os botões e visualizar o resultado.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Arquivos

- `calculadora/index.html`: estrutura do visor e teclado numérico.
- `calculadora/style.css`: layout, aparência dos botões e temas claro/escuro.
- `calculadora/script.js`: captura dos cliques e execução das operações.
- `calculadora/assets/`: ícones de limpar, divisão, multiplicação, soma, subtração e igualdade.

## Funcionalidades identificadas

- Entrada de números e ponto decimal.
- Soma, subtração, multiplicação e divisão.
- Operação de porcentagem por conversão para divisão por 100.
- Botão CE para limpar o visor e botão de apagar o último caractere.
- Alternância entre tema claro e escuro.
- Exibição do resultado ou de uma mensagem de erro.

## Como executar

Abra `calculadora/index.html` no navegador ou utilize o Live Server.

## Observação técnica

O código utiliza `eval()` para avaliar a expressão digitada no visor. Essa abordagem é simples para um exercício, mas não é recomendada para aplicações reais, pois pode executar código arbitrário. Uma versão mais segura deve interpretar e validar os operadores e operandos sem utilizar `eval()`.
