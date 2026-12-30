# Site de Seleção de Personagens

## Sobre a atividade
Interface de seleção de personagens apresentada como um painel visual com imagens de fundo, descrição e botões de navegação. Apesar do nome da branch, o conteúdo atual utiliza personagens fictícios com temática de tecnologia/ciberespaço.

## Tecnologias
HTML5, CSS3 e JavaScript.

## Arquivos
- `SiteGoku/index.html`: estrutura dos painéis de personagens e botões de seleção.
- `SiteGoku/js/index.js`: alterna o personagem e o botão que possuem a classe `selecionado`.
- `SiteGoku/style.css`: estilos principais.
- `SiteGoku/responsive.css`: ajustes responsivos.
- `SiteGoku/reset.css`: normalização de estilos.
- `SiteGoku/assets/`: imagens desktop/mobile e ícones de cada personagem.
- `SiteGoku/siteCaue/`: outra página com HTML, CSS e JavaScript.

## Funcionamento
Cada botão corresponde a um painel. Ao clicar, o JavaScript remove o estado selecionado do botão e do painel anterior e aplica-o aos elementos correspondentes ao índice clicado.

## Como executar
Abra `SiteGoku/index.html` no navegador ou utilize Live Server.

## Observação
As imagens possuem versões para diferentes larguras de tela, selecionadas por meio do elemento `picture` e da media query.
