# Atividade de Clima

## Sobre a atividade

Projeto de consulta meteorológica que permite informar uma cidade e visualizar dados do clima atual. A branch contém uma primeira versão simples e uma versão aprimorada, com mais indicadores e gráficos de previsão.

## Tecnologias e serviços

- HTML, CSS e JavaScript.
- API OpenWeather para dados meteorológicos.
- Chart.js para visualização de dados em gráficos.
- Node.js e dotenv aparecem na configuração da atividade aprimorada.

## Estrutura principal

- `index.html`, `style.css` e `script.js`: primeira versão da consulta de clima.
- `atividade-aprimorada/index.html`: interface ampliada com temperatura mínima e máxima, sensação térmica, vento, rajadas, chuva, umidade, descrição e horários do nascer e pôr do sol.
- `atividade-aprimorada/tabela.js`: consulta o clima atual, atualiza os campos da página e adapta o fundo conforme a descrição meteorológica.
- `atividade-aprimorada/grafico.js`: consulta a previsão e monta gráficos de temperatura e chuva com Chart.js.
- `atividade-aprimorada/style.css`: estilos da versão ampliada.
- `atividade-aprimorada/assets/`: imagens e fundos associados às condições climáticas.
- `test-chart/`: página de teste isolado de gráficos.
- `package.json` e `package-lock.json`: dependências Node declaradas.

## Funcionamento

Na versão simples, o usuário informa uma cidade. O JavaScript consulta a API, converte a velocidade do vento para km/h e apresenta temperatura, sensação térmica, umidade e descrição. Na versão aprimorada, os dados são distribuídos em blocos e são gerados gráficos de previsão.

## Como executar

Abra `index.html` para a versão simples. Para a versão aprimorada, consulte a configuração da API e abra `atividade-aprimorada/index.html` por um servidor local.

## Segurança e configuração

A atividade contém referências a credenciais de API no código/configuração versionada. Não reutilize nem publique chaves expostas: revogue a chave comprometida, gere outra e configure-a fora do front-end. Variáveis de ambiente do Node não ficam automaticamente disponíveis no JavaScript executado pelo navegador; uma chave privada deve ser mantida em um back-end. O arquivo `tabela.js` usa sintaxe de módulo, portanto a execução deve ocorrer por servidor local e sua configuração precisa ser ajustada para o ambiente do navegador.

## Limitações observadas

A documentação descreve os recursos presentes no código; a integração da chave e a execução da versão aprimorada precisam ser revisadas antes de considerar a aplicação pronta para uso.
