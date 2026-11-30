# Baozi Store - API REST

Java 17 + Spring Boot 3 + Spring Data JPA + MySQL.

## Como rodar
1. Inicie o MySQL e ajuste `usuario` e `senha` em `src/main/resources/application.properties`
   (o banco `baozi_store` e as tabelas sao criados automaticamente).
2. No Eclipse: botao direito em `BaoziStoreApplication.java` > Run As > Java Application.
3. A API sobe em http://localhost:8080

## Endpoints (clientes, produtos e pedidos)
| Metodo | Rota             | Funcao             |
|--------|------------------|--------------------|
| POST   | /{recurso}       | criar              |
| GET    | /{recurso}/{id}  | consultar por ID   |
| GET    | /{recurso}       | listar todos       |
| PUT    | /{recurso}/{id}  | atualizar (opcional) |
| DELETE | /{recurso}/{id}  | apagar             |

## Postman
Importe `Baozi-Store.postman_collection.json`.
Ordem para os prints: Criar Cliente > Criar Produto > Criar Pedido > Listar > Consultar por ID.
