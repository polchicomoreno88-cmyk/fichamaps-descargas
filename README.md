# FICHAMAPS · Descargas del piloto Android

[Descargar FICHAMAPS para Android](https://astra-fichajes-piloto.web.app/instalar.html)

- Versión actual: **1.4-piloto (6)**.
- Archivo: `fichamaps-trabajador-1.4-piloto.apk`.
- Paquete Android: `es.astra.piloto`.
- Tamaño: 307773 bytes.
- SHA-256: `425d5787b4b783544aaa273d8a37150a0980704eaef4c5e293488d365b0949e1`.

Esta versión corrige la carga de dos módulos en Android que impedía mostrar el modo de fichaje y los controles de permisos. Se ha reproducido el fallo con los archivos del APK 1.3 y verificado la corrección con los módulos públicos reales, sin iniciar sesión ni crear fichajes.

Desde 1.3, abre FICHAMAPS y pulsa «Actualizar FICHAMAPS». Android solicita confirmar la instalación y puede pedir una primera autorización para instalar desde FICHAMAPS. Desde versiones anteriores, descarga el APK, ábrelo y confirma la actualización. Conserva la instalación anterior: no desinstales ni borres datos.

Después de actualizar, abre «Mi jornada» y pulsa «Activar permisos del móvil». Revisa notificaciones, ubicación y el modo de fichaje; «Probar un aviso» no crea fichajes. La ubicación se comprueba dentro de los márgenes configurados. La salida requiere confirmación: alejarse de una obra no cierra la jornada.

Es un piloto. Se han verificado compilación, firma, arranque en un contexto equivalente al de importación de WebView y recorridos con datos ficticios. La validación física de permisos, notificaciones, ubicación y segundo plano en el OPPO sigue pendiente. Las versiones anteriores se conservan.
