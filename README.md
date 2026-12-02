# MecaTrack — sitio web interactivo

Proyecto académico de TECSUP Arequipa. Landing page responsiva con HTML5, CSS3, JavaScript y WebGL nativo; funciona sin dependencias, APIs, CDN ni conexión a internet.

## Probar en Windows
1. Extrae el ZIP completo.
2. Abre la carpeta `MecaTrack_Web` en Visual Studio Code.
3. Abre una terminal (Terminal > Nueva terminal).
4. Ejecuta `npm start` (requiere Node.js 18 o superior; no requiere `npm install`).
5. Abre **http://localhost:4173** en Chrome o Edge.
6. Pulsa Ctrl+C en la terminal para detener el servidor.

Alternativa: abre `index.html` directamente o utiliza Live Server de VS Code. No necesitas instalar ninguna librería. Para cambiar el puerto en PowerShell: `$env:PORT=8080; npm start`.

## Publicar en Vercel
El sitio es estático y `vercel.json` configura la raíz del proyecto como salida, sin ejecutar el servidor local `server.js`. En Vercel, conecta este repositorio y confirma que **Root Directory** sea la raíz del repositorio. Después de cada push a `main`, Vercel debería generar un nuevo despliegue.

## Funciones
- Landing responsive, navegación, animaciones de desplazamiento y microinteracciones.
- Visor 3D WebGL: arrastre, zoom, giro automático, cubierta separada, selección de componentes y reinicio. Las flechas y +/- permiten manejarlo con teclado. En escritorio, usa la rueda cuando el visor tiene el foco. Si WebGL no está disponible, se activa automáticamente un visor alternativo con transformaciones CSS 3D.
- Simulador de vibraciones: curva dinámica, intensidad, tres escenarios, pausa y reinicio. Los valores ADC son simulados y los umbrales ilustrativos corresponden al perfil técnico (0–800, 801–1800, 1801–4095). No es un diagnóstico ni se conecta a hardware.
- Galería de fotografías y pantallas originales con ampliación.
- Modelo comercial propuesto: S/150 B2C y S/100 B2B.
- Formulario que descarga un borrador de consulta TXT. No envía correo ni guarda datos en servidor.
- Preferencias de movimiento reducido y navegación por teclado.

## Estructura
- index.html: contenido y estructura.
- styles.css: sistema visual y animaciones.
- js/app.js: simulador, galería, formulario y navegación.
- js/model.js: motor de visualización 3D WebGL.
- assets/: imágenes WebP y logotipo SVG.
- server.js: servidor local Node.js.
- package.json: comandos del proyecto.

## Fuentes y alcance
Fotografías del circuito y carcasa, modelo Blender y capturas de aplicación: perfil `Proyecto Innovacion - Mecatrack(1).pdf` (2025), figuras 04, 07, 08, 11–15. `hero.webp`: ilustración conceptual de `MecaTrack_PESTEL_Gantt_Actualizado.pptx`. `fleet.webp`: ilustración conceptual del Laboratorio 13. Logotipo de la web y geometría 3D: rediseño conceptual propio, no CAD industrial. Textos y precios: perfil e informe final, laboratorios 2026. Los precios no implican disponibilidad ni ventas confirmadas. Historial y estadísticas se muestran como interfaces documentadas; persistencia pendiente de verificar.

No se incluyen backend comercial, pasarela de pago, login, conexión Bluetooth real, modelo predictivo ni envío de mensajes. Para una publicación comercial se deben implementar los servicios requeridos, confirmar datos de contacto, disponibilidad y términos de privacidad, y auditar seguridad y compatibilidad.

## Comprobaciones
Sintaxis JavaScript y respuesta HTTP local verificadas. En un navegador de pruebas se comprobó el visor CSS 3D alternativo, el simulador, la navegación móvil, la galería y la descarga de consulta, sin errores JavaScript ni desbordamiento horizontal. El entorno de pruebas bloqueó la navegación local y la disponibilidad de WebGL, por lo que la prueba visual se realizó con una copia cargada en memoria; queda por comprobar el motor WebGL en el equipo de destino.
