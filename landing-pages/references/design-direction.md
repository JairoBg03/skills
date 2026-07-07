# Dirección de diseño anti-genérica

Objetivo: que nadie pueda mirar la landing y decir "esto lo hizo una IA con plantilla".
Este documento se aplica DESPUÉS del brief y ANTES de escribir código.

## Lista negra de clichés

Si el diseño resultante acumula 2 o más de estos, se rehace la dirección:

- Fondo oscuro + gradiente violeta/azul con glow difuso
- Inter, Poppins o Space Grotesk como display "porque sí" (solo si el brief lo justifica)
- Grid de 3 cards con glassmorphism, borde blanco al 10% y un icono genérico dentro
- Hero centrado simétrico: título + subtítulo + 2 botones (primario/secundario)
- Emojis como iconos (🚀 ✨ 💡)
- El mismo `border-radius` en absolutamente todo
- La misma sombra suave `0 4px 6px rgba(0,0,0,0.1)` repetida en serie
- Copy vacío: "Unlock", "Empower", "Seamless", "Potencia tu...", "Lleva X al siguiente nivel"
- Ilustraciones 3D de stock o blobs morados flotando

## Proceso de dirección (en orden)

### 1. Personalidad

Del brief salen 3 adjetivos de marca. CADA decisión visual posterior se valida contra ellos.
Ejemplo: "artesanal, cálido, preciso" → serif con carácter, paleta tierra, grid limpio.

### 2. Tipografía — la decisión número uno

- Pairing: 1 display con carácter + 1 texto neutra legible. La display carga la personalidad.
- Fuentes libres con carácter: **Fontshare** (Clash Display, Cabinet Grotesk, General Sans, Sentient, Boska), **Google Fonts menos quemadas** (Fraunces, Bricolage Grotesque, Instrument Serif, Unbounded, Sora, Newsreader).
- Titulares GRANDES: el `h1` de una landing vive entre 2.75rem y 6rem con `clamp()`. Tamaño = confianza.
- Ajuste manual en display: `letter-spacing` de -0.02em a -0.05em, `line-height` 0.95–1.1.
- Máximo 2 familias. La variedad sale de peso, tamaño y caja (mayúsculas), no de más fuentes.

### 3. Color

- La paleta se DERIVA del contenido (producto, fotografía, sector), nunca de un preset.
- Fórmula mínima: 1 tinta (texto), 1 fondo (nunca `#fff` ni `#000` puros — mancha con temperatura), 1 acento dominante, 1 acento de apoyo opcional.
- Usa OKLCH: variantes consistentes manteniendo hue y moviendo lightness/chroma.
- Contraste AA desde el día uno: 4.5:1 texto, 3:1 UI grande. Se valida, no se estima.

### 4. Layout editorial

- Grid de 12 columnas como base — y romperlo con intención: elementos que cruzan columnas, overlaps, imágenes sangradas al borde.
- Asimetría > simetría: hero con texto a la izquierda e imagen sangrada a la derecha gana al hero centrado.
- Espacio negativo generoso: secciones con padding vertical de 6–10rem en desktop. El aire es lujo.
- Jerarquía por TAMAÑO, no por color: si todo es grande, nada lo es.
- Recursos editoriales: números de sección (01, 02…), hairlines, texto vertical, marquees, etiquetas en mayúsculas con tracking amplio.

### 5. Firma visual — el detalle que la hace única

Elegir 1 o 2, no 10:

- Grano/noise sutil sobre fondos planos
- Formas propias derivadas del logo o del producto (no blobs genéricos)
- Microinteracciones consistentes: el MISMO easing en todos los hovers
- Tratamiento de imagen: duotono, recortes con clip-path, marcos, escala de grises + acento
- Cursor personalizado SOLO si el sector lo aguanta (portfolio/estudio sí, SaaS B2B no)

### 6. Referencias reales

Antes de diseñar, 3 referencias de: awwwards.com, godly.website, land-book.com, lapa.ninja.
De cada una se anota QUÉ funciona (un layout, una transición, un pairing) — nunca se copia el conjunto.

## Validación de la dirección

- **Test del squint**: entrecerrando los ojos, ¿se distinguen jerarquía y CTA?
- **Test de la marca**: tapando el logo, ¿la página podría ser de cualquier otra empresa? Si sí, falta personalidad.
- **Test de los 3 adjetivos**: mostrar el diseño y preguntar si transmite los 3 adjetivos del paso 1.
