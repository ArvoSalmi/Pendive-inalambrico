# Pendrive inalámbrico

Compartí archivos de cualquier tipo y notas entre **Windows y Android** por tu red local, sin cuentas ni almacenamiento en la nube. Interfaz nativa y oscura, vinculación por QR y conexión cifrada.

**Versión: 0.5.0.**

## Descargar

- **[Descargar para Windows · x64](https://github.com/ArvoSalmi/Pendive-inalambrico/releases/latest/download/Pendrive-Windows-x64.zip)**
- **[Descargar para Android · APK](https://github.com/ArvoSalmi/Pendive-inalambrico/releases/latest/download/Pendrive-Android.apk)**
- [Novedades y versiones anteriores](https://github.com/ArvoSalmi/Pendive-inalambrico/releases)

Requisitos: Windows 10/11 x64; Android 6.0 o posterior (API 23+). PC y celular en la misma red; la PC puede usar Ethernet. Algunas redes de invitados aíslan los equipos. Internet solo es necesario para descargar o buscar actualizaciones.

## Instalación y primeros pasos

**Windows:** extraé el ZIP completo en una carpeta donde puedas escribir y abrí `PendriveInalambrico.exe`. Es portátil e incluye el runtime. Windows puede mostrar el aviso de editor no reconocido: el ejecutable no tiene certificado comercial Authenticode. No abras puertos del router; si el firewall lo solicita, permití el uso en tu red privada.

**Android:** abrí el APK y confirmá la instalación desde el instalador del sistema. Android puede pedir autorizar la instalación desde la aplicación que abre el archivo. Si ya usabas Pendrive, instalá encima: **no desinstales ni borres datos**.

Abrí ambas apps, mostrá el QR de Windows y escanealo desde Android o ingresá la conexión manual. El QR es privado y temporal. Después de vincular, el permiso se conserva al reiniciar. Enviá archivos o publicá notas desde las secciones correspondientes.

Desde 0.4.0 se conserva la identidad de vinculación. Al pasar desde 0.3.0 o anterior hace falta un nuevo QR inicial. Solo puede haber un equipo activo por servidor; el historial y notas actuales son comunes al equipo que actives. Mantené Android abierto durante transferencias; todavía no hay reanudación automática ni servicio de fondo.

## Cómo actualizar

Desde **0.5.0**, tocá **Actualizar** en Windows o **Actualizar aplicación** en Android. El botón comprueba el canal estable y muestra si estás al día, hay una versión disponible o ocurrió un error que podés reintentar. Descargar e instalar son acciones explícitas.

- Windows descarga, verifica y ofrece **Instalar y reiniciar**. Cerrá las transferencias antes. Conserva el ejecutable anterior en la caché de recuperación dentro de `%LOCALAPPDATA%\PendriveInalambrico\Updates`.
- Android verifica el APK y su firma antes de abrir el instalador del sistema; confirmá allí. Si pide permiso de instalación, habilitalo para Pendrive y volvé a tocar Instalar.
- Las versiones anteriores a 0.5.0 necesitan esta primera actualización manual desde los enlaces superiores. Luego queda disponible el botón.
- Un APK con firma diferente no se instala encima. La app lo explica y no intenta desinstalar ni borrar datos. 0.5.0 conserva el certificado utilizado por el APK de prueba 0.4.0; se compila como release, sin depuración. No cambies de procedencia de APK sin verificar compatibilidad.

El canal usa metadatos firmados RSA y SHA-256 de los paquetes. Windows ejecuta un aplicador incluido en la app, no código descargado de una rama. La firma comercial de Windows y la firma del canal son mecanismos distintos.

También podés actualizar manualmente: cerrá Pendrive en Windows y reemplazá su ejecutable por el del ZIP; en Android abrí el nuevo APK sin desinstalar. Se conservan archivos, notas, configuración y vínculos. Elegir otra carpeta de recibidos afecta a los archivos nuevos; no mueve copias anteriores.

## Datos y soporte

Archivos y notas viajan entre tus equipos por la red local. El comprobador de actualizaciones solicita a GitHub únicamente metadatos y paquetes públicos; no envía archivos, notas, QR ni credenciales de vinculación. No hay comprobaciones automáticas al iniciar ni instalación silenciosa.

Reportá problemas en [Issues](https://github.com/ArvoSalmi/Pendive-inalambrico/issues), indicando plataforma y versión, sin compartir QR, claves ni archivos personales. Este repositorio distribuye paquetes, documentación y metadatos; no contiene el código fuente privado ni claves de firma.

## Canal para integraciones

Los enlaces de descarga de arriba siempre apuntan al Release estable vigente. Las URLs de metadatos son [update.json](https://github.com/ArvoSalmi/Pendive-inalambrico/releases/latest/download/update.json) y [update.sig](https://github.com/ArvoSalmi/Pendive-inalambrico/releases/latest/download/update.sig). La clave pública se incluye en `update-public-key.pem`; las apps ya llevan su copia fijada. Los archivos de cada versión quedan en Releases, sin carpetas de binarios en la rama principal.
