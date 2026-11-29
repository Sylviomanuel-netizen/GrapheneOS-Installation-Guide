# BLACKARCH OPS | Guía de instalación de GrapheneOS

<p align="center">
  <img alt="GrapheneOS" src="https://img.shields.io/badge/GrapheneOS-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=grapheneos">
  <img alt="Android" src="https://img.shields.io/badge/Android-101015?style=for-the-badge&amp;logo=android&amp;logoColor=E82127">
  <img alt="Google Pixel" src="https://img.shields.io/badge/Google_Pixel-101015?style=for-the-badge&amp;logo=google&amp;logoColor=E82127">
  <img alt="Chromium" src="https://img.shields.io/badge/Chromium-101015?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=E82127">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
  <img alt="WebUSB" src="https://img.shields.io/badge/WebUSB-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMjFWM20tMyAzIDMtMyAzIDNNMTIgMTNsLTYtM1Y2bTYgMTEgNi0zdi00Ii8%2BPGNpcmNsZSBjeD0iNiIgY3k9IjQiIHI9IjIiLz48cmVjdCB4PSIxNiIgeT0iNiIgd2lkdGg9IjQiIGhlaWdodD0iNCIvPjwvc3ZnPg%3D%3D">
</p>

[English](README.md)

Guía educativa independiente. No afiliada a GrapheneOS.

**Advertencia:** desbloquear, instalar y volver a bloquear el bootloader elimina los datos. Haz una copia de seguridad verificable antes de empezar.

1. Comprueba que tu Pixel sea compatible y permita desbloqueo OEM.
2. Prepara un navegador y sistema compatibles según la [guía oficial](https://grapheneos.org/install/web). Usa una conexión USB directa y evita el modo incógnito.
3. En Ajustes, activa las opciones de desarrollador pulsando repetidamente el número de compilación. Habilita desbloqueo OEM.
4. Apaga el teléfono y arranca manteniendo volumen abajo hasta Fastboot Mode.
5. Conecta el teléfono y abre el [instalador oficial](https://grapheneos.org/install/web).
6. Selecciona Unlock bootloader y confirma en el teléfono.
7. Selecciona Download release y después Flash release. Espera a que termine sin desconectar el cable.
8. Solo después de que la instalación termine correctamente, selecciona Lock bootloader y confirma. No configures datos personales antes de este paso.
9. Arranca GrapheneOS, desactiva desbloqueo OEM y verifica el sistema con las instrucciones oficiales.

Si ocurre un error, detente y consulta la documentación oficial antes de intentar bloquear el bootloader. No necesitas root ni Magisk.

- [Requisitos y solución de problemas](docs/requirements.md)
- [Verificación](docs/verification.md)
- [Guía oficial de uso](https://grapheneos.org/usage)

Referencia ilustrativa: Google Pixel 9. Esta revisión documental no constituye una nueva prueba física de instalación.
