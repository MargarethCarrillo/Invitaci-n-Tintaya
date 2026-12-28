# Invitación interactiva Tintaya

## Publicar en GitHub Pages
1. Sube `index.html` y la carpeta `assets/` a la raíz de un repositorio de GitHub.
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, elige `main` y `/ (root)`.
4. Abre la URL de GitHub Pages que te entregue GitHub.

## Variables por URL
Ejemplo:
`https://TU-USUARIO.github.io/TU-REPO/?nombre=Ana%20Pérez&empresa=Comercial%20ABC&anios=3&pedidos=28&producto=Vidrio%20templado&desde=2023`

Variables:
- `nombre`
- `empresa`
- `anios`
- `pedidos`
- `producto`
- `desde` (opcional; por defecto se calcula como año actual menos años juntos)
- `confirmar` (opcional; URL externa donde recibes la confirmación)

El botón **Confirmar asistencia** abre la URL indicada en `confirmar` y agrega todos los datos más `respuesta=confirmar`. Si no indicas `confirmar`, vuelve a la misma página con esos parámetros y `respuesta=confirmar`.

## Nota sobre las imágenes
Las tres imágenes originales se conservan como fondos. El HTML coloca tarjetas claras con los campos dinámicos encima de las zonas de datos para sustituir visualmente los textos personalizados que ya aparecen en los diseños originales.
