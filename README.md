# 汉语练习站 — Instrucciones de despliegue

## Estructura de archivos

```
chino-site/
├── index.html          ← Sitio del estudiante (página principal)
├── admin/
│   └── index.html      ← Panel del profesor
├── data/
│   └── lessons.json    ← Datos de todas las lecciones
└── README.md
```

## Publicar en GitHub Pages (paso a paso)

### 1. Crear cuenta y repositorio en GitHub
1. Ve a https://github.com y crea una cuenta gratuita.
2. Haz clic en **"New repository"**.
3. Ponle un nombre, ej. `chino-practica`. Márcalo como **Public**.
4. Haz clic en **"Create repository"**.

### 2. Subir los archivos
1. En tu repositorio vacío, haz clic en **"uploading an existing file"**.
2. Arrastra y suelta **todos los archivos** de esta carpeta:
   - `index.html`
   - `admin/index.html` (primero crea la carpeta `admin`)
   - `data/lessons.json` (primero crea la carpeta `data`)
3. Escribe un mensaje de commit, ej. "primera versión", y haz clic en **"Commit changes"**.

### 3. Activar GitHub Pages
1. En tu repositorio, ve a **Settings** (⚙️).
2. En el menú izquierdo, haz clic en **Pages**.
3. En "Source", selecciona **"Deploy from a branch"**.
4. En "Branch", selecciona **main** y carpeta **/ (root)**.
5. Haz clic en **Save**.

### 4. Acceder al sitio
Después de ~1 minuto, tu sitio estará en:
```
https://TU-USUARIO.github.io/chino-practica/
```

El panel del profesor estará en:
```
https://TU-USUARIO.github.io/chino-practica/admin/
```

---

## Cómo añadir nuevas lecciones

1. Ve al **Panel del profesor** (`/admin/`).
2. Haz clic en **"＋ Añadir nueva lección"**.
3. Completa todos los campos: diálogos, vocabulario, gramática.
4. Haz clic en **"💾 Guardar lección"**.
5. Haz clic en **"⬇ Descargar lessons.json"**.
6. Ve a tu repositorio en GitHub → carpeta `data/` → `lessons.json`.
7. Haz clic en ✏️ (editar) → borra el contenido → pega el nuevo JSON → **"Commit changes"**.
8. En ~30 segundos los estudiantes verán las nuevas lecciones.

---

## Requisitos para los estudiantes

- **Navegador recomendado**: Google Chrome (para síntesis de voz y reconocimiento de voz).
- **Micrófono**: necesario para los módulos de pronunciación y roleplay por voz.
- **Internet**: necesario para la IA (Claude API).

## Notas técnicas

- El sitio es 100% estático — no necesita servidor ni base de datos.
- La IA usa la API de Anthropic (Claude Sonnet). La clave API está integrada en el HTML.
- Las voces TTS usan la Web Speech API del navegador (gratuita, sin límite).
- El reconocimiento de voz usa la WebKit Speech Recognition API (solo Chrome/Edge).
