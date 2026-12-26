# Web de Slot Lab Evo

Web de presentación del mando Slot Lab Evo, servida con GitHub Pages.

## Archivos

- `index.html`: la página completa (estilos y código dentro, sin dependencias salvo las fuentes de Google).
- `img/logo.png`, `img/icono-512.png`: icono de la app (logo, favicon y vista previa al compartir).
- `img/mando-portada.jpg`: foto principal del mando (**pendiente**). Mientras no exista, la portada enseña un hueco con el nombre del archivo.
- `.nojekyll`: para que GitHub Pages sirva los archivos tal cual.
- `CNAME`: dominio propio (se crea al configurarlo, ver abajo).

## Publicar en GitHub Pages

1. Crear un repositorio público en GitHub (por ejemplo `slotlab-web`) y subir el contenido de esta carpeta a la rama `main`.
2. En el repositorio: Settings → Pages → Source: «Deploy from a branch», rama `main`, carpeta `/ (root)`.
3. Dominio propio: en Settings → Pages → Custom domain, escribir el dominio. GitHub crea el archivo `CNAME`.
4. En el proveedor del dominio:
   - Subdominio (`www.tudominio.com`): registro CNAME a `<usuario>.github.io`.
   - Dominio raíz (`tudominio.com`): registros A a `185.199.108.153`, `185.199.109.153`, `185.199.110.153` y `185.199.111.153`.
5. Verificar el dominio en la cuenta de GitHub (Settings → Pages → Verified domains) y marcar «Enforce HTTPS» cuando el certificado esté listo.

## Pendiente

- Foto de portada (`img/mando-portada.jpg`, formato 4:3).
- Enlace de descarga de la app Android (ahora «Próximamente»). La app de PC ya enlaza a `apps/SlotLabControl.exe` del repo público de firmware (nombre fijo, no cambia entre versiones).
