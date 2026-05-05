# Programa Directivo CaixaBank · Headspring 2026

App móvil para los participantes del Programa Directivo CaixaBank · 5–6 mayo 2026 · Madrid.

🔗 **Demo en producción:** _(añadir tu URL una vez desplegado en GitHub Pages)_

---

## ✨ Funcionalidades

- 📅 **Agenda completa de los 2 días** con timeline visual
- 🔴 **Indicador en vivo** de la sesión en curso o próxima (auto-actualizado)
- 👥 **Fichas de ponentes** con bio detallada
- 📍 **Información del lugar** con mapa visual y cómo llegar
- 💼 **Info práctica**: WiFi, dress code, comidas, contactos
- ⭐ **Marcar favoritas** y 📝 **tomar notas** (se guardan en el navegador)
- 📱 **PWA instalable** — los participantes pueden añadirla a su pantalla de inicio
- 🌐 **Funciona offline** tras la primera visita
- 🎨 Diseño editorial premium, mobile-first

## 🚀 Cómo desplegar en GitHub Pages (paso a paso)

### Opción A — Vía web de GitHub (la más simple)

1. **Crea un repositorio nuevo** en [github.com/new](https://github.com/new)
   - Nombre sugerido: `programa-caixabank` (o el que prefieras)
   - Que sea **Public** (Pages gratis solo funciona con repos públicos en cuentas Free)
   - **NO** marques "Add a README" (ya tenemos uno)

2. **Sube todos los archivos del ZIP**
   - En la pantalla del repo recién creado, click en **"uploading an existing file"**
   - Arrastra todos los archivos descomprimidos del ZIP (importante: los archivos sueltos, no la carpeta entera)
   - Verifica que están: `index.html`, `manifest.json`, `favicon.svg`, `icon-192.png`, `icon-512.png`, `sw.js`, `404.html`, `.nojekyll`, `README.md`
   - Click en **"Commit changes"**

3. **Activa GitHub Pages**
   - Ve a **Settings** → **Pages** (menú lateral izquierdo)
   - En **Source** selecciona: `Deploy from a branch`
   - Branch: `main` · Folder: `/ (root)`
   - Click en **Save**

4. **Espera ~1 minuto** y tu app estará viva en:
   ```
   https://TU-USUARIO.github.io/programa-caixabank/
   ```

### Opción B — Vía Git por terminal

```bash
# Descomprime el ZIP, luego:
cd caixabank-program-app
git init
git add .
git commit -m "Programa Directivo CaixaBank · v1"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/programa-caixabank.git
git push -u origin main
```

Después activa GitHub Pages como en el paso 3 de la Opción A.

---

## 📲 Que los participantes lo "instalen" en el móvil

Cuando entren en la URL desde el móvil:

- **iPhone (Safari):** botón compartir → "Añadir a pantalla de inicio"
- **Android (Chrome):** menú ⋮ → "Instalar aplicación" / "Añadir a pantalla de inicio"

Y la app se comporta como una nativa: pantalla completa, icono, funciona sin conexión.

---

## 🛠️ Cómo probarla localmente antes de subirla

Si quieres verla en tu Mac antes:

```bash
cd caixabank-program-app
python3 -m http.server 8000
# Abre http://localhost:8000 en el navegador
```

⚠️ Abrir `index.html` directamente con doble click **no funciona** (CORS). Necesitas un servidor local.

---

## 🔧 Cómo personalizar / actualizar

Todo el contenido está en `index.html` dentro de los objetos `program`, `speakers` y `sessions`. 

**Para cambios rápidos:**
- Edita el `index.html` directamente en GitHub (lápiz arriba a la derecha del archivo)
- "Commit changes" → la web se actualiza sola en ~1 minuto

**Cosas que querrás revisar antes de compartirla:**
- 📞 Teléfono de coordinación Headspring (busca `+34 91 568 00 00`)
- 📧 Email del programa (busca `programas@headspring.com`)
- 📡 Datos del WiFi (busca `Headspring_Guest`)
- 🍷 Datos de la cena del Día 1 (lugar y hora)

---

## 📁 Estructura de archivos

```
caixabank-program-app/
├── index.html         ← App completa (React + Tailwind embebidos)
├── manifest.json      ← Configuración PWA
├── favicon.svg        ← Icono SVG
├── icon-192.png       ← Icono PWA 192x192
├── icon-512.png       ← Icono PWA 512x512
├── sw.js              ← Service Worker (cache offline)
├── 404.html           ← Fallback para rutas no encontradas
├── .nojekyll          ← Indica a GitHub Pages que no use Jekyll
└── README.md          ← Este archivo
```

## 🧱 Stack técnico

- **React 18** (vía CDN, sin build process)
- **Tailwind CSS** (vía CDN)
- **Babel Standalone** para JSX in-browser
- **Iconos Lucide** inline (sin dependencia)
- **Fuentes:** Fraunces + Manrope (Google Fonts)
- **Storage:** `localStorage` para favoritas y notas

Sin `npm install`. Sin build. Sin servidor backend. Standalone.

---

**Diseñado por NCompany para Headspring × CaixaBank · Edición 2026**
