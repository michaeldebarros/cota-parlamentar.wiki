# Bem vindos à API da Cota Parlamentar.

Esta API é um projeto bastante simples.  Trata-se uma aplicação que filtra registros contidos nos arquivos .csv referentes às despesas de deputados obtidos no site da [Câmara dos Deputados](http://www2.camara.leg.br/transparencia/cota-para-exercicio-da-atividade-parlamentar/dados-abertos-cota-parlamentar).

## Como usar

Há 3 parâmetros a serem fornecidos na rota: /:ano/:nome_do_deputado/:tipo de despesa

Os parâmetros devem ser fornecidos exatamente como aparecem nos menus disponíveis em **Exemplo de informações** na página [Cota Parlamentar](www.cotaparlamentar.com), incluindo espaços e pontos. Recomenda-se copiar e colar os parâmetros do campo "value" dos menus presentes no cliente dessa aplicação [aqui](https://github.com/michaeldebarros/cota-parlamentar-frontend/blob/development/src/components/Form.js).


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

Caso a resposta não seja encontrada a aplicação retorna um "null".

## OBSERVAÇÃO
Esta aplicação foi inicialmente escrita em Node. Porém, considerando que a tarefa era muito demorada, ele foi reescrita em Go, presente [neste](https://github.com/michaeldebarros/cota-parlamentar-go) repositório.

