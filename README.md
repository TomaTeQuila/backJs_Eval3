# Backend 1 — User Service

API REST en Node.js para gestión de usuarios. Puerto 8081, base de datos MySQL.

Al arrancar crea la tabla `users` automáticamente y agrega un usuario por defecto: `admin` / `admin123`.

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/users/register` | Registrar usuario nuevo |
| GET | `/api/users` | Listar todos los usuarios |
| GET | `/api/users/:id` | Obtener usuario por ID |
| GET | `/api/users/username/:username` | Obtener usuario por username |
| DELETE | `/api/users/:id` | Eliminar usuario |

El registro espera `username`, `email` y `password` (mínimo 6 caracteres).

## Variables de entorno

Crea un `.env` en la raíz:

```
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=tu_password
DB_NAME=users_db
PORT=8081
```

## Correr local

```bash
npm install
npm start
```

## Docker

```bash
docker build -t backjs-eval3 .
docker run -p 8081:8081 --env-file .env backjs-eval3
```

## CI/CD

Cada push a `main` construye la imagen, la sube a ECR y fuerza un nuevo deploy en ECS via `.github/workflows/deploy.yml`.

Secrets necesarios en el repositorio de GitHub:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SESSION_TOKEN
AWS_REGION
ECR_REPOSITORY_BACKJS
ECS_CLUSTER
ECS_SERVICE_BACKJS
```
