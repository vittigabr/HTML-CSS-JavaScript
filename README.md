# Site Bijū — Naruto

## Sobre a atividade
Coleção de experimentos de interface inspirados nas nove Bijū do universo Naruto. A branch preserva diferentes versões do site e uma pasta de experimentação com dados JSON e carrinho.

## Tecnologias e recursos
HTML5, CSS3, JavaScript, JSON e LocalStorage.

## Organização
- `1.0.0/`: primeira versão com navegação por seções e apresentação das Bijū.
- `2.0.0/`: interface de seleção de personagem, com painel principal e botões com imagens.
- `3.0.0/`: versão baseada em cards e elemento `dialog` para exibir detalhes.
- `assets/`: imagens das nove Bijū.
- `teste_experimento/`: protótipo de cards, dados em `json/dadosBijuus.json`, testes de leitura de JSON/LocalStorage e página de carrinho.

## Funcionalidades estudadas
As versões exploram navegação por âncoras, seleção visual de personagens, cards, modal e inclusão de itens em carrinho. O script de carrinho lê os dados armazenados em LocalStorage e monta a lista na página.

## Como executar
Abra o `index.html` da versão desejada. Para o experimento, abra `teste_experimento/index.html` e navegue até a página de carrinho.

## Observação
As versões são protótipos independentes e não devem ser consideradas um único fluxo consolidado. O conteúdo e a persistência do carrinho dependem dos scripts de teste e do armazenamento local do navegador.
