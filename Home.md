# Bem vindos à API da Cota Parlamentar.

Esta API é um projeto bastante simples.  Trata-se uma aplicação que filtra registros contidos nos arquivos .csv referentes às despesas de deputados obtidos no site da [Câmara dos Deputados](http://www2.camara.leg.br/transparencia/cota-para-exercicio-da-atividade-parlamentar/dados-abertos-cota-parlamentar).
Esta aplicação está hospedada em uma instância grátis do Heroku. Portanto, há limitações de tempo de uso a serem vista [aqui](https://www.heroku.com/pricing#dynos). A principal delas é que após 30 minutos de inatividade a aplicação "dorme" fazendo com que a primeira requisição após demora mais do que o usual.

**IMPORTANTE**

A API estará temporariamente indisponível.  Ocorre que a Heroku retorna um código de erro 503 após 30 segundos do recebimento da requisição. Na verdade são 30 segundos após o servidor encaminha a tarefa pra o Dyno. Após esse tempo o próprio servidor responde com o código de erro, enquanto o Dyno ainda está realizando a tarefa.  Esta aplicação é um simples *parser* de arquivos bem grandes, contendo milhares de registros, em ordem alfabética do Deputado.  Essa tarefa pode facilmente demorar mais de 30 segundos.

No cliente, ao receber o código 503 do servidor do Heroku, é feita nova requisição para buscar as informações. Se a tarefa não tiver sido completada quando da nova requisição, a aplicação retornará o resultado da última requisição que obteve sucesso.

Este é um problema a ser resolvido: a) fazendo uma hash table com os arquivos; b)utilizar um baco de dados; c) alterar o servidor para algum que não imponha o limite de 30 segundos como faz o Heroku.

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