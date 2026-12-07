# WEAR FIT 1 · LÉEME ANTES DE INSTALAR

**Project Beyond v3 · DiegOS Studio · 7 de diciembre de 2026**

Wear Fit lleva a la **Samsung Galaxy Fit3** un nuevo cajón de aplicaciones, controles rápidos y notificaciones, además de apps para ver fotos, escribir, jugar y controlar la cámara del teléfono. Toma como referencia la navegación de Wear OS y One UI Watch y la adapta a la pantalla rectangular y al firmware original de la Fit3. Es un proyecto independiente de DiegOS Studio.

## Compatibilidad y archivos

| Componente | Requisito o archivo |
| --- | --- |
| **Reloj** | Samsung Galaxy Fit3 **SM-R390** con firmware base **R390XXU0AZA3** |
| **Firmware Wear Fit 1** | `WEARFIT-for-fit3.bin` |
| **Beyond Bridge** | `BeyondBridge-v1.apk` · versión interna **0.11** · Android **8.0 o superior** en teléfonos **ARM64** |

Instala el **BIN** en el reloj. El **APK** se instala en el teléfono y hace falta para sincronizar WhatsApp, transferir fotos desde Android y usar el visor de Cámara remota.

| Archivo | SHA-256 |
| --- | --- |
| `WEARFIT-for-fit3.bin` | `eec2c00494ba10f5ad1b581af1253a70a6dd365f47cd5eaecb8d47e6c067c8e8` |
| `BeyondBridge-v1.apk` | `728acf1086b1a93b4ea242b94438a22b329b6bf732bd263bd1fbcd5cdc5f96a8` |

## Qué incluye Wear Fit 1

| Función | Qué puedes hacer |
| --- | --- |
| **Arranque y bienvenida** | Ver la animación de Wear Fit y recorrer cinco pantallas con las novedades la primera vez que aparece la carátula tras actualizar. Puedes avanzar o saltar el recorrido. |
| **Cajón de aplicaciones** | Deslizar desde la carátula hacia arriba para ver las apps del sistema y las de Wear Fit en una sola lista. La apertura circular parte del punto que tocas y difumina el cajón alrededor. |
| **Centro de control** | Deslizar hacia abajo para ajustar el brillo y acceder a modos como Vibrar, No molestar, Sueño y Teatro. El panel incluye páginas de controles, hora, batería e indicadores de conexión. |
| **Notificaciones** | Deslizar hacia la derecha para leer las tarjetas con icono, origen y hora. Toca una tarjeta para ver el detalle y usa **Responder** cuando el aviso lo permita. **Más avisos** o el botón superior derecho abren la bandeja original. |
| **Cámara remota** | Abrir desde la Fit3 un visor en color de la cámara trasera del teléfono. Puedes encuadrarte desde la muñeca y tomar la foto con un temporizador de tres segundos. La foto se guarda en el teléfono. |
| **Galería** | Ver hasta **24 fotos** con su encuadre completo. El doble toque alterna entre el tamaño original, **2×** y **3×**. Desliza a izquierda o derecha para cambiar de foto, o arrastra en vertical o diagonal para recorrer la imagen ampliada. |
| **WhatsApp** | Leer hasta cinco conversaciones recientes y enviar mensajes desde el reloj. El chat más reciente admite hasta **20 mensajes**. La app muestra fotos de perfil cuando están disponibles e incluye emojis y stickers estáticos recientes. |
| **Notas y teclado QWERTY** | Crear, editar y borrar hasta **seis notas** guardadas en el reloj. El teclado con el diseño de Wear Fit también se usa para escribir en WhatsApp y responder a los avisos compatibles. |
| **Órbita Rota** | Jugar **diez niveles originales**. Los portales alternan entre el personaje de salto, la nave, la onda y la rueda. El progreso se guarda en la Fit3. |

En **Información de software** puedes comprobar **Project Beyond v3** y **Wear Fit 1** junto a la versión base.

## Antes de instalar

1. Comprueba que el modelo y el firmware base coincidan con los de esta publicación.
2. Carga el reloj al menos al **50 %**. Guarda copias de tus fotos y otros datos importantes.
3. Ten a mano el firmware original de tu modelo y un procedimiento de recuperación que ya hayas verificado. Restablecer de fábrica borra datos y emparejamientos, y la recuperación del firmware original requiere su propio procedimiento. [Guía de instalación y recuperación](https://github.com/Diegoxde/project-beyond/blob/main/docs/INSTALACION.md)
4. Descarga los archivos de la publicación oficial y comprueba su SHA-256. [Publicaciones de Project Beyond](https://github.com/Diegoxde/project-beyond/releases)
5. Instala el BIN con un flasher compatible y sigue las instrucciones de su autor. Mantén la conexión y deja que termine antes de volver a usar el reloj. [fit3-flasher de yuriyurin](https://github.com/yuriyurin/fit3-flasher)

Si vienes de otra versión modificada, comprueba la compatibilidad de esa actualización antes de flashear. Una instalación fallida o interrumpida puede causar pérdida de datos o dejar el reloj bloqueado.

## Cómo usar Beyond Bridge

Instala el APK, abre Beyond Bridge y comprueba que la Fit3 esté emparejada por Bluetooth. Concede los permisos que pida cada función.

### Cámara remota

1. En Beyond Bridge, entra en **Cámara remota → Activar apertura desde la Fit3** y confirma la asociación del reloj en Android. Esto se configura una vez.
2. Con el teléfono desbloqueado, abre **Cámara** desde el cajón de la Fit3. Beyond Bridge abrirá el visor en el teléfono y enviará la vista previa al reloj.
3. Encuadra y pulsa el disparador en el reloj. La cuenta atrás dura **tres segundos** y la foto aparecerá en la galería del teléfono.

La vista previa utiliza imágenes de baja resolución por Bluetooth y su cadencia depende de la conexión. Si Android impide la apertura directa, abre el visor desde la notificación de Beyond Bridge o usa **Iniciar visor** en el teléfono. El botón **Original** abre el disparador de Samsung cuando está disponible para tu teléfono.

### WhatsApp

1. En Beyond Bridge, abre **WhatsApp**, escribe tu número con el prefijo del país y toca **Generar código**.
2. En WhatsApp, entra en **Dispositivos vinculados → Vincular un dispositivo → Vincular con número de teléfono** e introduce el código. Si necesitas ver ambas apps al mismo tiempo, puedes usar pantalla dividida.
3. Vuelve a Beyond Bridge, toca **Activar sincronización** y elige tu Fit3. Abre **WhatsApp** en el cajón del reloj para leer y responder.

La sincronización funciona en segundo plano con el servicio activo, Bluetooth, conexión a Internet en el teléfono y la sesión vinculada. El historial depende de los mensajes que WhatsApp entregue a la sesión. Puedes detener la sincronización desde Beyond Bridge. [Ayuda de WhatsApp para vincular por número](https://faq.whatsapp.com/1324084875126592)

### Transferir fotos

Abre **Beyond Bridge → Galería → Elegir fotos → Enviar a la Fit3**. Espera a que termine la transferencia y abre **Galería** en el reloj. Si la Galería ya estaba abierta, vuelve a entrar para que lea la lista nueva.

## Si algo falla

- **El visor tarda o se congela.** Comprueba Bluetooth, el permiso de cámara y el estado del servicio en Beyond Bridge. Cuando el reloj deja de recibir imágenes, muestra un aviso de conexión.
- **Un aviso aparece sin acción de respuesta.** Abre su detalle o consulta la bandeja original. Las respuestas dependen del tipo de notificación y de la app que la envió.
- **WhatsApp deja de actualizarse.** Comprueba que la sesión siga vinculada y que la sincronización esté activa. Verifica también Internet y Bluetooth en el teléfono.
- **El reloj se bloquea o se reinicia.** Registra qué pantalla o gesto provocó el fallo y qué archivos instalaste. Para una instalación interrumpida, usa el procedimiento de recuperación comprobado para tu unidad. [Reportar un problema en GitHub](https://github.com/Diegoxde/project-beyond/issues)

Se verificó la integridad de los archivos y se probaron en emulación la navegación, las notificaciones y el arranque. El comportamiento del visor, el ritmo de actualización y la sincronización pueden variar con el reloj, el teléfono y la versión de Android.

## Créditos

- **DiegOS Studio** — desarrollo de Project Beyond, Wear Fit y Beyond Bridge.
- **Musicalista** — FreeMyFit3, proyecto base y referencia. [FreeMyFit3](https://github.com/Musicalista/freemyfit3)
- **yuriyurin** — autor de la herramienta externa de instalación. [fit3-flasher](https://github.com/yuriyurin/fit3-flasher)
- **LVGL** — biblioteca gráfica. [LVGL](https://github.com/lvgl/lvgl)
- **Roy Ashbrook** — parte de la lógica de plataformas de Órbita Rota se adaptó de Cube Dash, bajo licencia MIT. [Cube Dash](https://github.com/royashbrook/clonedash/tree/1dc6745054e94797a7fd9ac461419371adfbc1d2)
- **whatsmeow y Noto Emoji** — biblioteca de vinculación de WhatsApp y arte de emojis. [whatsmeow](https://github.com/tulir/whatsmeow) · [Noto Emoji](https://github.com/googlefonts/noto-emoji)

Wear Fit se distribuye como una modificación experimental. Haz copias de seguridad, comprueba la compatibilidad y conserva un método de recuperación antes de instalar.
