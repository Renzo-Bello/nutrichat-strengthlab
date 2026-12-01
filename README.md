# NutriChat · StrengthLab

Diario nutricional local con experiencia móvil, recetas y aprendizaje básico de etiquetas.

- **Hoy:** calendario semanal, tarjeta de calorías, tres tarjetas de macros y agua en una fila compacta; consumido frente a meta, con comidas debajo.
- **Registrar:** consulta un alimento y su cantidad; confirma para guardarlo.
- **Recetas:** 24 preparaciones nuevas, búsqueda por ingrediente, categorías, favoritas y cantidades para 1, 2 o 4 porciones. Los menús anteriores siguen disponibles en un bloque desplegable.
- **Alimentos propios:** carga valores por 100 g o por porción, convierte por peso, conserva las kcal de la etiqueta e incluye macros, micronutrientes opcionales y alias de búsqueda.
- **Aprender:** porciones, columnas por 100 g y por porción, nutrientes, ejemplo interactivo y ejercicio. El formulario para guardar productos es opcional al final.
- **Más:** alimentos, respaldos e instalación en la pantalla de inicio.

## Uso local

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Abrir http://127.0.0.1:8765. No requiere dependencias ni compilación. Para instalación y acceso sin conexión en un teléfono, publicar con HTTPS (por ejemplo, GitHub Pages). Después de una primera carga completa, el service worker conserva los archivos y las imágenes de la app. Los enlaces externos de referencia necesitan conexión.

Los datos existentes permanecen en IndexedDB sin cambios de esquema. Las favoritas se guardan en localStorage en este navegador y no forman parte del respaldo del diario. No hay cuenta ni sincronización entre dispositivos. La instalación no convierte la app en una aplicación nativa de App Store/Play Store.

## Archivos

- `index.html`: diario, almacenamiento, menús de referencia y formularios existentes.
- `mobile.css`: navegación, diseño adaptable, chat y pantallas nuevas.
- `mobile.js`: navegación, aprendizaje de etiquetas, búsqueda y presentación de recetas e instalación.
- `dashboard.js`, `dashboard.css`: resumen diario compacto, calendario semanal y panel para registrar agua.
- `recipes.js`: 24 recetas con ingredientes vinculados al catálogo existente.
- `assets/recipes/`: una foto ilustrativa optimizada por receta; prompts y procedencia en su README.
- `manifest.webmanifest`, `sw.js`: instalación y caché sin conexión.

Al cambiar archivos publicados, incrementar la versión `CACHE` de `sw.js`. La nueva versión se activa después de cerrar las pestañas de la versión anterior; no interrumpe el guardado del diario. Los cachés eliminados se limitan al prefijo `nutrichat-shell-`.

## Verificación

`tests/browser-smoke.mjs` usa Node 22+ y Chrome mediante su protocolo de depuración, sin paquetes adicionales. Ejecutar Chrome con un perfil temporal independiente y el servidor local anterior:

```sh
# macOS; en otros sistemas usar la ruta del ejecutable Chrome correspondiente.
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --remote-debugging-port=9222 --user-data-dir=/tmp/nutrichat-test-profile about:blank
node tests/browser-smoke.mjs http://127.0.0.1:8765/ http://127.0.0.1:9222
```

El test borra exclusivamente los datos del origen local de prueba en ese perfil. No ejecutarlo sobre un navegador o un origen local con registros personales. Cubre 148 comprobaciones: seis anchos de pantalla (320–1280 px), visibilidad del compositor, teclado con viewport reducido y desplazado, estabilidad de sugerencias, enlaces WhatsApp, recetas, favoritas, porciones, etiqueta educativa, alta/edición/eliminación/deshacer, fechas, agua, metas, persistencia y funcionamiento sin conexión.

Validado con Chromium emulando tamaños móviles. La instalación y el teclado de Safari/iOS necesitan comprobación en un teléfono real; la emulación no los reproduce completamente.

## Contacto y registro en iPhone

El enlace de WhatsApp de la cabecera y de Más abre `https://wa.me/56957528873`; no envía mensajes automáticamente. En móvil, el registro usa un único contenedor fijo que sigue la altura y el desplazamiento de `visualViewport`. Las sugerencias aparecen sobre el campo sin modificar su posición y sus botones conservan el foco durante el toque. Al enviar una consulta se cierra el teclado para revisar el resultado. Se probaron reducciones y desplazamientos de viewport simulados, no un teclado físico de Safari/iOS.

## Explicaciones y metas

Las tarjetas de calorías, proteínas, carbohidratos y grasas son botones accesibles que abren una explicación breve y permiten editar la meta correspondiente. El acceso Configurar/Editar metas de calorías y macros abre el formulario completo. Las calorías se guardan independientemente de los macros; la equivalencia 4/4/9 se muestra solo como referencia. Las metas son por fecha y persisten en IndexedDB.

## Recomendaciones por horario

`guidance.js` añade ideas educativas con las fotos locales en Hoy (horario America/Santiago), desayuno antes de las 12, almuerzo de 12 a 16, colación de 16 a 19 y cena desde las 19. Un horario de entrenamiento guardado tiene prioridad desde 90 minutos antes hasta dos horas después de terminar. Se actualiza cada minuto y al volver a la app; otras fechas muestran planificación sin fingir recomendaciones actuales.

Registro permite guardar entrenamiento o descanso, hora opcional, duración y meta de kcal opcional por fecha. No se prescribe una reducción automática. Se mantiene el objetivo de macros; los planes se exportan e importan con el respaldo existente. Recetas incluye un esquema accesible de glucosa con fuentes educativas y explica los límites del IG.

### Educación sobre carbohidratos

Aprender incluye lectura de etiquetas, carga glicémica y pre/postentreno. `learning.js` permite comparar una y dos porciones: pan y lentejas usan supuestos didácticos explícitos; el ejemplo de leche cita Illinois Extension. No calcula CG de registros reales. Las recomendaciones de desayuno explican fibra, saciedad y porción, con una foto de preparación y horarios orientativos para entrenar por la mañana. Fotos locales disponibles sin conexión.

### Pan a elección en recetas

Las recetas con pan permiten elegir molde integral/blanco, ciabatta/integral, hallulla, marraqueta, doblada o pita y ajustar gramos por porción. Los ingredientes y macros se recalculan sin modificar la receta original; las elecciones se conservan durante la sesión. Las tarjetas del catálogo reflejan la variante elegida. Ciabattas usan referencias Jumbo y doblada Alipan/Lider (columna 100 g), con la misma regla 4/4/9 del registro. Se valida cantidad de 1 a 1000 g; cambiar porciones escala todos los ingredientes y conserva el resumen por porción.
