# Bem vindos à API da Cota Parlamentar.

Esta API é um projeto bastante simples.  Trata-se uma aplicação que filtra registros contidos nos arquivos .csv referentes às despesas de deputados obtidos no site da [Câmara dos Deputados](http://www2.camara.leg.br/transparencia/cota-para-exercicio-da-atividade-parlamentar/dados-abertos-cota-parlamentar).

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

## OBSERVAÇÃO
Esta aplicação foi inicialmente escrita em Node. Porém, considerando que a tarefa era muito demorada, ele foi reescrita em Go.

