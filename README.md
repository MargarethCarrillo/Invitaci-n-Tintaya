# Invitación web: inauguración de la nueva sede TINTAYA

Invitación vertical interactiva de tres pantallas. HTML, CSS y JavaScript puro, sin backend ni compilación.

```
index.html     La invitación completa
assets/        Fondo, logo, fachada, favicon, vista previa y fuentes
README.md
```

## Publicar

Sube `index.html`, `assets/` y `README.md` a la raíz del repositorio, reemplazando lo anterior. En **Settings > Pages** debe estar la rama `main` y la carpeta `/ (root)`.

Publicada en: https://margarethcarrillo.github.io/Invitaci-n-Tintaya/

## Formato del enlace

```
https://margarethcarrillo.github.io/Invitaci-n-Tintaya/?NOMBRE_EMPRESA_AÑO
```

Son tres datos, siempre en ese orden y sin nombres de parámetros. El Excel los genera solo.

| Dato | En el enlace |
|---|---|
| Espacio | `+` |
| á é í ó ú ñ ü | `!a` `!e` `!i` `!o` `!u` `!n` `!w` |
| Á É Í Ó Ú Ñ Ü | `!A` `!E` `!I` `!O` `!U` `!N` `!W` |
| `&`, `_` y `!` | `!y`, `!g` y `!1` |
| E.I.R.L., S.A.C., S.R.L., S.A. | `!2`, `!3`, `!4`, `!5` |
| Año | 2 cifras: `22` = 2022, `98` = 1998. `0` = sin año |
| Otros símbolos | Codificación estándar `%XX` |

**Ejemplo:** Miguel Rosas Valdivia, Importaciones y Servicios San Isidro E.I.R.L., desde 2022

```
https://margarethcarrillo.github.io/Invitaci-n-Tintaya/?Miguel+Rosas+Valdivia&Importaciones+y+Servicios+San+Isidro+!2_22
```

- Los años juntos se calculan contando también el año de inicio: desde 2024 son 3 (2024, 2025 y 2026).
- Sin empresa o sin año, ese dato se oculta. Sin ningún dato, se muestran guiones y `0`.
- Funciona también con acortadores que reescriben la URL. Si usas uno, pon su dirección en la pestaña Configuración del Excel.
- Los enlaces anteriores (`?Nombre&Empresa&Año` y `?nombre=…&empresa=…&desde=…`) siguen abriendo.

## Configuración

En `index.html`, bloque `CONFIG`: número de WhatsApp, mensaje, fecha, hora, lugar y años del evento.

**Si cambias de usuario, repositorio o dominio**, actualiza la dirección de `assets/preview.jpg` al inicio de `index.html` (2 líneas) y la URL en la pestaña Configuración del Excel.

## Privacidad

Los datos del cliente viajan en el enlace: cualquiera que lo tenga puede verlos. No subas el Excel a un repositorio público.
