# Experimento CSS — Coração

## Sobre a atividade

Pequeno experimento de interface que demonstra a criação de um coração utilizando pseudo-elementos CSS e uma interação simples com botão.

## Tecnologias

- HTML5
- CSS3
- JavaScript

## Arquivos

- `Coracao/index.html`: contém a estrutura, os estilos internos e o script de interação.
- `Coracao/script.js`: versão separada da lógica que manipula o botão e as classes da caixa.
- `Coracao/style.css`: arquivo de estilos da pasta; a página HTML também possui estilos definidos internamente.

## Funcionamento

O coração é construído com os pseudo-elementos `::before` e `::after), utilizando formas arredondadas e rotações. O botão altera classes da caixa e seu próprio texto, mudando a apresentação do conteúdo.

## Como executar

Abra `Coracao/index.html` no navegador.

## Observação

O HTML possui o JavaScript embutido e também há uma versão externa em `script.js`. A marcação deve ser conferida para definir qual implementação será mantida e evitar duplicação caso os dois scripts sejam carregados juntos.
