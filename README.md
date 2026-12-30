# PetVida — Clínica Veterinária

## Sobre a atividade

Protótipo de interface para um sistema de gerenciamento de clínica veterinária, apresentado com a identidade visual **PetVida**. A branch contém uma página inicial e uma tela de login.

## Tecnologias

- HTML5
- CSS3
- JavaScript para interação de exibição/ocultação da senha.

## Estrutura dos arquivos

- `index.html`: página inicial com menu lateral, apresentação do sistema e cartões de acesso.
- `login.html`: formulário visual de login com e-mail e senha.
- `script/login-cadastro.js`: alterna o tipo do campo de senha entre `password` e `text`.
- `style/style.css`: estilos gerais da interface.
- `style/login-cadastro.css`: estilos específicos da tela de login.
- `style/variables.css`: variáveis de estilo.
- `assets/`: logotipo, ícones de navegação, usuário, animais e controles visuais.

## Telas e elementos

A página inicial apresenta atalhos para início, login/cadastro, cadastro de animal, cadastro de dono e consulta de animais e donos. A tela de login possui campos de e-mail e senha e um ícone para visualizar a senha digitada.

## Como executar

Abra `index.html` no navegador ou utilize o Live Server. A tela de login pode ser acessada pelo próprio menu.

## Escopo atual

Os links de cadastro de animais, donos e listagem aparecem como itens de interface, mas não há páginas ou operações de persistência implementadas nesta branch. O formulário de login também não está conectado a um serviço de autenticação.
