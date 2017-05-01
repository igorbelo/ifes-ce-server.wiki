Para realizar um pedido deve-se realizar uma requisição POST para a rota a partir do servidor: `/api/orders`

Por exemplo, utilizando o servidor do Heroku como base, a rota da requisição seria: http://floating-beach-79998.herokuapp.com/api/orders/?format=json.

O tipo do conteúdo enviado no corpo da requisição deve ser um application/json e deve possuir o seguinte formato:
```
{
  "items": [
    {
      "product_id": ID_DO_PRODUTO,
      "quantity": QUANTIDADE
    }
  ]
}
```
Vários itens podem ser enviados no pedido, basta adicionar na lista contida na chave "items" do JSON acima.

## Listar pedidos

Para listar os pedidos basta realizar uma requisição GET para a seguinte rota a partir do servidor: `/api/orders/?format=json`.

## Recuperar pedido

Para visualizar um pedido basta realizar uma requisição GET para a seguinte rota a partir do servidor: `/api/orders/{id}/?format=json` onde `{id}` deve ser substituído pelo ID do pedido.