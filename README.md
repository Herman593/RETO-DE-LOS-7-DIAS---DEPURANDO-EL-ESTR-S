# 🔧 Reto 7 Días: Reiniciando el Sistema

> **Un desafío de autocuidado diseñado para recuperar el equilibrio digital y personal en una semana**

---

## 📋 ¿De qué se trata?

Durante una semana intensiva, tu **único proyecto obligatorio** es completar una acción diaria orientada a tu **autocuidado y bienestar**. No se trata de productividad laboral o académica — se trata de reiniciar tu sistema, desactivar el piloto automático y anclar tu mente en el presente.

Cada día presenta un módulo diferente, diseñado progresivamente para:
- Desconectarte de las pantallas
- Reconectar con lo analógico y lo personal
- Establecer límites operativos saludables
- Mover tu cuerpo y liberar endorfinas
- Finalmente, permitirte *no hacer nada* sin culpa

---

## 🎯 Los 7 Módulos

| Día | Módulo | Acción |
|-----|--------|--------|
| 1 | **Apagado Forzado** | Desconéctate de todas las pantallas 45 min antes de dormir |
| 2 | **Terapia Analógica** | Dedica 20 min de calidad jugando con tu mascota, sin notificaciones |
| 3 | **Conexión Externa** | Llama o escribe a un amigo (p.ej., planear un viaje a Galápagos) |
| 4 | **Límite Operativo** | Identifica una tarea que puedas delegar o reprogramar hoy |
| 5 | **Movimiento en Red** | 30 min de actividad física intensa (básquetbol, correr) |
| 6 | **Mantenimiento de Hardware** | Hobby manual que ancle tu mente (limpiar moto, reparar) |
| 7 | **Modo Avión** | 2 horas continuas sin hacer nada productivo, sin culpa |

---

## ✨ Características

✅ **Interfaz Terminal Retro** — Estética de monitor CRT / secuencia de arranque bash, con paleta cálida ámbar/teal  
✅ **Panel de Diagnóstico en Vivo** — Tu estado del sistema sube de "CRÍTICO" a "OPTIMIZADO" conforme avanzas  
✅ **Almacenamiento Local Persistente** — Tu progreso se guarda en el navegador; no se pierde al recargar  
✅ **Responsive & Accesible** — Funciona en móvil, tablet y desktop; soporte para navegación por teclado  
✅ **Sin dependencias externas** — HTML, CSS y JavaScript vanilla; cero librerías, cero backend  
✅ **Botón de Reinicio** — Comienza de nuevo cuando quieras, con confirmación para evitar accidentes

---

## 🚀 Cómo Usar

### Opción 1: Abrir en tu Navegador (Recomendado)

1. **Descarga** el archivo `reto-7-dias-reiniciando-sistema.html`
2. **Abre** el archivo directamente en tu navegador (Chrome, Firefox, Safari, Edge)
3. **Comienza** a marcar cada día conforme lo completes
4. ✅ Tu progreso se guarda automáticamente

### Opción 2: Subir a GitHub Pages (Para Compartir)

1. Crea un repositorio en GitHub llamado `reto-7-dias`
2. Sube el archivo HTML a la rama `main` o `gh-pages`
3. Activa GitHub Pages en los ajustes del repositorio
4. Comparte tu enlace público (p.ej., `https://tu-usuario.github.io/reto-7-dias/reto-7-dias-reiniciando-sistema.html`)
5. Todos podrán acceder y hacer el reto con su propio progreso guardado

### Opción 3: Integrar en un Sitio Existente

Si ya tienes un sitio web (Gumroad, Notion, Wix, etc.):
- Sube el HTML como archivo de descarga o referencia
- O copia el contenido HTML en un componente embed personalizado
- Los visitantes harán el reto con persistencia local en sus navegadores

---

## 💾 ¿Cómo Funciona el Almacenamiento?

El sitio utiliza **`localStorage` del navegador** para guardar tu progreso:

```javascript
// Tu progreso se almacena así:
localStorage.setItem('reto7dias_dia1', 'true');  // Día 1 completado
localStorage.setItem('reto7dias_dia2', 'false'); // Día 2 pendiente
```

**Ventajas:**
- ✅ Funciona offline (sin internet)
- ✅ Persiste al recargar la página o cerrar la pestaña
- ✅ Privado — tus datos nunca llegan a un servidor
- ✅ Instantáneo — sin latencia de red

**Consideraciones:**
- Cada navegador/dispositivo tiene su propio almacenamiento (si abres en Chrome, tu progreso no aparecerá en Firefox)
- Si limpias el caché del navegador, se borra el progreso
- Los datos se guardan solo en ese dominio específico

---

## 🎨 Diseño & Estética

La interfaz juega con la metáfora de "reiniciar un sistema computacional":

- **Ventana Terminal** con tres puntitos macOS (rojo/ámbar/verde)
- **Prompt Bash** parpadeante: `./reiniciar_sistema.sh --dias=7`
- **Panel de Diagnóstico** que sube de estado:
  - `CRÍTICO` (0 días) → `INESTABLE` (1-2) → `ESTABILIZANDO` (3-4) → `CASI ÓPTIMO` (5-6) → `SISTEMA OPTIMIZADO` (7)
- **Barra de Progreso** que pasa de rojo a verde conforme avanzas
- **Tipografía:** JetBrains Mono (código) + Work Sans (prosa)
- **Paleta:** Ámbar (#E8A54B), Teal (#57B894), Crítico (#C7594F) sobre fondo carbón

---

## 🛠️ Configuración Técnica

**Requisitos:**
- Un navegador moderno (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Nada más — sin instalación, sin dependencias, sin servidor

**Archivos Incluidos:**
```
reto-7-dias-reiniciando-sistema.html
└── Todo integrado en un único archivo HTML
    ├── HTML5
    ├── CSS3 (variables, flexbox, grid, animaciones)
    └── JavaScript ES6 (localStorage, event listeners)
```

**Tamaño:** ~18 KB (minificado en el archivo)

---

## 📱 Compatibilidad

| Navegador | Desktop | Mobile | Tablet |
|-----------|---------|--------|--------|
| Chrome    | ✅      | ✅     | ✅     |
| Firefox   | ✅      | ✅     | ✅     |
| Safari    | ✅      | ✅     | ✅     |
| Edge      | ✅      | ✅     | ✅     |
| Opera     | ✅      | ✅     | ✅     |

**Accesibilidad:**
- ♿ Navegación completa por teclado (Tab, Enter, Space)
- 🎯 Focus visible en todos los controles interactivos
- 📢 Labels accesibles y ARIA vivos para lectores de pantalla
- ⚡ Respeta `prefers-reduced-motion` para usuarios sensibles a animaciones

---

## 🎭 Invitación

### Súmate al Reto

¿Cansado del piloto automático? ¿Necesitas resetear tu relación con el trabajo, las pantallas y la productividad obsesiva?

**Este reto es para ti si:**
- Trabajas o estudias en programación / data science / tech
- Pasas más de 8 horas frente a pantallas
- Sientes que tu vida está en `while(true) { work(); }`
- Quieres recordar qué se siente tener *tiempo libre sin culpa*

**Durante 7 días, olvida los tickets, los deadlines, los PRs. Haz una cosa simple por tu bienestar cada día. Es lo único que importa esta semana.**

---

## 🎁 Cómo Compartir

### Para tu Comunidad (Universidad, Equipo, Red):

1. **Descarga** el archivo
2. **Sube** a GitHub Pages o tu servidor
3. **Comparte** el enlace en:
   - WhatsApp / Telegram (emoji: 🔧🔄)
   - LinkedIn (post motivacional)
   - Discord / Slack (en #general o canal de bienestar)
   - Correo electrónico grupal
   - Cartel digital en la facultad/oficina

**Mensaje sugerido:**
> 🔧 **7 Días Reiniciando el Sistema**  
> Un desafío de autocuidado para resetear tu mente y tu cuerpo. Cada día, una acción simple. Nada de productividad, todo de bienestar.  
> **[Enlace al sitio]**  
> ¿Te unes? 🚀

---

## 📊 Panel de Control

Una vez dentro del sitio:

```
┌─────────────────────────────────────────┐
│ ESTADO DEL SISTEMA: CRÍTICO             │
│ [████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] │
│ 0 / 7 módulos completados               │
└─────────────────────────────────────────┘

[✓] MOD_01 — Apagado Forzado
[ ] MOD_02 — Terapia Analógica
[ ] MOD_03 — Conexión Externa
...
```

Marca las casillas conforme completes cada acción. El estado y la barra suben automáticamente.

---

## 🔄 Si Algo No Funciona

**"No se guarda mi progreso"**
- Verifica que el navegador permita `localStorage` (revisa ajustes de privacidad)
- Intenta en modo normal (no en privado/incógnito)
- Prueba otro navegador

**"Se ve raro en mi móvil"**
- Refresca la página (⌘+R o Ctrl+R)
- Verifica la orientación (landscape/portrait)
- Actualiza tu navegador

**"¿Dónde está mi progreso?"**
- Se guarda *en este navegador, en este dispositivo*
- Si cambias de navegador o dispositivo, verás cero días completados
- (Esto es por privacidad — nada se sube a internet)

---

## 📝 Notas Técnicas

### Por qué HTML/CSS/JS y no Python

La pregunta original mencionaba Python, pero para una **página web interactiva**:
- Python corre en el servidor, no en el navegador del usuario
- Para una experiencia sin backend, necesitamos JavaScript
- HTML5 + localStorage = la solución nativa y más rápida
- Sin dependencias, sin instalación, sin costos de servidor

Si en el futuro quieres:
- Guardar datos entre dispositivos → Necesitarías un backend (Python + Flask/Django + base de datos)
- Leaderboard compartido → Backend + base de datos
- Autenticación de usuarios → Backend + OAuth

Por ahora, localStorage es perfecto para un reto personal de 7 días.

---

## 🤝 Contribuciones

¿Quieres mejorar el reto? Sugerencias bienvenidas:
- Nuevos módulos para desafíos extendidos
- Temas de color alternativos
- Exportación de progreso (CSV, JSON)
- Integración con hábitos Notion / Apple Health

---

## 📜 Licencia

Libre para usar, compartir y modificar. Sin restricciones. 💚

---

## 🚀 Comienza Ahora

**[Abre el sitio](reto-7-dias-reiniciando-sistema.html)** y marca tu Día 1.

Tu sistema está esperando un reinicio.  
¿Estás listo?

---

*Diseñado con ❤️ para personas que trabajan en tech y necesitan recordar que existen cosas más importantes que las líneas de código.*

**Hecho por:** Una propuesta para **Pool** y su comunidad de estudiantes en UNACH.

