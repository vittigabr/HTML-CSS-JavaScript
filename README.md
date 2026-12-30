# PageLogin — Login e Cadastro

## Sobre a atividade
Projeto de estudo de autenticação com interface de login/cadastro e uma estrutura inicial de back-end em Node.js. A branch separa os arquivos de interface dos arquivos de servidor.

## Tecnologias e dependências
- HTML, CSS e JavaScript no front-end.
- Node.js e Express no back-end.
- MySQL, por meio do módulo de configuração de banco.
- bcrypt, jsonwebtoken, cors e dotenv aparecem entre as dependências/configurações do servidor.

## Estrutura
- `PageLogin/frontend/index.html`: telas de login e cadastro.
- `PageLogin/frontend/style.css` e `script.js`: apresentação e alternância/interações da interface.
- `PageLogin/backend/index.js`: inicialização do servidor.
- `PageLogin/backend/config/database.js`: configuração de conexão com o banco.
- `PageLogin/backend/routes/usuarios.js`: rotas relacionadas a usuários.
- `PageLogin/backend/package.json` e `package-lock.json`: dependências Node.

## Como executar
Instale Node.js. No diretório `PageLogin/backend`, instale as dependências com `npm install`, configure as variáveis de ambiente e inicie o servidor conforme os scripts do `package.json`. Sirva o front-end localmente e ajuste a URL da API conforme a configuração do servidor.

## Segurança importante
O repositório contém um arquivo `.env` e uma pasta `node_modules` versionados. Não compartilhe valores de credenciais. Remova o arquivo de ambiente do controle de versão, adicione-o ao `.gitignore` e mantenha um `.env.example` sem segredos. Se alguma senha, chave JWT ou credencial de banco já foi publicada, revogue/rotacione imediatamente. Não envie credenciais reais ao navegador.

## Estado do projeto
A estrutura indica uma implementação em desenvolvimento. A presença de dependências e arquivos de rotas não garante que cadastro, login, autenticação JWT e persistência estejam concluídos; valide as rotas e a conexão antes de utilizar.
