---
name: web-clone-mobile
description: Clonar o replicar un sitio web desde el chat (móvil): clonar sitio, copiar página, replicar efecto, clone website, rehacer esta web con mi contenido. Entrega una página HTML autocontenida.
---

# Web Clone (móvil)

Metodología para replicar un sitio desde el chat, sin terminal local, sin navegador controlado y sin instalar paquetes. Todo se hace con búsqueda web, lectura de páginas y generación de una página HTML autocontenida como resultado.

## Regla de oro: fuente real antes que suposiciones

Nunca reconstruyas un sitio "de memoria" ni confíes en análisis de terceros (incluidos los de otra IA) para el código ejecutable. Los bloques de código de esos análisis se tratan como inventados hasta verificarlos contra la fuente real. El esqueleto conceptual sirve; el código no.

Primera acción siempre: conseguir el HTML/CSS/JS real del sitio.

## Flujo (en orden, sin saltarse pasos)

### 1. Entender el pedido
Determinar con la menor cantidad de preguntas posible (máximo una si falta algo clave):
- URL del sitio original.
- Modo: **fiel** (copia exacta para estudio), **visual** (misma estética, contenido propio) o **remix** (misma estructura y ritmo, contenido, marca y colores del usuario).
- Qué contenido propio va a poner (texto, colores, nombre).

Si el usuario no lo dice, asumir modo remix y avisarlo en una línea.

### 2. Buscar la fuente
1. Con WebSearch, buscar si el sitio es open source (nombre del sitio + github). El slug de un dominio vercel.app, netlify.app o github.io suele coincidir con el repositorio o el usuario.
2. Con WebFetch sobre la URL del repo o sobre `raw.githubusercontent.com/<usuario>/<repo>/<rama>/index.html`, leer el código real.
3. Revisar la licencia (README o archivo LICENSE) antes de reutilizar nada:
   - MIT / Apache / BSD / Unlicense: se puede modificar y publicar, conservando la atribución.
   - Sin licencia declarada: todos los derechos reservados. Solo estudio personal, con atribución, sin publicar.
   - Propietaria o prohibida: solo lectura y aprendizaje, no copiar.
   Decir la licencia encontrada en el resultado final.

### 3. Si no hay repo, leer el sitio publicado
- WebFetch sobre la URL para obtener el HTML. Identificar framework (React, Vue, Next, Astro), librerías (Three.js, GSAP, Lenis), fuentes y estructura de secciones.
- Seguir los enlaces a hojas de estilo y scripts relevantes con WebFetch, solo los que se necesiten.
- Limitaciones reales a decir con honestidad: no hay capturas de pantalla ni ejecución del sitio, las apps que renderizan todo con JavaScript pueden devolver HTML casi vacío, y los recursos pesados (modelos 3D, shaders compilados, binarios) no se pueden traer.

### 4. Clasificar la complejidad antes de prometer
- **L1-L2** (estático o contenido simple): clon de alta fidelidad posible.
- **L3-L4** (React/Vue/Next, animaciones de scroll): estructura y estilo fieles, interacciones simplificadas.
- **L5-L6** (WebGL, Canvas, Three.js, shaders): solo posible fiel si hay código fuente real. Sin fuente, ofrecer una aproximación visual y decir claramente que es aproximación.

Decir al usuario el nivel, el modo y qué se puede y qué no se puede replicar, en 3-4 líneas.

### 5. Construir
- Una sola página HTML autocontenida (CSS y JS inline, librerías solo desde cdnjs.cloudflare.com o cdn.jsdelivr.net). Funcionar bien a 390 px de ancho.
- Modo fiel: conservar la estructura y el código de la fuente real, quitando únicamente rastreadores (Google Analytics, gtag, píxeles, mapas de calor).
- Modo visual o remix: mantener la identidad (tipografía, escala, espaciados, ritmo de secciones, tipo de animación) y reemplazar texto, imágenes y colores por los del usuario. Definir los colores y fuentes como variables CSS en `:root` para que sean fáciles de cambiar.
- No copiar imágenes, logos ni textos con derechos del sitio original en el resultado de remix: usar marcadores o contenido del usuario.
- Publicar como Artifact para que el usuario lo abra y comparta desde el teléfono. Si pide el archivo en bruto, entregar el .html.

### 6. Disciplina para efectos WebGL, Canvas y shaders
Cada afirmación técnica lleva una etiqueta de evidencia:
- **FUENTE**: sale del código real leído.
- **PARCIAL**: hay indicios (nombres de archivos, fragmentos) sin confirmar.
- **SUPOSICIÓN**: aproximación visual o valor por tanteo.

Lo que no tiene etiqueta cuenta como suposición. No compensar errores de lógica ajustando brillo, velocidad o posiciones para que "se vea parecido": si es una aproximación, decirlo. Primero reproducir con fidelidad lo que dice el código real, y solo después embellecer o reestructurar.

### 7. Verificar y entregar
No hay navegador para probar, así que revisar el código con cuidado: etiquetas cerradas, sin referencias a recursos que no existen, sin llamadas a servicios que el original usaba (login, pagos, APIs privadas, que se sustituyen por datos de ejemplo).

El mensaje final, corto, incluye:
- Qué se hizo (modo y nivel).
- Fuente usada y licencia.
- Qué quedó simplificado o falta.
- Una línea con cómo cambiar colores, textos e imágenes.

## Límites
- No se clonan login, pagos, carritos, búsqueda, permisos ni lógica de servidor: solo se hace una maqueta de frontend con datos de ejemplo.
- No se publica el clon de un sitio sin licencia como si fuera propio.
- No se usan marcas, logos ni textos del original en una versión remix.
