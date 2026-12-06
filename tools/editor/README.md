# ENIGMA CIENCIA — Gestor Editorial Profesional

## 📋 Descripción

Aplicación de escritorio web completa para gestionar artículos científicos de ENIGMA CIENCIA. Incluye todas las herramientas necesarias para preparar, verificar y publicar contenido editorial.

## ✨ Características

### 1. **📋 Pegar Artículo** (Pestaña 1)
- Ingresa título, bajada y contenido completo
- Sistema de categorías (Medicina, Tecnología, Biología, etc.)
- Gestión de fuentes (URLs) con validación en tiempo real
- Generación automática de slug (URL-friendly)
- Contador de palabras según reglas ENIGMA CIENCIA:
  - **Medicina y salud**: mínimo 2.000 palabras
  - **Otros temas**: 1.200–1.800 palabras
- Guardado automático como borrador

### 2. **✓ Verificar Fuentes** (Pestaña 2)
- Valida todas las URLs ingresadas
- Marca fuentes válidas e inválidas
- Permite abrirlas directamente en navegador
- En tiempo real mientras escribes

### 3. **⚠️ Detector de Duplicados** (Pestaña 3)
- Compara artículo actual con todos los guardados
- Similitud de **título** (85%+)
- Similitud de **contenido** (80%+)
- Detecta automáticamente artículos duplicados o muy similares
- Muestra porcentaje de coincidencia

### 4. **🖼️ Generador de Miniaturas** (Pestaña 4)
- Genera miniaturas profesionales 1200×630px (16:9)
- Tres opciones:
  - **URL de imagen**: pega un enlace de imagen
  - **Subir archivo**: carga una imagen local
  - **Diseño automático**: genera desde el título (azul + texto blanco)
- Vista previa en tiempo real
- Descarga como PNG

### 5. **👁️ Vista Previa** (Pestaña 5)
- **Meta tags Open Graph**: para redes sociales
- **Schema.org JSON-LD**: para SEO
- Vista previa móvil del artículo
- Copiar meta tags y Schema con un clic
- Descargar HTML completo

### 6. **📊 Gestión de Artículos** (Pestaña 6)
- Tabla con todos los artículos guardados
- Información: título, categoría, fecha, palabras, estado
- Editar artículos existentes
- Eliminar artículos
- Exportar todo a JSON (formato Enigma Ciencia)
- Limpiar almacenamiento

## 🚀 Cómo usar

### Instalación
1. Descarga el archivo `enigma-app.html`
2. Abre en cualquier navegador (Chrome, Firefox, Edge, Safari)
3. No requiere instalación ni conexión a internet

### Flujo de trabajo típico

#### Paso 1: Pegar artículo
1. Ve a **📋 Pegar Artículo**
2. Completa:
   - Título
   - Bajada (resumen)
   - Contenido completo
   - Categoría
   - Fecha
3. Agrega todas las fuentes (URLs)
4. Genera slug automáticamente o ingresa uno personalizado
5. Verifica el contador de palabras

#### Paso 2: Verificar
1. Ve a **✓ Verificar Fuentes** → "Verificar todas las fuentes"
2. Comprueba que todos los enlaces sean válidos
3. Ve a **⚠️ Duplicados** → "Buscar duplicados"
4. Confirma que no hay artículos similares

#### Paso 3: Miniatura
1. Ve a **🖼️ Miniaturas**
2. Elige una opción:
   - Pega URL de imagen
   - Sube archivo local
   - Genera diseño automático
3. Descarga la miniatura en 1200×630px

#### Paso 4: Vista previa
1. Ve a **👁️ Vista Previa**
2. Revisa meta tags y Schema
3. Copia lo que necesites o descarga HTML

#### Paso 5: Guardar
1. Vuelve a **📋 Pegar Artículo**
2. Haz clic en **💾 Guardar como Borrador**
3. Ve a **📊 Gestión** para ver el artículo guardado

## 📊 Formato JSON (exportación)

Cada artículo se guarda así:

```json
{
  "id": 1733529600000,
  "title": "Avance en fibra óptica de núcleo hueco",
  "bajada": "China logra transmisión de 1000 km sin degradación",
  "content": "Contenido completo del artículo...",
  "category": "Tecnología",
  "date": "2026-12-06",
  "slug": "fibra-optica-nucleo-hueco-china",
  "sources": ["https://ejemplo.com/estudio"],
  "words": 1500,
  "thumbnail": null,
  "createdAt": "2026-12-06T14:30:00Z"
}
```

## 🔧 Meta tags automáticos

Genera automáticamente:

```html
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="...">
<meta property="og:url" content="...">
<meta name="twitter:card" content="summary_large_image">
<meta name="description" content="...">
```

## 📋 Reglas ENIGMA CIENCIA (integradas)

✅ **Extensión editorial:**
- Medicina y salud: **mínimo 2.000 palabras**
- Otros temas: **1.200–1.800 palabras**

✅ **Miniaturas:**
- Formato: **16:9** (1200×630px)
- Estilo: **documental, fotorrealista, limpia**
- Sin textos ni logos

✅ **Verificación:**
- Duplicados por similitud de título (85%+)
- Duplicados por similitud de contenido (80%+)

✅ **Meta datos:**
- Open Graph completo
- Schema.org JSON-LD
- Slug automático

## 💾 Almacenamiento

- Los artículos se guardan en **localStorage** del navegador
- Persisten entre sesiones
- Se pueden exportar a JSON
- Se pueden importar manualmente (copia el JSON en DevTools)

## 🖥️ Compatibilidad

- ✅ Chrome/Chromium
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Opera

## 📱 Responsive

- ✅ Desktop (pantalla completa)
- ✅ Tablet (2 columnas)
- ✅ Mobile (1 columna)

## 🎨 Personalización

### Cambiar colores
Edita estas líneas en el CSS:

```css
from-blue-600 to-blue-800  /* Header */
bg-blue-600                /* Botones primary */
```

### Agregar más categorías
En el HTML, busca `<select id="articleCategory">` y agrega:

```html
<option value="Nueva Categoría">Nueva Categoría</option>
```

## 📸 Screenshots

### Pestaña "Pegar Artículo"
- Formulario en 2 columnas
- Contador de palabras en vivo
- Validación de slug automático

### Pestaña "Verificar Fuentes"
- Lista de URLs con estado
- Iconos visuales (✓/✗)
- Enlaces clicables

### Pestaña "Detector de Duplicados"
- Comparación por similitud
- Porcentajes de coincidencia
- Alertas visuales

### Pestaña "Miniaturas"
- Canvas 1200×630px
- 3 modos: URL, archivo, automático
- Descarga PNG

### Pestaña "Vista Previa"
- Meta tags formateados
- Schema JSON-LD
- Vista móvil simulada

### Pestaña "Gestión"
- Tabla de artículos
- Acciones por fila
- Exportar/limpiar

## ⚠️ Notas importantes

1. **Sin servidor**: Todo funciona localmente en tu navegador
2. **Privado**: Tus artículos no se envían a internet
3. **Offline**: Puedes usarla sin conexión
4. **Backup**: Exporta a JSON regularmente
5. **Compatible**: Abre el HTML en cualquier navegador

## 🔒 Seguridad

- ✅ No recopila datos personales
- ✅ No tiene acceso a internet
- ✅ Todo se guarda en localStorage
- ✅ Puedes inspeccionar el código (es JavaScript puro)

## 📝 Licencia

Uso exclusivo de ENIGMA CIENCIA. Todos los derechos reservados según MANUAL_MAESTRO.md

---

**Versión:** 1.0  
**Fecha:** 6 de diciembre de 2026  
**Autor:** Claude Code (Anthropic)
