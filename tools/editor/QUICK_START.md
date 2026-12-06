# ⚡ QUICK START — ENIGMA CIENCIA Gestor Editorial

## 1️⃣ Abre la app

```
1. Descarga: enigma-app.html
2. Abre con navegador (Chrome, Firefox, Safari, Edge)
3. ¡Listo!
```

## 2️⃣ Primer artículo (5 minutos)

### Paso 1: Pestaña "Pegar Artículo"

```
📋 TÍTULO
└─ "Avance revolucionario en fibra óptica"

📋 BAJADA
└─ "Investigadores logran transmisión de 1000 km sin degradación"

📋 CONTENIDO
└─ [Pega aquí el contenido del artículo]

📋 CATEGORÍA
└─ "Tecnología"

📋 FECHA
└─ [Hoy]

📋 FUENTES
└─ https://ejemplo.com/estudio1
└─ https://ejemplo.com/estudio2
```

### Paso 2: Generar slug

```
Haz clic en "Generar automáticamente"
Resultado: "avance-revolucionario-fibra-optica"
```

### Paso 3: Verificar palabras

```
Haz clic en "Contar palabras"
Mínimo para Tecnología: 1,200 palabras ✓
```

### Paso 4: Verificar fuentes

```
Ve a "✓ Verificar Fuentes"
Haz clic en "Verificar todas las fuentes"
Verifica que todas sean válidas (✓)
```

### Paso 5: Detectar duplicados

```
Ve a "⚠️ Duplicados"
Haz clic en "Buscar duplicados"
Si no hay coincidencias: ✓ OK
```

### Paso 6: Crear miniatura

```
Ve a "🖼️ Miniaturas"
Opción 1: Pega URL de imagen
Opción 2: Sube archivo local
Opción 3: Genera diseño automático
Haz clic en "Descargar miniatura" → PNG 1200×630
```

### Paso 7: Vista previa

```
Ve a "👁️ Vista Previa"
Haz clic en "Actualizar vista previa"
Revisa: meta tags, Schema, preview móvil
Copia o descarga HTML
```

### Paso 8: Guardar

```
Vuelve a "📋 Pegar Artículo"
Haz clic en "💾 Guardar como Borrador"
✓ Artículo guardado exitosamente
```

### Paso 9: Gestión

```
Ve a "📊 Gestión"
Verifica tu artículo en la tabla
Opciones: Editar, Eliminar, Exportar
```

## 🎯 Checklist editorial

Antes de guardar, verifica:

- [ ] **Título**: Claro y descriptivo
- [ ] **Bajada**: Resumen en 1-2 líneas
- [ ] **Contenido**: 
  - Medicina: 2.000+ palabras
  - Otros temas: 1.200–1.800 palabras
- [ ] **Fuentes**: 2+ URLs válidas
- [ ] **Categoría**: Correcta
- [ ] **Fecha**: Hoy o fecha del evento
- [ ] **Slug**: Auto-generado o personalizado
- [ ] **Duplicados**: Sin coincidencias >80%
- [ ] **Miniatura**: 1200×630px, documental
- [ ] **Meta tags**: Copiados al HTML
- [ ] **Schema**: JSON-LD presente

## 📊 Reglas automáticas (integradas)

| Regla | Medicina | Otros temas |
|-------|----------|-----------|
| **Mínimo de palabras** | 2.000 | 1.200 |
| **Máximo de palabras** | — | 1.800 |
| **Miniatura** | 1200×630px (16:9) | 1200×630px (16:9) |
| **Duplicado (título)** | >85% = alerta | >85% = alerta |
| **Duplicado (contenido)** | >80% = alerta | >80% = alerta |

## 💾 Guardado automático

- ✅ Se guarda en tu navegador (localStorage)
- ✅ Persiste entre sesiones
- ✅ Puedes exportar a JSON en cualquier momento
- ✅ No requiere cuenta o conexión a internet

## 📥 Exportar/Importar

### Exportar
```
1. Ve a "📊 Gestión"
2. Haz clic en "⬇️ Exportar JSON"
3. Se descarga: enigma-articulos-2026-12-06.json
```

### Importar
```
1. Copia el contenido del JSON
2. Abre DevTools (F12)
3. Console → Pega:
   localStorage.setItem('enigmaArticles', 
     JSON.stringify([...DATOS...]))
4. Recarga la página
```

## 🎨 Generar miniatura automática

```
1. Llena el título
2. Ve a "🖼️ Miniaturas"
3. Haz clic en "🎨 Generar diseño automático"
4. Se genera: fondo azul + texto blanco + logo ENIGMA
5. Personaliza si lo necesitas
6. Descarga como PNG
```

## 🔗 Meta tags automáticos

Genera esto automáticamente:

```html
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="...">
<meta property="og:url" content="...">
<meta name="description" content="...">
```

Redes sociales lo leen automáticamente.

## 📋 Preguntas frecuentes

**P: ¿Dónde se guardan mis artículos?**
R: En la memoria local del navegador (localStorage). No se envía a internet.

**P: ¿Puedo perder mis artículos?**
R: Solo si limpias caché/cookies o usas "modo privado". Exporta a JSON regularmente.

**P: ¿Funciona sin internet?**
R: Sí, completamente offline.

**P: ¿Puedo usar esto en móvil?**
R: Sí, es responsive. Funciona en teléfono, tablet y desktop.

**P: ¿Cómo genero el HTML final?**
R: Ve a "👁️ Vista Previa" → "⬇️ Descargar HTML"

**P: ¿Puedo editar un artículo guardado?**
R: Sí, ve a "📊 Gestión" → "✏️ Editar" → Modifica → "💾 Guardar"

**P: ¿El slug se genera automáticamente?**
R: Sí, desde el título. Puedes personalizarlo.

**P: ¿Qué formatos de imagen soporta?**
R: JPG, PNG, GIF, WebP. Cualquier formato web.

## 🚀 Siguiente nivel

### Customización de colores
Edita en enigma-app.html:
```css
from-blue-600 to-blue-800  /* Header */
bg-blue-600                /* Botones */
```

### Agregar categorías
Busca `<select id="articleCategory">` y agrega:
```html
<option value="Mi Categoría">Mi Categoría</option>
```

### Cambiar reglas de palabras
Busca `function countWords()` y modifica:
```javascript
const minWords = 1200;  // Cambiar aquí
```

## 📞 Soporte

Si algo no funciona:
1. Recarga la página (F5)
2. Limpia caché (Ctrl+Shift+Del)
3. Abre DevTools (F12) → Console
4. Revisa si hay errores en rojo

---

**¡Listo para comenzar!** 🎉

Abre `enigma-app.html` y empieza a crear artículos.
