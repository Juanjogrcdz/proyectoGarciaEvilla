# 🍽️ Plazoleta de Comidas · Backend

API REST para gestionar una plazoleta de comidas: varios restaurantes, cada uno con su menú, y clientes que hacen pedidos. Desarrollada con **Java 17**, **Spring Boot** y **arquitectura hexagonal**.

## ✨ Qué puede hacer

| Rol | Funcionalidades |
| --- | --- |
| **Administrador** | Crea restaurantes y cuentas de propietarios |
| **Propietario** | Gestiona el menú de su restaurante, crea empleados y consulta la eficiencia de su cocina |
| **Empleado** | Ve los pedidos de su restaurante, los toma, los marca listos (se avisa al cliente con un PIN) y los entrega |
| **Cliente** | Se registra, ve restaurantes y menús, hace y cancela pedidos y consulta su trazabilidad |

**Ciclo de un pedido:** `PENDIENTE → EN_PREPARACION → LISTO → ENTREGADO` (`CANCELADO` solo desde `PENDIENTE`).

## 🛠️ Tecnologías

- Java 17 · Spring Boot 3.5
- Spring Security + JWT
- Spring Data JPA · H2 (desarrollo)
- MapStruct · Bean Validation
- springdoc-openapi (Swagger UI)
- JUnit 5 · Mockito
- Maven

## 🚀 Cómo ejecutarlo

**Requisitos:** JDK 17 o superior (Maven viene incluido con el wrapper).

```bash
git clone <URL-DEL-REPOSITORIO>
cd <carpeta-del-proyecto>
./mvnw spring-boot:run        # en Windows: mvnw.cmd spring-boot:run
```

Cuando veas `Started PlazoletaApplication`, la app está lista en el puerto **8080**.

| Recurso | Dirección |
| --- | --- |
| Swagger UI (probar la API) | http://localhost:8080/swagger-ui.html |
| Consola de la base H2 | http://localhost:8080/h2-console |

Datos de la consola H2: JDBC URL `jdbc:h2:mem:plazoleta`, usuario `sa`, sin clave.

**Administrador inicial:** `admin@plazoleta.com` / `Admin123*`

> ⚠️ La base de datos vive en memoria: al apagar la app se borran los datos (el administrador y los roles se vuelven a crear en cada arranque).

## 🔐 Cómo probar la API en Swagger

1. Abre `POST /auth/login`, pulsa **Try it out** y envía `{ "email": "admin@plazoleta.com", "password": "Admin123*" }`.
2. Copia el valor del `token` (sin comillas).
3. Pulsa **Authorize**, pega el token y confirma. **No escribas la palabra `Bearer`.**
4. Ya puedes ejecutar los endpoints protegidos. El token dura 1 hora.

💡 Usa una pestaña del navegador por usuario para alternar entre roles sin cerrar sesión.

📲 En desarrollo, el SMS con el PIN de entrega no se envía: aparece en la terminal de la app, en una línea que empieza por `[SMS SIMULADO]`.

## 📡 Endpoints

| HU | Método y ruta | Quién |
| --- | --- | --- |
| 1 | `POST /users/owner` | Administrador |
| 2 | `POST /restaurants` | Administrador |
| 3 | `POST /dishes` | Propietario |
| 4 | `PUT /dishes/{id}` | Propietario |
| 5 | `POST /auth/login` | Público |
| 6 | `POST /users/employee` | Propietario |
| 7 | `PATCH /dishes/{id}/status` | Propietario |
| 8 | `POST /users/client` | Público |
| 9 | `GET /restaurants?page=0&size=10` | Cliente |
| 10 | `GET /dishes?restaurantId=1&category=...` | Cliente |
| 11 | `POST /orders` | Cliente |
| 12 | `GET /orders?status=PENDIENTE` | Empleado |
| 13 | `PATCH /orders/{id}/assign` | Empleado |
| 14 | `PATCH /orders/{id}/ready` | Empleado |
| 15 | `PATCH /orders/{id}/deliver` | Empleado |
| 16 | `PATCH /orders/{id}/cancel` | Cliente |
| 17 | `GET /orders/{id}/trace` | Cliente |
| 18 | `GET /restaurants/{id}/efficiency` | Propietario |

## 🏗️ Arquitectura

Arquitectura hexagonal (puertos y adaptadores): **las dependencias apuntan hacia adentro** y el dominio no conoce Spring, JPA ni JWT.

```
src/main/java/com/plazoleta/
├── domain/           # Modelo, puertos (api y spi), excepciones. Java puro
├── application/      # Casos de uso: aquí viven las reglas de negocio
└── infrastructure/   # Controllers, DTOs, mappers, adaptadores JPA, seguridad, configuración
```

- **Puertos:** interfaces que define el dominio (guardar, buscar, cifrar, notificar...).
- **Adaptadores:** las implementaciones en infraestructura (JPA, BCrypt, SMS simulado...).
- **Seguridad:** JWT con cuatro roles; `@PreAuthorize` controla el rol y los casos de uso validan que el recurso sea del usuario.

## 📚 Documentación

- Documentación completa del proyecto (`Documentacion_Plazoleta_HU1-HU18.docx`)
- Manual de usuario (`Manual_de_Usuario_Plazoleta.docx`)
- Script de base de datos (`plazoleta_base_de_datos.sql`)

## 🗺️ Estado y próximos pasos

- [x] Las 18 historias de usuario implementadas
- [ ] Pruebas unitarias de los casos de uso (en progreso)
- [ ] Migrar de H2 a MySQL o PostgreSQL
- [ ] Trazabilidad en una base no relacional (MongoDB o DynamoDB)
- [ ] SMS real con un proveedor (Twilio, SNS o WhatsApp)
- [ ] Separar el sistema en microservicios

## 👤 Autor

[Juan José García, Juan Pablo Evilla] · [juanjogrcdz, j-pec17]
