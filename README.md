# Puesto de Chance API

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![Jest](https://img.shields.io/badge/Tests-22%20passed-C21325?logo=jest&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-6BA539?logo=openapiinitiative&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Activo-success)

API REST para la operación de un puesto de lotería: venta de chance y Baloto,
consulta y anulación de tiquetes, registro de resultados, liquidación y pago
de premios, y cierre diario de caja por vendedor.

El proyecto está construido con **Node.js + Express 4**, autenticación con
**JWT**, contraseñas con **bcrypt** y persistencia **en memoria** para facilitar
el desarrollo y las pruebas. La API se documenta con **OpenAPI 3** y se explora
mediante **Swagger UI**.

---

## Tabla de contenido

- [Características](#características)
- [Stack tecnológico](#stack-tecnológico)
- [Arquitectura](#arquitectura)
- [Estructura de directorios](#estructura-de-directorios)
- [Prerrequisitos](#prerrequisitos)
- [Instalación y ejecución local](#instalación-y-ejecución-local)
- [Variables de entorno](#variables-de-entorno)
- [Documentación interactiva de la API](#documentación-interactiva-de-la-api)
- [Autenticación y roles](#autenticación-y-roles)
- [Endpoints principales](#endpoints-principales)
- [Reglas de negocio](#reglas-de-negocio)
- [Pruebas](#pruebas)
- [Trazabilidad de requisitos](#trazabilidad-de-requisitos)
- [Análisis de caso real](#análisis-de-caso-real)
- [Convención de commits](#convención-de-commits)
- [Licencia y uso](#licencia-y-uso)

---

## Características

- Autenticación con JWT y control de acceso por roles (`ADMIN`, `VENDEDOR`).
- Venta de tiquetes de chance con validación de número, modalidad y valor.
- Venta de tiquetes de Baloto con jugadas manuales o generadas aleatoriamente.
- Cierre automático de ventas antes de la fecha del sorteo.
- Anulación auditada con ventana de tiempo y validación de propiedad.
- Registro de resultados y liquidación automática de premios.
- Pago de premios con control de caducidad.
- Resumen diario de caja y cierre con clasificación de diferencias.
- Documentación OpenAPI 3 servida junto con la aplicación.
- Pruebas de integración y unitarias con Jest y Supertest.

---

## Stack tecnológico

| Componente | Tecnología |
| --- | --- |
| Runtime | Node.js >= 18 (probado con Node.js 24) |
| Framework HTTP | Express 4 |
| Autenticación | JSON Web Tokens (`jsonwebtoken`) |
| Hash de contraseñas | `bcryptjs` |
| Configuración | `dotenv` |
| Logs HTTP | `morgan` |
| Documentación | OpenAPI 3.0.3 + Swagger UI (`swagger-jsdoc`, `swagger-ui-express`) |
| Pruebas | Jest + Supertest |
| Persistencia | En memoria (`src/data/store.js`) |

> **Importante:** no hay base de datos externa. Los datos viven en memoria y se
> reinician al detener el proceso. El proyecto está pensado para desarrollo,
> pruebas y demostración; para producción se requiere una capa de persistencia.

---

## Arquitectura

La aplicación sigue una separación por capas: las rutas declaran los endpoints,
los middlewares resuelven autenticación y autorización, los controladores
adaptan HTTP y los servicios concentran las reglas de negocio.

```text
Cliente HTTP / Swagger UI
           │
           ▼
    Express (src/app.js)
    ├── /health
    ├── /api-docs
    └── /api/v1 ──► routes/index.js
                        │
                        ▼
              middlewares (auth, roles, errores)
                        │
                        ▼
                  controllers
                        │
                        ▼
                    services
                        │
                        ▼
              data/store (en memoria)
```

- **Rutas:** `src/routes/index.js` y anotaciones OpenAPI.
- **Middlewares:** autenticación JWT, autorización por rol y manejo central de errores.
- **Controladores:** traducen la request HTTP a llamadas de servicio.
- **Servicios:** validaciones y reglas del negocio (chance, Baloto, tiquetes, caja).
- **Utilidades:** `AppError` para errores con código HTTP y helpers de fechas.

---

## Estructura de directorios

```text
documentacionApi/
├── src/
│   ├── app.js                  # Configuración de Express y Swagger UI
│   ├── server.js               # Arranque del servidor
│   ├── config/
│   │   └── index.js            # Lectura y valores por defecto de variables de entorno
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── cajaController.js
│   │   ├── sorteoController.js
│   │   └── ticketController.js
│   ├── data/
│   │   └── store.js            # Almacenamiento en memoria y datos semilla
│   ├── docs/
│   │   └── openapi.js          # Definición OpenAPI y esquemas compartidos
│   ├── middlewares/
│   │   ├── auth.js             # JWT y autorización por rol
│   │   └── errorHandler.js     # 404 y manejo central de errores
│   ├── routes/
│   │   └── index.js            # Endpoints /api/v1 y anotaciones @openapi
│   ├── services/
│   │   ├── authService.js
│   │   ├── balotoService.js
│   │   ├── cajaService.js
│   │   ├── chanceService.js
│   │   ├── sorteoService.js
│   │   └── ticketService.js
│   └── utils/
│       ├── AppError.js
│       └── fechas.js
├── tests/
│   ├── auth.test.js
│   ├── baloto.test.js
│   ├── caja.test.js
│   ├── chance.test.js
│   ├── helpers.js
│   └── tickets.test.js
├── .env.example
├── .gitignore
├── ANALISIS_CASO_CALIDAD.md
├── package.json
├── README.md
└── RTM.md
```

---

## Prerrequisitos

- **Node.js >= 18** (recomendado 20 o 24 LTS).
- **npm >= 9**.
- No se requiere base de datos ni servicios externos.
- Opcional: `curl` o Postman para probar la API manualmente.

Verifica las versiones instaladas:

```bash
node --version
npm --version
```

---

## Instalación y ejecución local

1. Clona el repositorio y entra a la carpeta del proyecto:

   ```bash
   git clone https://github.com/crgonzalez3212/documentacionApi.git
   cd documentacionApi
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Crea el archivo de variables de entorno a partir de la plantilla:

   ```bash
   cp .env.example .env
   ```

   Ajusta al menos `JWT_SECRET` si vas a compartir el entorno.

4. Inicia el servidor en modo desarrollo (reinicio automático con nodemon):

   ```bash
   npm run dev
   ```

   O en modo normal:

   ```bash
   npm start
   ```

5. Verifica que el servicio esté en línea:

   ```bash
   curl http://localhost:3000/health
   ```

   Respuesta esperada:

   ```json
   { "estado": "ok", "hora": "2026-11-30T15:00:00.000Z" }
   ```

6. Abre la documentación interactiva:

   **<http://localhost:3000/api-docs>**

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm start` | Inicia el servidor con Node.js. |
| `npm run dev` | Inicia el servidor con recarga automática. |
| `npm test` | Ejecuta la suite de pruebas con Jest. |

---

## Variables de entorno

Todas las variables son opcionales en desarrollo porque `src/config/index.js`
define valores por defecto. En producción, `JWT_SECRET` es obligatorio.

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `NODE_ENV` | Entorno de ejecución (`development`, `test`, `production`). En `test` se silencia el log HTTP. | `development` |
| `PORT` | Puerto HTTP del servidor. | `3000` |
| `JWT_SECRET` | Secreto para firmar los JWT. Debe ser largo y aleatorio. | `cambiar-este-secreto` |
| `JWT_EXPIRES_IN` | Vigencia del token (`15m`, `8h`, `7d`, etc.). | `8h` |
| `ZONA_HORARIA` | Zona IANA para agrupar ventas y cierres por fecha local. | `America/Bogota` |
| `MINUTOS_ANULACION` | Minutos tras la venta en que el vendedor puede anular. | `10` |
| `MINUTOS_CIERRE_VENTAS` | Minutos antes del sorteo en que se cierran las ventas. | `15` |
| `APUESTA_MIN_CHANCE` | Valor mínimo de una apuesta de chance. | `500` |
| `APUESTA_MAX_CHANCE` | Valor máximo de una apuesta de chance. | `50000` |
| `VALOR_BALOTO` | Valor unitario de cada jugada de Baloto. | `5700` |
| `DIAS_CADUCIDAD_PREMIO` | Días para reclamar un premio desde el sorteo. | `365` |

La plantilla completa y comentada está en [`.env.example`](./.env.example).

---

## Documentación interactiva de la API

Con el servidor en ejecución:

| Recurso | URL |
| --- | --- |
| Swagger UI | <http://localhost:3000/api-docs> |
| Especificación OpenAPI JSON | <http://localhost:3000/api-docs.json> |

Para probar endpoints protegidos desde Swagger UI:

1. Ejecuta `POST /api/v1/auth/login` con un usuario válido.
2. Copia el valor de `token` de la respuesta.
3. Pulsa **Authorize** y pega el token (sin la palabra `Bearer`).
4. Ejecuta cualquier endpoint protegido.

La especificación se genera desde las anotaciones `@openapi` de
`src/routes/index.js` y los esquemas de `src/docs/openapi.js`.

---

## Autenticación y roles

Todos los endpoints de `/api/v1`, excepto el login, requieren el encabezado:

```http
Authorization: Bearer <token>
```

| Rol | Alcance |
| --- | --- |
| `ADMIN` | Consulta todos los tiquetes, crea sorteos, registra resultados y consulta la caja de cualquier vendedor. No vende tiquetes ni cierra caja. |
| `VENDEDOR` | Vende tiquetes, anula los propios, paga premios, consulta sus tiquetes y cierra su caja. |

### Credenciales de demostración

| Usuario | Contraseña | Rol |
| --- | --- | --- |
| `admin` | `admin123` | `ADMIN` |
| `vendedor1` | `vende123` | `VENDEDOR` |
| `vendedor2` | `vende456` | `VENDEDOR` |

> Estas credenciales provienen de los datos semilla de `src/data/store.js`.
> **No deben usarse en producción.** Deben reemplazarse por un mecanismo de
> aprovisionamiento seguro de usuarios.

Ejemplo de login:

```bash
curl -s -X POST http://localhost:3000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"usuario":"vendedor1","password":"vende123"}'
```

---

## Endpoints principales

| Método | Ruta | Acceso | Descripción |
| --- | --- | --- | --- |
| `GET` | `/health` | Público | Estado del servicio. |
| `POST` | `/api/v1/auth/login` | Público | Autenticación y emisión de JWT. |
| `GET` | `/api/v1/auth/perfil` | Autenticado | Perfil del usuario del token. |
| `GET` | `/api/v1/sorteos` | Autenticado | Lista sorteos con filtros `tipo` y `estado`. |
| `GET` | `/api/v1/sorteos/{id}` | Autenticado | Consulta un sorteo. |
| `POST` | `/api/v1/sorteos` | `ADMIN` | Crea un sorteo futuro. |
| `POST` | `/api/v1/sorteos/{id}/resultado` | `ADMIN` | Registra el resultado y liquida tiquetes. |
| `POST` | `/api/v1/tickets/chance` | `VENDEDOR` | Vende un tiquete de chance (1 a 5 apuestas). |
| `POST` | `/api/v1/tickets/baloto` | `VENDEDOR` | Vende un tiquete de Baloto (1 a 10 jugadas). |
| `GET` | `/api/v1/tickets` | Autenticado | Lista tiquetes según el rol. |
| `GET` | `/api/v1/tickets/{codigo}` | Autenticado | Consulta un tiquete y su sorteo. |
| `POST` | `/api/v1/tickets/{codigo}/anular` | Autenticado | Anula un tiquete con motivo. |
| `POST` | `/api/v1/tickets/{codigo}/pagar` | `VENDEDOR` | Paga el premio de un tiquete. |
| `GET` | `/api/v1/caja/resumen` | Autenticado | Resumen diario de caja. |
| `POST` | `/api/v1/caja/cierre` | `VENDEDOR` | Cierra la caja del día. |

Los detalles de request, response y códigos de estado están en Swagger UI.

---

## Reglas de negocio

| Regla | Valor / comportamiento |
| --- | --- |
| Apuestas por tiquete de chance | Entre 1 y 5. |
| Número de chance | Entre 1 y 4 dígitos. |
| Modalidad `COMBINADO` | Solo para 3 o 4 cifras y números con cifras no todas iguales. |
| Valor de apuesta de chance | Entre `APUESTA_MIN_CHANCE` y `APUESTA_MAX_CHANCE`, múltiplo de 100. |
| Jugadas por tiquete de Baloto | Entre 1 y 10. |
| Números de Baloto | 5 números únicos entre 1 y 43, más superbalota entre 1 y 16. |
| Cierre de ventas | `MINUTOS_CIERRE_VENTAS` minutos antes de la fecha del sorteo. |
| Anulación por vendedor | Solo sus tiquetes, dentro de `MINUTOS_ANULACION` minutos y con motivo. |
| Anulación de sorteo jugado | Bloqueada. |
| Caducidad de premio | `DIAS_CADUCIDAD_PREMIO` días desde que se jugó el sorteo. |
| Cierre de caja | Una vez por fecha; estado `CUADRADA`, `SOBRANTE` o `FALTANTE`. |

---

## Pruebas

La suite usa Jest con Supertest y reinicia el almacenamiento antes de cada
caso. Ejecuta:

```bash
npm test
```

Cobertura funcional actual (5 suites, 22 casos):

- `tests/auth.test.js`: login exitoso, credenciales inválidas y ruta protegida.
- `tests/tickets.test.js`: venta, sorteo cerrado, rol incorrecto, anulación, pago, caducidad de premio y aislamiento de tiquetes por vendedor.
- `tests/caja.test.js`: resumen diario, cierre con faltante y creación de sorteo.
- `tests/chance.test.js`: premios directos, últimas cifras, combinado y validaciones.
- `tests/baloto.test.js`: jugada aleatoria, números repetidos y tabla de premios.

---

## Trazabilidad de requisitos

Cada función crítica documentada incluye una etiqueta `@traceability REQ-HU-XXX`.
La correspondencia entre historias de usuario, módulos, casos de prueba y estado
de QA está en la **[Matriz de Trazabilidad de Requisitos (RTM)](./RTM.md)**.

---

## Análisis de caso real

Se documenta el incidente de **Knight Capital Group (2012)** como evidencia de
aprendizaje sobre fallas de documentación, control de cambios y trazabilidad:

- **[ANALISIS_CASO_CALIDAD.md](./ANALISIS_CASO_CALIDAD.md)** — contexto,
  impacto operativo y económico, causa raíz y plan de mejora de QA.

---

## Convención de commits

El repositorio usa **Conventional Commits** en inglés y cuerpos con las secciones
`What`, `For` e `Impact`:

```text
<tipo>(<alcance>): <resumen en imperativo>

What: cambio realizado.
For: motivo o necesidad que atiende.
Impact: efecto en runtime, API o documentación.
```

Tipos habituales: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`.

---

## Licencia y uso

Proyecto privado (`"private": true`). No se distribuye bajo una licencia de
código abierto. Su uso está limitado al contexto académico o interno para el
que fue desarrollado.
