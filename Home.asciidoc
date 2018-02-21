# Bem vindos à API da Cota Parlamentar.

Esta API é um projeto bastante simples.  Trata-se uma aplicação que filtra registros contidos nos arquivos .csv referentes às despesas de deputados obtidos no site da [Câmara dos Deputados](http://www2.camara.leg.br/transparencia/cota-para-exercicio-da-atividade-parlamentar/dados-abertos-cota-parlamentar).
Esta aplicação está hospedada em uma instância grátis do Heroku. Portanto, há limitações de tempo de uso a serem vista [aqui](https://www.heroku.com/pricing#dynos). A principal delas é que após 30 minutos de inatividade a aplicação "dorme" fazendo com que a primeira requisição após demora mais do que o usual.

## Como usar

Há 3 parâmetros a serem fornecidos na rota: /:ano/:nome_do_deputado/:tipo de despesa

Os parâmetros devem ser fornecidos exatamente como aparecem nos menus disponíveis em **Exemplo de informações** na página [Cota Patronal API](https://cota-parlamentar.herokuapp.com/), incluindo espaços e pontos.


## A Resposta
O resultado é JSON contendo um array de objetos com as seguintes propriedades:

{"nome",
"numeroCarteiraDeputado",
"estado",
"partido",
"tipoDespesa",
"desricaoEspecifica",
"fornecedor",
"cnpjFornecedor",
"data",
"valor",
"numeroRestituicao"}

## IMPORTANTE

A aplicação está hospedada em uma instância gratuita do Heroku. De acordo com a [documentação](https://devcenter.heroku.com/articles/request-timeout) se a tarefa passada para a aplicação demorar mais do que 30 segundos, o servidor deles vai encaminhas responder com um status 503, e a resposta efetivamente dada pela aplicacão não será encaminhada. Esta é uma limitação da plataforma Heroku.  As alternativas a isso seriam a utilização dos dados em banco de dados ou a hospedagem eu outra plataforma. 