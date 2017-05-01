## Consulta de Produtos
Para retornar os produtos disponíveis no servidor basta realizar uma chamada `GET` para seguinte rota a partir do servidor:
`/api/products/?format=json`

Por exemplo, utilizando o servidor do Heroku como base, a rota da requisição seria:
`http://floating-beach-79998.herokuapp.com/api/products/?format=json`

## Criação de produtos
Endpoint: `POST /api/products/`

JSON da Requisição:
```
{
  "name": "Nome do Produto",
  "short_name": "Nome curto do Produto",
  "description": "Descrição do Produto",
  "price": 25.50
}
```