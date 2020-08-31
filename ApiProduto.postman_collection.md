`{
	"info": {
		"_postman_id": "4ddfe19b-ebbe-41b7-9fca-9d4846f6a2d0",
		"name": "ApiProduto",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "Criar",
			"protocolProfileBehavior": {
				"disabledSystemHeaders": {}
			},
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \r\n    \"name\": \"nome produto4\",\r\n    \"description\": \"descricao produto4\",\r\n    \"value\": 6.0    \r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "http://localhost:8080/apw/api/v1/products",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"apw",
						"api",
						"v1",
						"products"
					]
				},
				"description": "ApiProduto-Create"
			},
			"response": []
		},
		{
			"name": "ListarTodos",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/apw/api/v1/products",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"apw",
						"api",
						"v1",
						"products"
					]
				},
				"description": "ApiProduto - listar tudo"
			},
			"response": []
		},
		{
			"name": "BuscarPorId",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/apw/api/v1/products/2",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"apw",
						"api",
						"v1",
						"products",
						"2"
					]
				}
			},
			"response": []
		},
		{
			"name": "Alterar",
			"request": {
				"method": "PUT",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"type": "text"
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{    \r\n    \"name\": \"nome produto2\",\r\n    \"description\": \"Alterado o produto 2\",\r\n    \"value\": 6.0    \r\n}"
				},
				"url": {
					"raw": "http://localhost:8080/apw/api/v1/products/2",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"apw",
						"api",
						"v1",
						"products",
						"2"
					]
				}
			},
			"response": []
		},
		{
			"name": "Excluir",
			"request": {
				"method": "DELETE",
				"header": [],
				"url": {
					"raw": "http://localhost:8080/apw/api/v1/products/2",
					"protocol": "http",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"apw",
						"api",
						"v1",
						"products",
						"2"
					]
				}
			},
			"response": []
		}
	],
	"protocolProfileBehavior": {}
}`