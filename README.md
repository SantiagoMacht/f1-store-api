# 🏎️ F1 Store API

[![CI](https://github.com/SantiagoMacht/f1-store-api/actions/workflows/ci.yml/badge.svg)](https://github.com/SantiagoMacht/f1-store-api/actions/workflows/ci.yml)

**API REST** en PHP para gestionar los **productos** y **categorías** de la tienda [F1 Store](https://github.com/SantiagoMacht/f1-store). Permite listar, consultar, crear, modificar y eliminar recursos, con **ordenamiento por cualquier campo** y respuestas en JSON con los códigos HTTP correspondientes.

## 🛠️ Tecnologías y conceptos

| | |
|---|---|
| Lenguaje | PHP 8 + PDO |
| Base de datos | MySQL / MariaDB |
| Arquitectura | MVC adaptado a API (Modelos, Controladores, `ApiView` que serializa a JSON) |
| Ruteo | Router propio con soporte de **verbos HTTP** (`GET`, `POST`, `PUT`, `DELETE`) y parámetros (`:ID`) |
| Buenas prácticas | Códigos de estado (`200`, `201`, `400`, `404`), validación de parámetros de ordenamiento contra una lista blanca, consultas preparadas |

## 🚀 Instalación local

1. Tener [XAMPP](https://www.apachefriends.org/) (Apache + PHP + MySQL) con **mod_rewrite** habilitado.
2. Clonar dentro de `htdocs`:
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/SantiagoMacht/f1-store-api.git
   ```
3. En http://localhost/phpmyadmin crear la base `formula1` e importar [`database/formula1.sql`](database/formula1.sql).
   *(Si la base existe pero está vacía, las tablas se crean solas en la primera petición.)*
4. Ajustar usuario/contraseña de MySQL en [`database/config.php`](database/config.php) si hace falta.
5. Probar: http://localhost/f1-store-api/api/productos

**URL base:** `http://localhost/f1-store-api/api`

## 📚 Endpoints

### Productos

| Método | Endpoint | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/productos` | Lista todos los productos | `200` |
| `GET` | `/productos?sort={campo}&order={asc\|desc}` | Lista ordenada | `200`, `400` |
| `GET` | `/productos/:ID` | Obtiene un producto | `200`, `404` |
| `POST` | `/productos` | Crea un producto | `201`, `400` |
| `PUT` | `/productos/:ID` | Modifica un producto | `200`, `404` |
| `DELETE` | `/productos/:ID` | Elimina un producto | `200`, `404` |

Campos válidos para `sort`: `product_id`, `name`, `price`, `stock`, `CategoryId`.

**Body para `POST` / `PUT`:**
```json
{
  "name": "Gorra Ferrari 2023",
  "price": 29.99,
  "stock": 100,
  "CategoryId": 1
}
```

### Categorías

| Método | Endpoint | Descripción | Respuestas |
|---|---|---|---|
| `GET` | `/categorias` | Lista todas las categorías | `200` |
| `GET` | `/categorias?sort={campo}&order={asc\|desc}` | Lista ordenada | `200`, `400` |
| `GET` | `/categorias/:ID` | Obtiene una categoría | `200`, `404` |
| `POST` | `/categorias` | Crea una categoría | `201`, `400` |
| `PUT` | `/categorias/:ID` | Modifica una categoría | `200`, `400`, `404` |
| `DELETE` | `/categorias/:ID` | Elimina una categoría | `200`, `404` |

Campos válidos para `sort`: `CategoryId`, `type`.

**Body para `POST` / `PUT`:**
```json
{ "type": "Camperas" }
```

## 🧪 Ejemplos con cURL

```bash
# Productos ordenados por precio, de mayor a menor
curl "http://localhost/f1-store-api/api/productos?sort=price&order=desc"

# Un producto puntual
curl http://localhost/f1-store-api/api/productos/3

# Crear un producto
curl -X POST http://localhost/f1-store-api/api/productos \
  -H "Content-Type: application/json" \
  -d '{"name":"Buzo McLaren","price":59.99,"stock":20,"CategoryId":3}'

# Modificar una categoría
curl -X PUT http://localhost/f1-store-api/api/categorias/2 \
  -H "Content-Type: application/json" \
  -d '{"type":"Remeras oficiales"}'

# Eliminar un producto
curl -X DELETE http://localhost/f1-store-api/api/productos/3
```

También se puede probar con [Postman](https://www.postman.com/) o la extensión *Thunder Client* de VS Code.

## 📁 Estructura

```
f1-store-api/
├── router.php                 # Define las rutas (recurso + verbo HTTP -> controlador)
├── .htaccess                  # Redirige /api/* a router.php
├── libs/router.php            # Implementación del router
├── app/
│   ├── controllers/           # ApiController (base), ProductApiController, CategoryApiController
│   ├── models/                # Acceso a datos con PDO
│   └── views/ApiView.php      # Respuesta JSON + código de estado HTTP
└── database/                  # config.php y script SQL
```

## 🗺️ Próximas mejoras

- [ ] Autenticación con **JWT** para proteger `POST`, `PUT` y `DELETE`.
- [ ] Paginación (`?page=1&limit=10`) y filtros (`?CategoryId=2`).
- [ ] Validar el body completo en `PUT` y devolver el recurso creado/modificado.
- [ ] Colección de Postman exportada en el repo.

## 👥 Autores

Proyecto grupal de la materia **Web 2** — Tecnicatura Universitaria en Desarrollo de Aplicaciones Informáticas (TUDAI), 2023.

- Santiago Macht
- Juan Cruz Olaechea

**Uso de marcas:** Fórmula 1, F1 y los nombres y logos de los equipos pertenecen a sus respectivos dueños. Se usan **solo con fines educativos**, en el marco de un trabajo práctico universitario y sin fines comerciales.
