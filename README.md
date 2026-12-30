# Jogo da Forca

## Sobre a atividade
Implementação de um jogo da forca no navegador. O jogador tenta descobrir uma palavra secreta, informando letras individualmente, com limite de seis erros.

## Tecnologias
HTML5, CSS3 e JavaScript.

## Arquivos
- `jogoForca/index.html`: estrutura do jogo, palavra oculta, letras usadas, contador de erros e controles.
- `jogoForca/script.js`: sorteio da palavra, registro das tentativas, atualização da palavra exibida e verificação de vitória/derrota.
- `jogoForca/style.css`: estilos da interface.

## Regras e funcionamento
A palavra é escolhida aleatoriamente de uma lista definida no JavaScript. Letras já utilizadas não são aceitas novamente. Letras incorretas aumentam o contador de erros; o jogador vence ao revelar todas as letras e perde ao atingir seis erros. O botão Reiniciar inicia uma nova rodada.

## Como executar
Abra `jogoForca/index.html` no navegador ou use Live Server.
