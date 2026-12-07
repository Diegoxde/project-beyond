# Instalación y recuperación de Wear Fit 1

Wear Fit 1 está destinado a la **Samsung Galaxy Fit3 SM-R390** con firmware base **R390XXU0AZA3**. Una instalación fallida puede causar pérdida de datos o bloquear el dispositivo.

## Instalar Wear Fit

1. Comprueba el modelo y la versión base del reloj en **Ajustes → Acerca del dispositivo → Información de software**.
2. Carga el reloj al menos al **50 %**, guarda tus fotos y datos importantes y comprueba que puedes recuperar el firmware original de tu unidad. Si vienes de otra versión modificada, confirma que la ruta de actualización sea compatible. [Seguridad y recuperación](./SEGURIDAD-Y-RECUPERACION.md)
3. Descarga la publicación de Wear Fit 1, extrae `WEARFIT-for-fit3.bin` y contrasta su SHA-256 con el léeme. [Publicación de Wear Fit 1](https://github.com/Diegoxde/project-beyond/releases/tag/3.0.0) · [SHA-256](../LEEME-ANTES-DE-INSTALAR.md#compatibilidad-y-archivos)
4. Abre el flasher compatible y sigue sus instrucciones. Cierra las apps que ocupen el enlace Bluetooth durante la instalación. Comprueba que eliges `WEARFIT-for-fit3.bin` y deja terminar la transferencia antes de desconectar el reloj. [fit3-flasher de yuriyurin](https://github.com/yuriyurin/fit3-flasher)
5. Comprueba que la carátula aparece y que **Información de software** muestra **Project Beyond v3** y **Wear Fit 1**.

## Instalar Beyond Bridge

Instala `BeyondBridge-v1.apk` en tu teléfono **ARM64 con Android 8.0 o superior**. En el léeme se explica cómo vincular WhatsApp, transferir fotos y activar la apertura de Cámara remota desde la Fit3. [Configurar Beyond Bridge](../LEEME-ANTES-DE-INSTALAR.md#cómo-usar-beyond-bridge)

## Si la instalación falla

Guarda el mensaje del flasher y verifica el archivo, el modelo, la versión base y la conexión antes de volver a intentar. Si el reloj queda bloqueado, usa un método de recuperación que hayas comprobado para tu unidad. Restablecer de fábrica borra datos y emparejamientos. Volver al firmware original requiere su propio procedimiento.

Evita los comandos `FORMAT`, `SHIPMODE` y `DELLBTADDR`. [Reportar un problema](https://github.com/Diegoxde/project-beyond/issues)