# Carrossel de Datas

## Sobre a atividade

Protótipo de calendário em formato de carrossel semanal. A interface organiza os dias em grupos de semanas e oferece controles para avançar e voltar, além de permitir selecionar visualmente um dia.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Arquivos

- `carrosselData/index.html`: primeira versão da estrutura do calendário.
- `carrosselData/index2.html`: segunda versão da marcação, com áreas adicionais comentadas.
- `carrosselData/script.js`: navegação entre semanas, preenchimento dos rótulos de data e seleção do dia.
- `carrosselData/script2.js`: script associado à segunda versão.
- `carrosselData/style.css`: estilos do carrossel.

## Funcionamento

O JavaScript identifica as semanas disponíveis, mantém um contador para a navegação, associa os botões às âncoras das semanas e preenche os campos com dia e mês. Ao clicar em um dia, a classe `selecionado` é transferida para o botão escolhido.

## Como executar

Abra `carrosselData/index.html` ou `carrosselData/index2.html` no navegador. Para a segunda versão, mantenha os arquivos na mesma pasta.

## Limitações observadas

O código de datas utiliza regras manuais para os dias dos meses e precisa de revisão para tratar corretamente meses com 28, 29 e 30 dias e a virada do ano. O objetivo documentado é o protótipo de navegação/seleção, não um calendário completo de agendamento.
