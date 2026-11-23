# BULL-RED — Catálogo de suplementos deportivos

Proyecto frontend demostrativo construido con HTML5, CSS3 y JavaScript puro. No requiere frameworks ni backend para explorar el catálogo.

## Cómo ejecutar

1. Descomprime `BULL-RED.zip`.
2. Abre la carpeta con Visual Studio Code.
3. Ejecuta `index.html` con Live Server o sirve la carpeta desde Apache/XAMPP.
4. Para probar la instalación PWA y el Service Worker, utiliza `localhost` o HTTPS. Abrir el archivo directamente con `file://` no activa el Service Worker.

## Funciones incluidas

- Navegación por pantallas sin scroll en el layout principal.
- Catálogo con búsqueda, filtros, ordenamiento y paginación.
- Detalle de producto en ventana modal.
- Favoritos y comparador con LocalStorage.
- Modo claro y oscuro.
- Contacto que prepara un mensaje de WhatsApp cuando se configura el número.
- Indicador online/offline.
- PWA y caché offline de archivos principales.
- Diseño responsive y soporte para `prefers-reduced-motion`.

## Precios de referencia

Los precios del archivo `js/data.js` son referencias observadas en publicaciones online de comercios bolivianos durante la preparación del prototipo. No son precios propios de BULL-RED, no garantizan stock y pueden cambiar. Verifica presentación, sabor, marca, disponibilidad y precio final con el vendedor.

Fuentes consultadas:
- Suplementapp Bolivia — creatinas: https://suplementappbolivia.com/?product_cat=creatinas
- Suplementapp Bolivia — suplementos: https://suplementappbolivia.com/?product_cat=suplementos
- Suplementapp Bolivia — Nutrex Research: https://suplementappbolivia.com/?product_brand=nutrex-research
- Suplementapp Bolivia — Creatine Monohydrate Micronized: https://suplementappbolivia.com/?product=creatine-monohydrate-micronized
- Esto es Fitness Bolivia — promociones: https://www.estoesfitessbolivia.online/categoria-producto/promociones/
- Master Fitness Club — creatinas: https://mfc.com.bo/collections/creatina
- Atlantis Pharma — ProSupps Creatine: https://atlantispharma.com.bo/product/creatine-monohydrate-nuevo-aumenta-la-fuerzaresistencia-y-rendimiento-fisico/

Los productos son ejemplos de artículos listados por esos comercios; no implica que BULL-RED los tenga en inventario ni que exista afiliación con esas tiendas o marcas.

## Configurar WhatsApp

En `js/app.js`, busca `const CONFIG=window.BULL_RED_CONFIG||{whatsapp:""};`. Reemplaza el valor vacío por el número internacional sin `+`, por ejemplo `5917XXXXXXXX`. También puedes configurar perfiles sociales en la sección de contacto cuando se disponga de los enlaces reales.

## Personalizar

- Productos y precios: `js/data.js`
- Colores y diseño: `css/styles.css`
- Funcionalidad: `js/app.js`
- Nombre, descripción e instalación: `manifest.json`
- Caché: `sw.js`

## Nota técnica sobre cero scrolling

La interfaz principal utiliza `overflow:hidden` y distribuye el contenido según el viewport. En pantallas pequeñas, la cantidad de tarjetas visibles se reduce y el catálogo usa paginación. El modal de detalle y formularios pueden requerir ajuste si se agregan muchos campos o contenido extenso. Comprueba los dispositivos objetivo antes de publicar.
