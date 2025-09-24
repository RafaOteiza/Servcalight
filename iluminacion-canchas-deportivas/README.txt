Servcalight  Iluminación Deportiva (HTML/CSS/JS)
=================================================

Contenido:
- index.html        -> Página única lista para subir a hosting.
- /images/          -> Coloca aquí tus imágenes (exportadas de la PPT u otras).
- .htaccess         -> Caché/compresión básica (opcional según hosting Apache).

Pasos rápidos:
1) Reemplaza el número de WhatsApp en index.html:
   Buscar: 569XXXXXXXX
   Reemplazar: TU_NÚMERO (en wa.me va sin +, ej: 56912345678)

2) Sube tus imágenes a /images con estos nombres o ajusta rutas en index.html:
   - cancha-plep.jpg
   - futbol.jpg
   - padel.jpg
   - basket.jpg
   - comparativa-plep-led.jpg
   - la-serena.jpg
   - tigres.jpg
   - celaya.jpg

*Si faltan imágenes, la página NO se cae: hay fallback automático.*

3) Subir a hosting:
   - Sube el ZIP y descomprímelo en el admin de archivos (cPanel) o vía SFTP/FTP.

4) Verificación:
   - El botón Solicita tu Estudio Gratis hace scroll a Contacto.
   - El FAB de WhatsApp abre wa.me con tu número real.
   - En Tests visuales se ven recuadros grises si faltan imágenes (fallback ok).

Formulario:
- Usa preventDefault + alert (demo). En producción, integra con Formspree, endpoint propio o servicio del hosting.

Notas:
- .htaccess requiere Apache (mod_expires, mod_deflate, mod_headers).
