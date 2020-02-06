# Welcome to the tpi_rails wiki!

## Rutas y ejemplos de uso.
## Products

### POST /products

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' -X POST -d '{"data": {"type":"products", "attributes":{"code":"asd234567", "description":"A description.", "detail":"A detail.", "cost-per-unit": 199.99 }}}' http://localhost:3000/products

### GET /products

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/products/in_stock

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/products/scarce

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/products/all

### Para seleccionar una página:
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**'  http://localhost:3000/products/all?page%5Dnumber=2

### GET /products/:codigo/items
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json'
-H 'Authorization: **token**' http://localhost:3000/products/1/items

### POST /products/:codigo/items
Para crear items:
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**'  -X POST -d '{"data": {"type": "items"}, "meta": {"cantidad": "2"}}' http://localhost:3000/products/1/itemsUsuarios

## Sessions

### POST /sessions
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -d '{"data": {"type":"users", "attributes":{"username":"user1", "password":"12345"}}}' http://localhost:3000/sessions

## Users
###Para crear usuarios:
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type: application/vnd.api+json' -X POST -d '{"data":{"type":"users", "attributes":{"username":"user5", "password":"12345"}}}' http://localhost:3000/users

## Sells

### POST /sells
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' -X POST -d '{ "data": { "type": "sells", "relationships": {"user":{"data":{"type":"users","id":"**user_id_existente**"}},"cliente-dependiente":{"data":{"type":"cliente_dependientes", "id":"1"}},"cliente-autonomo":{"data":{"type":"cliente_autonomos", "id":"1"}}}}, "meta":{"product1":{"product_id":1, "cantidad":4}}}' http://localhost:3000/sells

### GET /sells

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/sells

### Para incluir los items de la venta en un compund document:
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/sells/49?include=items

## Reservations

### POST /reservations
curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' -X POST -d '{ "data": { "type": "reservations", "attributes":{}, "relationships": {"user":{"data":{"type":"users","id":"**user_id_existente**"}},"cliente-dependiente":{"data":{"type":"cliente_dependientes", "id":"1"}}}}, "meta":{"product1":{"product_id":1, "cantidad":1}}}' http://localhost:3000/reservations

### DELETE /reservation/:id

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' -X DELETE -d '{"data": {"type": "reservations"}}' http://localhost:3000/reservations/2

### PUT /reservations/:id/vender

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' -X PUT -d '{ "data": { "type": "reservations", "id":5}}' http://localhost:3000/reservations/5/vender

### GET /reservations/id?include= (**items**/**sell**)

curl -i -H "Accept: application/vnd.api+json" -H 'Content-Type:application/vnd.api+json' -H 'Authorization: **token**' http://localhost:3000/reservations/5?include=items/sell