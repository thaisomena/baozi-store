
## Baozi Store — API REST

API REST desenvolvida em Java com Spring Boot para gerenciamento de clientes, produtos e pedidos da Baozi Store.

## Tecnologias
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Postman

## Funcionalidades
A API permite cadastrar, consultar e excluir clientes, produtos e pedidos.

## Entidades
- **Cliente:** id, nome, clienteDesde
- **Produto:** id, nome, preco, estoque
- **Pedido:** id, clienteId, produtoId, quantidade

## Endpoints
| Recurso | Endpoints |
|---|---|
| Clientes | `GET /clientes`, `GET /clientes/{id}`, `POST /clientes`, `DELETE /clientes/{id}` |
| Produtos | `GET /produtos`, `GET /produtos/{id}`, `POST /produtos`, `DELETE /produtos/{id}` |
| Pedidos | `GET /pedidos`, `GET /pedidos/{id}`, `POST /pedidos`, `DELETE /pedidos/{id}` |

## Banco de dados
O projeto utiliza MySQL. Configure as credenciais do banco no arquivo `src/main/resources/application.properties` antes de executar.

## Como executar
1. Configure o banco de dados MySQL.
2. Abra o projeto em uma IDE compatível com Maven.
3. Verifique as configurações de conexão com o banco.
4. Execute a aplicação Spring Boot.

## Testes
Os endpoints foram testados utilizando o Postman.
