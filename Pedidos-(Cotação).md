# Requisição

Para solicitar uma cotação deve-se realizar uma requisição `POST` para a rota a partir do servidor:
`/api/orders`

Por exemplo, utilizando o servidor do Heroku como base, a rota da requisição seria:
`http://floating-beach-79998.herokuapp.com/api/orders/?format=json`.

O tipo do conteúdo enviado no corpo da requisição deve ser um `application/json` e deve possuir o seguinte formato:
```json
{
  "items": [
    {
      "product_id": ID_DO_PRODUTO,
      "quantity": QUANTIDADE
    }
  ]
}
```

Vários itens podem ser enviados pela cotação, basta adicionar na lista contida na chave "items" do JSON acima.

# Listar cotações
Para listar as cotações basta realizar uma requisição `GET` para a seguinte rota a partir do servidor:
`/api/orders/?format=json`.

# Recuperar cotação
Para visualizar uma cotação basta realizar uma requisição `GET` para a seguinte rota a partir do servidor:
`/api/orders/{id}/?format=json` onde {id} deve ser substituído pelo ID da cotação.