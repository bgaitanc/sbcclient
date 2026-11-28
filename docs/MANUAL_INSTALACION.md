# Manual de Instalación y Despliegue — `sbcclient` (Frontend SBC)

> **Proyecto**: `sbcclient` — Cliente Web del Sistema Básico de Contabilidad (SBC)
> **Alcance**: Este manual cubre exclusivamente la instalación, configuración, ejecución local, compilación y despliegue del proyecto frontend **`sbcclient`**. La API backend del SBC se considera un servicio externo previamente disponible y accesible por red.

---

## Tabla de Contenidos

1. [Arquitectura y Stack Tecnológico](#1-arquitectura-y-stack-tecnológico)
2. [Requisitos Previos](#2-requisitos-previos)
3. [Estructura del Repositorio y Alias](#3-estructura-del-repositorio-y-alias)
4. [Instalación Local Paso a Paso (Desarrollo)](#4-instalación-local-paso-a-paso-desarrollo)
5. [Configuración de Variables de Entorno](#5-configuración-de-variables-de-entorno)
6. [Scripts Disponibles y Verificación de Calidad](#6-scripts-disponibles-y-verificación-de-calidad)
7. [Compilación y Previsualización de Producción](#7-compilación-y-previsualización-de-producción)
8. [Despliegue en Producción (SPA Estática)](#8-despliegue-en-producción-spa-estática)
9. [Referencia Rápida de Conectividad con la API Externa](#9-referencia-rápida-de-conectividad-con-la-api-externa)
10. [Solución de Problemas Comunes (Troubleshooting)](#10-solución-de-problemas-comunes-troubleshooting)

---

## 1. Arquitectura y Stack Tecnológico

`sbcclient` es una aplicación web **SPA (`Single Page Application`)** configurada sin renderizado en servidor (`ssr: false` en `react-router.config.ts`). Todos los artefactos finales de producción son archivos estáticos HTML, CSS, JavaScript y fuentes tipográficas generados en `build/client/`.

| Capa / Componente          | Tecnología y versión (`package.json`)                                                             |
| :------------------------- | :------------------------------------------------------------------------------------------------ |
| **Gestor de paquetes**     | `pnpm` (`packageManager: "pnpm@10.29.2"`, `"type": "module"`)                                     |
| **Framework UI**           | React `19.2.0` + React DOM `19.2.0`                                                               |
| **Enrutamiento y Bundler** | React Router `7.13.1` (`@react-router/dev`, modo SPA `ssr: false`) + Vite `7.3.1`                 |
| **Lenguaje**               | TypeScript `~5.9.3` (`strict: true`, `erasableSyntaxOnly: true`, `verbatimModuleSyntax: true`)    |
| **Componentes UI**         | Material UI `7.3.9`, `@mui/icons-material` `7.3.9`, `@mui/x-tree-view` `8.27.2`, Emotion `11.14`  |
| **Estilos y Tipografía**   | TailwindCSS `4.2.1` (`@tailwindcss/vite`, CSS Cascade Layers) + `@fontsource/roboto` `5.2.10`     |
| **Estado y Consumo HTTP**  | Redux Toolkit `2.11.2` + React Redux `9.2.0` + RTK Query (`app/redux/api/apiSlice.ts`)            |
| **Formularios**            | Formik `2.4.9` + Yup `1.7.1`                                                                      |
| **Calidad de código**      | ESLint `9.39.1` (`eslint-config-love` `116.0.0`, `typescript-eslint` `8.48.0`) + Prettier `3.8.1` |

### Esquema de ejecución y comunicación

```mermaid
flowchart LR
  subgraph Cliente["Navegador Web del Usuario"]
    SPA["sbcclient SPA<br/>(React 19 + React Router 7 + MUI 7)"]
    Store["Redux Store + RTK Query<br/>(authSlice / notificationSlice)"]
    LS[("localStorage<br/>token, refresh-token,<br/>user, sbc-theme-mode")]
    SPA <--> Store
    Store <--> LS
  end

  subgraph Hosting["Servidor Estático / Dev Server"]
    Static["Vite Dev (:5173) o<br/>Nginx / Apache / IIS<br/>(sirve build/client/)"]
  end

  subgraph Externo["Servicio Externo (Fuera de este proyecto)"]
    API["API REST del SBC<br/>(VITE_API_URL)<br/>JWT Bearer + CORS"]
  end

  Static -->|"Entrega HTML/JS/CSS"| SPA
  Store -->|"HTTP/HTTPS + Bearer JWT"| API
```

---

## 2. Requisitos Previos

### Requisitos de software y red

| Recurso               | Requisito mínimo / recomendado                                                   | Notas                                                                                   |
| :-------------------- | :------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- |
| **Sistema Operativo** | Windows 10/11, Linux o macOS                                                     | Probado en entorno Windows con PowerShell y compatible con shells POSIX (`bash`/`zsh`). |
| **Node.js**           | **`^20.19.0` o `>=22.12.0`** (recomendado: **Node.js 22 LTS**)                   | Restricción exigida por `vite@7.3.1` (`react-router@7.13.1` exige `>=20.0.0`).          |
| **pnpm**              | **`10.29.2`** (fijado en `"packageManager"` de `package.json`)                   | **No use `npm` ni `yarn`** para evitar desincronizar `pnpm-lock.yaml`.                  |
| **Git**               | `2.x` o superior                                                                 | Necesario para clonar el repositorio.                                                   |
| **API SBC externa**   | Servicio HTTP/HTTPS en ejecución con CORS habilitado para el origen del frontend | En desarrollo local el origen predeterminado es `http://localhost:5173`.                |
| **Puertos locales**   | `5173` (desarrollo) y `4173` (previsualización local)                            | Configurables mediante `--port`.                                                        |

### Verificar e instalar prerrequisitos

Compruebe las versiones instaladas antes de iniciar:

```bash
node -v
pnpm -v
git --version
```

Si tiene **Node.js** instalado pero aún no cuenta con **`pnpm@10.29.2`**, puede habilitarlo con **Corepack** (incluido con Node.js):

```bash
corepack enable
corepack prepare pnpm@10.29.2 --activate
pnpm -v
```

Como alternativa sin Corepack:

```bash
npm install -g pnpm@10.29.2
pnpm -v
```

---

## 3. Estructura del Repositorio y Alias

Archivos y directorios clave para la instalación, configuración y despliegue:

```text
sbcclient/
├── app/                         # Código fuente de la aplicación
│   ├── components/              # Layout (AuthLayout, MainLayout), ThemeToggle, ConfirmDialog
│   ├── modules/                 # Módulos funcionales (componentes, hooks y esquemas Yup)
│   ├── redux/                   # Store, RTK Query (apiSlice.ts) y slices (auth, notification)
│   ├── routes/                  # Páginas de nivel de ruta
│   ├── shared/types/            # Contratos TypeScript de los DTOs
│   ├── index.css                # TailwindCSS 4 + CSS Cascade Layers + fuentes Roboto
│   ├── root.tsx                 # Documento raíz, ThemeProvider y Redux Provider
│   ├── routes.ts                # Definición centralizada de rutas React Router 7
│   └── theme.ts                 # Paleta Material 3 (modos light y dark)
├── build/client/                # Salida compilada de producción (ignorada por Git)
├── docs/                        # Documentación del proyecto (manuales, migración, deuda)
├── public/                      # Recursos estáticos públicos (favicon.ico, vite.svg)
├── .env                         # Plantilla versionada de variables de entorno (vacía)
├── .env.local                   # Configuración local real (IGNORADA por Git vía *.local)
├── .gitignore                   # Excluye node_modules, build, .react-router y *.local
├── .prettierrc                  # Reglas de formato Prettier
├── eslint.config.js             # Configuración flat de ESLint
├── package.json                 # Dependencias, scripts y packageManager
├── pnpm-lock.yaml               # Lockfile exacto de dependencias
├── react-router.config.ts       # Configuración SPA (ssr: false)
├── tsconfig.json                # Referencias TypeScript (tsconfig.app.json / tsconfig.node.json)
└── vite.config.ts               # Plugins (reactRouter, tailwindcss) y alias de importación
```

### Alias de importación configurados (`vite.config.ts` y `tsconfig.app.json`)

| Alias        | Ruta destino    |
| :----------- | :-------------- |
| `@/*`        | `app/*`         |
| `@modules/*` | `app/modules/*` |
| `@redux/*`   | `app/redux/*`   |
| `@routes/*`  | `app/routes/*`  |
| `@utils/*`   | `app/utils/*`   |
| `@assets/*`  | `app/assets/*`  |
| `@hooks/*`   | `app/hooks/*`   |
| `@shared/*`  | `app/shared/*`  |

---

## 4. Instalación Local Paso a Paso (Desarrollo)

```mermaid
flowchart TD
  S1["1. Verificar Node.js y pnpm 10.29.2"] --> S2["2. Clonar repositorio sbcclient"]
  S2 --> S3["3. Instalar dependencias<br/>pnpm install"]
  S3 --> S4["4. Crear .env.local<br/>definir VITE_API_URL"]
  S4 --> S5["5. Iniciar servidor dev<br/>pnpm dev"]
  S5 --> S6["6. Abrir http://localhost:5173<br/>y comprobar /login + red"]
```

### Paso 1: Obtener el código fuente

Clone el repositorio y ubíquese en la carpeta raíz del proyecto:

```bash
git clone <URL_DEL_REPOSITORIO_SBCCLIENT>
cd sbcclient
```

### Paso 2: Instalar dependencias

Instale los paquetes exactos definidos en `pnpm-lock.yaml`:

```bash
pnpm install
```

> Para entornos de CI o instalaciones estrictamente reproducibles, utilice:
>
> ```bash
> pnpm install --frozen-lockfile
> ```

### Paso 3: Configurar el archivo `.env.local`

Cree `.env.local` en la raíz del proyecto a partir de la plantilla `.env` y defina la URL base de la API externa del SBC (consulte los detalles en la [Sección 5](#5-configuración-de-variables-de-entorno)).

**En Windows (PowerShell):**

```powershell
Copy-Item .env .env.local
Set-Content -Path .env.local -Value "VITE_API_URL=https://localhost:7001/api"
```

**En Linux / macOS (Bash):**

```bash
cp .env .env.local
echo 'VITE_API_URL=https://localhost:7001/api' > .env.local
```

_(Sustituya `https://localhost:7001/api` por la URL real donde se encuentre publicada su API del SBC.)_

### Paso 4: Iniciar el servidor de desarrollo

```bash
pnpm dev
```

Salida esperada en consola:

```text
  VITE v7.3.1  ready in ~1800 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Si necesita acceder desde otro equipo en la red local:

```bash
pnpm dev --host
```

> **Nota sobre paso de argumentos en `pnpm@10.29.2`**: Pase los flags directamente (`pnpm dev --host`, `pnpm dev --port 5174`, `pnpm preview --port 4174`) **sin** el separador `--`; en `pnpm` v10 agregar `--` reenvía literalmente `"--"` a Vite, provocando que los flags posteriores sean ignorados.

### Paso 5: Verificar la instalación

Ejecute la siguiente lista de comprobación:

1. Abra `http://localhost:5173/` en su navegador; al no haber sesión activa, la aplicación debe redirigir automáticamente a `http://localhost:5173/login`.
2. Verifique que el formulario **Iniciar Sesión** cargue correctamente con estilos de Material UI (modo oscuro por defecto) y sin errores en la consola del navegador (`F12` → **Console**).
3. En la pestaña **Network** (`F12`), intente iniciar sesión con un usuario válido y confirme que la petición `POST` se dirige a `<VITE_API_URL>/auth/login` sin errores de CORS ni URLs malformadas.

---

## 5. Configuración de Variables de Entorno

Vite expone únicamente las variables con prefijo `VITE_` hacia el código del navegador mediante `import.meta.env`.

| Variable       | Obligatoria | Ejemplo                         | Uso en el código                                                                      |
| :------------- | :---------- | :------------------------------ | :------------------------------------------------------------------------------------ |
| `VITE_API_URL` | **Sí**      | `https://api.miempresa.com/api` | `baseUrl` de RTK Query en `app/redux/api/apiSlice.ts` para todas las peticiones HTTP. |

### Reglas importantes de configuración

1. **Formato limpio y prefijo completo (sin barra inclinada final `/`)**: Defina `VITE_API_URL=https://api.miempresa.com/api` (incluyendo el prefijo base real de la API, por ejemplo `/api`, y sin barra final por convención). Aunque `fetchBaseQuery` de RTK Query normaliza una barra final simple al unirla con endpoints que empiezan por `/` (`/auth/login`, `/accounts/tree`, `/journalEntries`), omitir la barra final evita errores por barras múltiples o inconsistencias entre entornos.
2. **Prioridad de archivos `.env` en Vite**:
   - `.env`: plantilla compartida (debe mantenerse vacía: `VITE_API_URL=`).
   - `.env.local`: sobrescribe `.env` en entorno local (ignorado por Git gracias a `*.local`).
   - `.env.production.local`: recomendado para compilar builds de producción locales sin afectar el entorno de desarrollo (también ignorado por Git).
3. **Inyección en tiempo de compilación (build-time)**: En producción, el valor de `VITE_API_URL` queda incrustado dentro del JavaScript generado en `build/client/assets/`. Si cambia la URL de la API para otro ambiente (staging/producción), **debe volver a compilar el proyecto** con el nuevo valor.
4. **Seguridad**: Nunca almacene contraseñas, llaves privadas ni tokens en variables `VITE_*`, ya que son visibles en el código que descarga el navegador. Nunca haga commit de archivos `*.local`.

---

## 6. Scripts Disponibles y Verificación de Calidad

Definidos en `package.json`:

| Comando        | Ejecuta                | Propósito                                                                                                                      |
| :------------- | :--------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| `pnpm dev`     | `vite --port 5173`     | Inicia el servidor de desarrollo con Hot Module Replacement (HMR) en `http://localhost:5173`.                                  |
| `pnpm build`   | `tsc -b && vite build` | Ejecuta verificación estricta de TypeScript (`tsc -b`) y compila los bundles de cliente. **Ver nota crítica en la Sección 7.** |
| `pnpm preview` | `vite preview`         | Sirve localmente la compilación de producción en `http://localhost:4173` (requiere `build/client/index.html`).                 |
| `pnpm lint`    | `eslint .`             | Ejecuta análisis estático ESLint (`eslint-config-love`, `typescript-eslint`, `react-hooks`, `prettier`).                       |
| `pnpm format`  | `prettier --write .`   | Formatea automáticamente los archivos del proyecto según `.prettierrc` (`LF`, comillas simples, sin `;`).                      |

> **Nota sobre `pnpm lint` y pruebas automatizadas**:
>
> - El proyecto actualmente no tiene configurado un framework de pruebas unitarias en `package.json`.
> - El repositorio mantiene errores de lint preexistentes en algunos archivos de `app/` documentados en `docs/TECHNICAL_DEBT.md`; por ello, `pnpm lint` puede reportar incidencias previas aunque la instalación y la compilación funcionen correctamente.

---

## 7. Compilación y Previsualización de Producción

### Nota crítica sobre la generación de `index.html` en React Router 7 (SPA)

El script `pnpm build` (`tsc -b && vite build`) verifica todos los tipos de TypeScript y empaqueta los recursos JS/CSS en `build/client/assets/`, pero **no ejecuta el paso de generación de `build/client/index.html`** propio del modo SPA de `@react-router/dev`.

Para generar un artefacto de producción **completo y desplegable** (con `build/client/index.html`), ejecute:

```bash
# 1. Verificación estricta de tipos TypeScript
pnpm exec tsc -b

# 2. Compilación completa SPA de React Router 7
pnpm exec react-router build
```

Al finalizar `pnpm exec react-router build`, verá en la salida mensajes similares a:

```text
SPA Mode: Generated build\client\index.html
Removing the server build in ...\build\server due to ssr:false
✓ built in ~3s
```

### Estructura generada lista para despliegue

Verifique que la carpeta `build/client/` contenga:

```text
build/client/
├── assets/         # Bundles JS divididos por ruta, CSS compilado y fuentes Roboto (.woff/.woff2)
├── favicon.ico
├── index.html      # Punto de entrada SPA generado por react-router build
└── vite.svg
```

### Previsualizar la compilación de producción localmente

Una vez generado `build/client/index.html`, puede probar la build localmente antes de subirla a un servidor:

```bash
pnpm preview
```

Esto inicia un servidor local en `http://localhost:4173/` (si el puerto estuviera ocupado, use `pnpm preview --port 4174`). Compruebe en el navegador tanto la raíz (`http://localhost:4173/`) como la carga directa de una subruta (`http://localhost:4173/login`).

---

## 8. Despliegue en Producción (SPA Estática)

```mermaid
flowchart LR
  Env["Definir VITE_API_URL<br/>de producción"] --> Install["pnpm install --frozen-lockfile"]
  Install --> Typecheck["pnpm exec tsc -b"]
  Typecheck --> Build["pnpm exec react-router build"]
  Build --> Artifact["Carpeta estática<br/>build/client/"]
  Artifact --> Server["Servidor Web / CDN<br/>(Nginx, Apache, IIS, Docker)<br/>con Fallback a /index.html"]
```

### Requisito indispensable: Fallback SPA (`History API`) y publicación en raíz (`/`)

- **Fallback SPA**: Como `sbcclient` gestiona el enrutamiento en el navegador (`/`, `/accounts`, `/journalEntries`, `/batch`, `/reports`, `/periods`, `/logs`, `/users`, `/login`), el servidor web **debe redirigir internamente a `/index.html`** cualquier solicitud que no corresponda a un archivo físico existente. Sin esta regla, recargar el navegador en `/reports` o entrar por un enlace directo devolverá `404 Not Found`.
- **Publicación en ruta raíz (`/`)**: El `build/client/index.html` generado por defecto utiliza `basename: "/"` y referencias absolutas `/assets/...`. Despliegue la aplicación en la raíz de un dominio o subdominio dedicado (ej. `https://sbc.tudominio.com/`); publicarla bajo un subdirectorio (ej. `/sbc/`) requiere configurar explícitamente `basename` en `react-router.config.ts` y `base` en `vite.config.ts` antes de compilar.

### Opción A: Nginx

Copie el contenido de `build/client/` al directorio del sitio (por ejemplo `/var/www/sbcclient`) y configure el bloque `server`:

```nginx
server {
    listen 80;
    server_name sbc.tudominio.com;

    root /var/www/sbcclient;
    index index.html;

    # Caché larga para assets con hash inmutable
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # Evitar caché agresiva sobre el HTML de entrada
    location = /index.html {
        add_header Cache-Control "no-cache";
    }

    # Fallback obligatorio para rutas SPA de React Router
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Opción B: Apache HTTP Server (`.htaccess`)

Publique el contenido de `build/client/` en `DocumentRoot`, asegúrese de tener habilitado `mod_rewrite` y `AllowOverride All` (o traslade las directivas al bloque `<VirtualHost>`), y coloque un archivo `.htaccess` en la raíz publicada:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

### Opción C: Microsoft IIS (`web.config`)

Si despliega `build/client/` en un sitio de IIS (requiere el módulo **IIS URL Rewrite**), incluya el siguiente `web.config` en la raíz del sitio:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="React Router SPA Fallback" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/index.html" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

### Opción D: Contenedor Docker (Ejemplo de referencia multi-stage)

Este ejemplo compila `sbcclient` y lo sirve con Nginx sin requerir modificaciones en el código fuente.

> **Importante — Crear `.dockerignore` antes de construir**: El repositorio no incluye actualmente `.dockerignore`. Cree uno junto al `Dockerfile` para evitar que `COPY . .` sobrescriba `node_modules/` de Alpine con binarios del sistema anfitrión (Windows/macOS) o filtre un archivo `.env.local` de desarrollo dentro de la imagen:
>
> ```text
> node_modules
> build
> .react-router
> .git
> *.local
> ```

```dockerfile
# Etapa 1: Build SPA
FROM node:22-alpine AS builder
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.29.2 --activate

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .

ARG VITE_API_URL
ENV VITE_API_URL=${VITE_API_URL}

RUN pnpm exec tsc -b && pnpm exec react-router build

# Etapa 2: Servidor estático Nginx
FROM nginx:alpine
COPY --from=builder /app/build/client /usr/share/nginx/html
RUN printf 'server {\n  listen 80;\n  root /usr/share/nginx/html;\n  index index.html;\n  location /assets/ { expires 1y; add_header Cache-Control "public, immutable"; try_files $uri =404; }\n  location = /index.html { add_header Cache-Control "no-cache"; }\n  location / { try_files $uri $uri/ /index.html; }\n}\n' > /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Construcción y ejecución del contenedor:

```bash
docker build --build-arg VITE_API_URL=https://api.tudominio.com/api -t sbcclient:latest .
docker run -d -p 8080:80 --name sbcclient sbcclient:latest
```

### Checklist de paso a producción

- [ ] `VITE_API_URL` apunta a la URL HTTPS productiva de la API externa (sin `/` final).
- [ ] El dominio donde se aloja `sbcclient` está autorizado en la política **CORS** de la API externa.
- [ ] La compilación se realizó con `pnpm exec tsc -b` y `pnpm exec react-router build` generando `build/client/index.html`.
- [ ] El servidor estático tiene configurada la regla de fallback SPA hacia `/index.html`.
- [ ] El sitio se sirve mediante **HTTPS** para proteger los tokens JWT en tránsito.

---

## 9. Referencia Rápida de Conectividad con la API Externa

Sin entrar en la instalación ni configuración interna de la API backend, el equipo de infraestructura debe asegurar que el servicio apuntado por `VITE_API_URL` cumpla los siguientes contratos básicos consumidos por `sbcclient` (`app/redux/api/apiSlice.ts`):

| Aspecto                    | Configuración / Comportamiento de `sbcclient`                                                                                                                                       |
| :------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Autenticación**          | Envía `Authorization: Bearer <token>` en todas las solicitudes cuando existe sesión activa.                                                                                         |
| **Refresco automático**    | Ante una respuesta HTTP `401`, invoca automáticamente `POST <VITE_API_URL>/auth/refresh-token` con `{ token, refreshToken }`.                                                       |
| **Prefijos de rutas API**  | `/auth/*`, `/dashboard/summary`, `/accounts/*`, `/journalEntries/*`, `/bulkImports/*`, `/reports/*`, `/financialReports/*`, `/accountingPeriods/*`, `/transactionLogs`, `/users/*`. |
| **Descargas binarias**     | Solicita `Blob` en `/bulkImports/template` y `/financialReports/*/(excel\|pdf)`.                                                                                                    |
| **Carga de archivos**      | Envía `multipart/form-data` (`file`) a `POST /bulkImports`.                                                                                                                         |
| **Almacenamiento cliente** | Claves en `localStorage`: `token`, `refresh-token`, `user` y `sbc-theme-mode`.                                                                                                      |

---

## 10. Solución de Problemas Comunes (Troubleshooting)

| Síntoma / Error                                                                  | Causa más probable                                                                                                                   | Solución recomendada                                                                                                                                  |
| :------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`pnpm preview` responde `404 Not Found` o falta `build/client/index.html`**    | Se ejecutó `pnpm build` (`vite build`), que omite la generación del HTML de modo SPA en React Router 7.                              | Ejecute `pnpm exec tsc -b` seguido de `pnpm exec react-router build` y verifique que exista `build/client/index.html` antes de correr `pnpm preview`. |
| **Error de CORS en la consola del navegador al iniciar sesión**                  | El origen del frontend (`http://localhost:5173` o su dominio productivo) no está permitido por la API.                               | Solicite al administrador de la API externa agregar el origen exacto (esquema + host + puerto) a la política CORS.                                    |
| **Las peticiones van a `http://localhost:5173/auth/login` o URL vacía**          | No existe `.env.local`, `VITE_API_URL` está vacía o no se reinició Vite después de editar el archivo.                                | Verifique que `.env.local` contenga `VITE_API_URL=<url_api>`, guarde el archivo y reinicie `pnpm dev` (o recompile en producción).                    |
| **Errores `404` en todas las llamadas a la API externa**                         | `VITE_API_URL` apunta a un host/puerto incorrecto, omite el prefijo base real (ej. falta `/api`) o contiene barras múltiples (`//`). | Verifique en DevTools → **Network** la URL final solicitada, corrija `VITE_API_URL` (ej. `https://api.miempresa.com/api`) y reinicie/recompile.       |
| **`404 Not Found` al recargar `/accounts`, `/reports` o `/login` en producción** | El servidor web no redirige las rutas SPA hacia `/index.html`.                                                                       | Aplique la regla de fallback SPA descrita en la [Sección 8](#8-despliegue-en-producción-spa-estática) para Nginx, Apache o IIS.                       |
| **Error al ejecutar `pnpm install` o `pnpm dev` por versión de Node/pnpm**       | Versión de Node.js inferior a `20.19.0` / `22.12.0` o uso de `npm`/`yarn` en lugar de `pnpm@10.29.2`.                                | Actualice Node.js a 22 LTS, active `pnpm@10.29.2` con Corepack y vuelva a ejecutar `pnpm install`.                                                    |
| **El puerto `5173` ya está en uso (o `--port` / `--host` no surten efecto)**     | Otra aplicación ocupa el puerto `5173`, o se usó el separador `--` delante de los flags en `pnpm` v10.                               | Libere el puerto `5173` o ejecute `pnpm dev --port 5174` (sin `--`), ajustando el origen permitido en CORS si es necesario.                           |
| **Bucle de redirección a `/login` o datos corruptos de sesión**                  | Tokens vencidos o JSON inválido guardado en `localStorage`.                                                                          | Abra DevTools (`F12`) → **Application** → **Local Storage**, elimine `token`, `refresh-token` y `user`, y recargue la página.                         |
