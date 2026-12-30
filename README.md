# Calculadora de IMC

## Sobre a atividade

Página que calcula o Índice de Massa Corporal (IMC) a partir do peso em quilogramas e da altura em metros. O resultado é exibido junto de uma classificação visual.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Estrutura

- `CalculadoraIMC/index.html`: campos de peso e altura, botão de cálculo, tabela de faixas e painel de resultado.
- `CalculadoraIMC/script.js`: normaliza vírgula decimal, calcula o IMC e escolhe a classificação.
- `CalculadoraIMC/style.css`: layout, cores e estilos da interface.
- `CalculadoraIMC/assets/`: ícones e imagem de fundo.

## Lógica do cálculo

A fórmula utilizada é:

`IMC = peso / (altura × altura)`

O valor é apresentado com uma casa decimal e comparado com faixas de classificação presentes na interface: abaixo do peso, peso normal, sobrepeso e graus de obesidade.

## Como executar

Abra `CalculadoraIMC/index.html` no navegador ou utilize o Live Server.

## Observação

A ferramenta é um exercício educativo e não substitui avaliação profissional de saúde. O código deve validar os campos antes do cálculo; entradas vazias, negativas ou inválidas podem produzir resultados inadequados.
