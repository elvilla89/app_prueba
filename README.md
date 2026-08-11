# Caterine Mejía - App PWA

Este paquete convierte la tarjeta HTML en una Progressive Web App instalable en Android y iOS.

## Publicar en Cloudflare Pages
1. Sube el contenido de esta carpeta a un proyecto de Cloudflare Pages.
2. No requiere comando de compilación.
3. El directorio de salida es la raíz del proyecto.
4. Usa siempre HTTPS (Cloudflare Pages lo hace automáticamente).

## Instalar en Android
Abre la URL en Chrome > menú > Instalar aplicación / Añadir a pantalla de inicio.

## Instalar en iPhone/iPad
Abre la URL en Safari > Compartir > Añadir a pantalla de inicio.

## Nota sobre APK e IPA
Esta versión es una PWA, no un binario APK/IPA. Para Play Store/App Store hay que envolverla como app nativa y firmarla con las cuentas/certificados correspondientes.


## Pantalla completa en móvil
La interfaz está configurada para ocupar todo el ancho y al menos el 100% de la altura visible del móvil (`100dvh`). Al instalarla como PWA, Android usará modo `fullscreen`. En iPhone/iPad se abrirá como app desde la pantalla de inicio; iOS puede conservar la barra de estado del sistema. Al abrir `index.html` directamente en un navegador normal, la barra del navegador no puede ocultarse automáticamente por restricciones del propio navegador.
