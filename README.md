# Invitación web: inauguración de la nueva sede TINTAYA

Invitación vertical interactiva de tres pantallas. Es HTML, CSS y JavaScript puro: no requiere backend, instalación ni compilación.

```
index.html     La invitación completa
assets/        Fondo, logo, fachada, favicon, imagen de vista previa y fuentes
README.md
```

## Antes de publicar

1. **WhatsApp:** en `index.html`, busca `PASO 2` y escribe el número en `whatsapp: ''`, con código de país (ejemplo: `'51987654321'`). Si queda vacío, el botón abre WhatsApp con el mensaje listo, pero pide elegir el contacto.
2. **Vista previa del enlace:** busca `PASO 1` y reemplaza `https://TU-USUARIO.github.io/TU-REPOSITORIO` por tu dirección real. Aparece 2 veces. WhatsApp necesita la dirección completa para mostrar el logo.

## Publicar en GitHub Pages

1. Crea un repositorio y sube `index.html`, `assets/` y `README.md` a la raíz.
2. Ve a **Settings > Pages**, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
3. En unos minutos estará en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.

## Parámetros de la URL

| Parámetro | Qué cambia | Ejemplo |
|---|---|---|
| `nombre` | Nombre del cliente | `Miguel Rosas Valdivia` |
| `empresa` | Razón social. Usa `\|` para elegir dónde se corta la línea | `Importaciones y Servicios San Isidro E.I.R.L.` |
| `desde` | Año desde el que es cliente | `2022` |
| `anios` | Años juntos. Si se omite, se calcula: `anio` menos `desde` | `4` |
| `pedidos` | Pedidos realizados | `35` |
| `producto` | Producto favorito. Varios, separados por comas | `Vidrio templado` |
| `wa` | Número que recibe la confirmación (reemplaza al configurado) | `51987654321` |
| `mensaje` | Mensaje de WhatsApp. Acepta `{nombre}`, `{empresa}`, `{fecha}`, `{hora}`, `{lugar}`, etc. | `Hola, soy {nombre} y confirmo` |
| `fecha` | Fecha del evento | `Sábado 09 de enero` |
| `hora` | Hora | `4:00 PM.` |
| `lugar` | Dirección | `Calle Dos de Mayo N°709` |
| `anio` | Año de "Lo que construimos juntos este…" | `2026` |
| `inauguracion` | Año de "Inauguración - …" | `2027` |

- Si el enlace no trae ningún dato del cliente, se muestran guiones en nombre, empresa y producto, y `0` en los números (editable en `CONFIG.vacio`). Los datos del evento se mantienen.
- Si trae solo algunos, los bloques que falten se ocultan (el nombre muestra guiones).
- Los textos largos se reducen solos para caber en su espacio.
- Los espacios se escriben `%20` o `+`. El símbolo `&` dentro de un nombre se escribe `%26`.

## Ejemplo

```
https://TU-USUARIO.github.io/TU-REPOSITORIO/?nombre=Miguel%20Rosas%20Valdivia&empresa=Importaciones%20y%20Servicios%20San%20Isidro%20E.I.R.L.&desde=2022&anios=4&pedidos=35&producto=Vidrio%20templado
```

**Muchos enlaces desde Excel** (nombre en A2, empresa en B2, desde en C2, pedidos en D2, producto en E2):

```
="https://TU-USUARIO.github.io/TU-REPOSITORIO/?nombre="&URLCODIF(A2)&"&empresa="&URLCODIF(B2)&"&desde="&C2&"&pedidos="&D2&"&producto="&URLCODIF(E2)
```

En Excel en inglés y en Google Sheets la función es `ENCODEURL`. Si tu Excel separa con punto y coma, la fórmula no cambia.

## Navegación

Botones, deslizar con el dedo, arrastrar con el mouse, flechas del teclado y botón "atrás" del navegador.

## Privacidad

Los datos del cliente viajan en el enlace: cualquiera que lo tenga puede verlos. La página pide a los buscadores que no la indexen.
