# Guia de despliegue en Railway (Flask + PostgreSQL)

Esta guia esta pensada para este proyecto (`photo.py`) y para evitar el error 500 por perdida de base de datos.

## 1) Requisitos previos

- Cuenta en Railway: https://railway.app
- Repositorio en GitHub con tu codigo
- Rama actualizada con estos archivos:
  - `photo.py`
  - `requirements.txt`
  - `Procfile`
  - `railway.json`

## 2) Crear proyecto en Railway

1. Entra a Railway Dashboard.
2. Click en **New Project**.
3. Elige **Deploy from GitHub repo**.
4. Selecciona tu repositorio.
5. Railway creara el servicio web automaticamente.

## 3) Agregar PostgreSQL al mismo proyecto

1. Dentro del proyecto, click en **+ New**.
2. Elige **Database** -> **Add PostgreSQL**.
3. Espera a que el servicio Postgres quede en estado activo.

## 4) Conectar variables de entorno (paso clave)

Abre tu servicio web (el que despliega Flask) y ve a **Variables**.

### Variable 1 - SECRET_KEY

- Key: `SECRET_KEY`
- Value: una cadena larga y aleatoria (ejemplo: `cambia_esto_por_una_clave_larga_2026`)

### Variable 2 - DATABASE_URL

- Key: `DATABASE_URL`
- Value: referencia al servicio Postgres de Railway:
  - Si tu base se llama `Postgres`:
    - `${{Postgres.DATABASE_URL}}`
  - Si tiene otro nombre (ej: `db-prod`):
    - `${{db-prod.DATABASE_URL}}`

Importante: no pegues una URL vieja de Render (`dpg-...`), porque eso vuelve a causar error de conexion.

## 5) Build y arranque

Con `Procfile` y `railway.json`, Railway debe usar automaticamente:

- Start command:
  - `gunicorn --bind 0.0.0.0:$PORT --timeout 120 --workers 2 photo:app`
- Healthcheck path:
  - `/health`

No necesitas definir `PORT`; Railway lo inyecta solo.

## 6) Desplegar

1. En el servicio web, click en **Deploy** o **Redeploy**.
2. Revisa logs hasta ver que Gunicorn inicia sin excepciones.
3. Abre la URL publica del servicio.

## 7) Inicializar tablas (primera vez)

Despues del primer deploy exitoso:

1. Abre en navegador:
   - `https://TU_APP.up.railway.app/init_db`
2. Debes ver:
   - `Base de datos inicializada (tablas creadas).`

Si migras desde una version vieja de esquema, ejecuta tambien:

- `https://TU_APP.up.railway.app/migrate_db`

## 8) Checklist rapido

- [ ] Servicio web en estado **Active**
- [ ] Servicio PostgreSQL en estado **Active**
- [ ] `DATABASE_URL` referenciando el Postgres del mismo proyecto
- [ ] `SECRET_KEY` definida
- [ ] `/health` responde 200
- [ ] `/init_db` ejecutado al menos una vez

## 9) Troubleshooting

### Error: `could not translate host name ...`

Causa: `DATABASE_URL` apunta a host inexistente (normalmente URL vieja).
Solucion: vuelve a asignar `DATABASE_URL` desde referencia Railway (`${{...DATABASE_URL}}`) y redeploy.

### Error: `sqlalchemy.exc.OperationalError` al iniciar

- Verifica que el servicio PostgreSQL este activo.
- Verifica que web y DB esten en el mismo proyecto.
- Revisa que no exista typo en nombre de variable.

### El deploy compila pero la home da 500

Tu home consulta base de datos en `/`, asi que cualquier fallo de DB se vera como 500.
Primero corrige `DATABASE_URL`, luego vuelve a desplegar.

## 10) Recomendacion para no perder datos otra vez

- Activa backups (si tu plan lo permite), o
- Programa export periodico (`pg_dump`) hacia almacenamiento externo.
