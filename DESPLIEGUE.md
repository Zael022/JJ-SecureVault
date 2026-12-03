# Guía de despliegue: Supabase + Render + Vercel

Esta rama (`plantilla`) tiene el código **sin conectar a ningún servicio**. Seguí los pasos en orden para publicar tu propia copia. Todo funciona con los planes gratuitos.

Arquitectura final:

```
Navegador → Vercel (frontend React + cabeceras de seguridad)
               └─ /api/* y /health → Render (API Express) → Supabase (PostgreSQL por TLS)
```

El navegador solo habla con el dominio de Vercel; Vercel reenvía las llamadas a Render. Así la cookie de sesión es de primer origen y funciona con `SameSite=Lax`.

---

## 0. Antes de empezar

1. Descargá esta rama:
   ```powershell
   git clone -b plantilla https://github.com/<usuario-original>/JJ-SecureVault.git
   ```
   o desde GitHub: cambiar a la rama `plantilla` → **Code → Download ZIP**.
2. Subila a **tu propio repositorio** de GitHub (Render y Vercel despliegan desde ahí):
   ```powershell
   cd JJ-SecureVault
   git remote set-url origin https://github.com/<tu-usuario>/<tu-repo>.git
   git push -u origin plantilla:main
   ```
3. Tené a mano un gestor de contraseñas o una nota privada: vas a guardar 2 secretos (contraseña de la base y llave de cifrado). **Nunca** los subas al repositorio ni los pegues en chats.

---

## 1. Supabase (base de datos)

1. Entrá a https://supabase.com e iniciá sesión con GitHub.
2. **New project**:
   - Plan: **Free**.
   - Project name: el que quieras.
   - **Database password**: clic en *Generate a password* → **copiala y guardala**.
   - Region: **East US (North Virginia)** (la más cercana a Render Virginia).
   - Desmarcá **Enable Data API** (la app no la usa; así se expone menos).
   - **Create new project** y esperá a que diga *Healthy* (1–2 min).
3. Botón **Connect** → pestaña **Direct** → método **Session pooler** (no "Direct connection", que es IPv6 y Render no la alcanza). Anotá:
   - **Host**: algo como `aws-1-us-east-1.pooler.supabase.com`
   - **Port**: `5432`
   - **Database**: `postgres`
   - **User**: `postgres.<ref-de-tu-proyecto>`

No hace falta crear tablas: las migraciones las crean solas en el build de Render.

---

## 2. Llave de cifrado

En PowerShell (cualquier carpeta):

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

Copiá la línea completa (44 caracteres, **termina en `=`**) y guardala.

⚠️ Esta llave cifra nombres, correos, notas, teléfonos y sesiones. Si se pierde o se cambia después de tener usuarios, **nadie podrá iniciar sesión ni leer sus datos**.

---

## 3. Render (API)

1. Entrá a https://dashboard.render.com e iniciá sesión con GitHub.
2. **New → Web Service** → **GitHub** → autorizá Render y elegí tu repositorio.
3. Configuración:

   | Campo | Valor |
   |---|---|
   | Name | por ejemplo `mi-securevault-api` (define tu URL `https://<name>.onrender.com`) |
   | Language | Node |
   | Branch | `main` |
   | Region | **Virginia (US East)** |
   | Root Directory | `backend` |
   | Build Command | `npm ci --include=dev && npm run migrate` |
   | Start Command | `npm start` |
   | Instance Type | **Free ($0/month)** ⚠️ Render suele preseleccionar el de $7: cambialo |

   > `--include=dev` es necesario: con `NODE_ENV=production` npm omitiría `sequelize-cli`, que corre las migraciones.

4. **Environment Variables** (podés usar *Add from .env* y pegar el bloque, cambiando los valores marcados):

   ```
   NODE_ENV=production
   TRUST_PROXY=2
   APP_URL=https://<tu-proyecto>.vercel.app
   FRONTEND_ORIGIN=https://<tu-proyecto>.vercel.app
   DB_HOST=<host del Session pooler>
   DB_PORT=5432
   DB_NAME=postgres
   DB_USER=postgres.<ref-de-tu-proyecto>
   DB_SSL=true
   KEY_VERSION=1
   ```

   Después agregá a mano (no los pegues en ningún otro lado):
   - `SESSION_SECRET` → botón **Generate** de Render.
   - `ENCRYPTION_KEY_BASE64` → la llave del paso 2.
   - `DB_PASSWORD` → la contraseña de Supabase.

   Si todavía no sabés tu URL de Vercel, poné cualquier valor y corregilo en el paso 5.

5. **Advanced**:
   - Health Check Path: `/health`
   - Auto-Deploy: **After CI Checks Pass** (solo despliega si pasa el CI de GitHub Actions).
6. **Deploy web service**. En los logs tenés que ver:
   ```
   == 202611250001-initial: migrated
   == 202611250002-encrypt-pii: migrated
   {"level":"info","event":"server_started"}
   ==> Your service is live 🎉
   ```
7. Probá `https://<name>.onrender.com/health` → `{"ok":true,"data":{"status":"ok"}}`.

---

## 4. Conectar el frontend con tu API

Editá `frontend/vercel.json` y reemplazá **las dos** apariciones de `REEMPLAZAR-CON-TU-API.onrender.com` por tu dominio de Render (sin `https://` duplicado):

```json
{ "source": "/api/:path*", "destination": "https://mi-securevault-api.onrender.com/api/:path*" },
{ "source": "/health", "destination": "https://mi-securevault-api.onrender.com/health" },
```

Hacé commit y push a `main`.

---

## 5. Vercel (frontend)

1. Entrá a https://vercel.com e iniciá sesión con GitHub.
2. **Add New → Project** → importá tu repositorio.
3. **Root Directory: `frontend`** (clic en *Edit* y elegí la carpeta). Framework: Vite (se detecta solo).
4. **Deploy**. Un build correcto tarda ~10–20 s; si tarda 2 s, el Root Directory quedó mal.
5. Copiá tu URL (`https://<tu-proyecto>.vercel.app`) y, si difiere de lo que pusiste en Render, actualizá `APP_URL` y `FRONTEND_ORIGIN` en Render → **Environment** → *Save, rebuild and deploy*.

---

## 6. Comprobar que todo funciona

1. Abrí `https://<tu-proyecto>.vercel.app/health` → debe responder `{"ok":true...}` (pasa por Vercel → Render).
2. Registrate, iniciá sesión y creá una nota.
3. En Supabase → **Table Editor** → `users` y `notes`: nombre, correo, título y contenido deben verse como `v1:…` (cifrados) y la contraseña como `$2b$12$…`.

---

## 7. Crear el administrador

Desde tu PC, en la carpeta `backend`:

1. Creá `backend/.env` (está en `.gitignore`, no se sube) con los mismos valores `DB_*`, `DB_SSL=true` y la **misma** `ENCRYPTION_KEY_BASE64` que en Render.
2. Ejecutá:
   ```powershell
   npm install
   npm run admin
   ```
3. Al terminar, borrá o vaciá ese `.env`.

---

## Problemas comunes

| Síntoma | Causa y solución |
|---|---|
| Render: `connect ENETUNREACH` / timeout a la base | Usaste "Direct connection". Usá el host del **Session pooler**. |
| Render: `sequelize-cli: not found` en el build | Falta `--include=dev` en el Build Command. |
| Error al cifrar / `ENCRYPTION_KEY_BASE64 debe representar exactamente 32 bytes` | La llave no es la del comando del paso 2 o se cortó al copiarla. |
| La app carga pero el login falla con error de red | `frontend/vercel.json` todavía dice `REEMPLAZAR-CON-TU-API`, o Render está dormido (esperá ~50 s). |
| La primera petición tarda ~50 s | Normal en el plan Free de Render: se duerme por inactividad. Abrí `/health` antes de mostrarlo. |
| Supabase pausó el proyecto | El plan Free pausa tras 7 días sin actividad. Reanudalo desde el panel. |
| Recuperar contraseña no envía correo | Render Free bloquea SMTP. El token se genera pero no se envía (limitación documentada en el README). |
