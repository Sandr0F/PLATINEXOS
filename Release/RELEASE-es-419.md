# PLATINEXOS 1.1.0 — Windows 11 x64 Portable

[English](RELEASE-en-US.md) | [Português (Brasil)](RELEASE-pt-BR.md) | [Español (Latinoamérica)](RELEASE-es-419.md)

[README (ES-419)](../README-Espanol.md) · [Changelog](../CHANGELOG.md) · [Migración y recuperación](../MIGRACION-RESPALDO-Y-RECUPERACION.md) · [Informe de Seguridad 1.1.0](../RELATORIO-DE-SEGURANCA-v1.1.0.md)

**PLATINEXOS** es una aplicación gratuita e independiente para **Windows 11 x64**, desarrollada para jugadores que disfrutan seguir sus logros, completar juegos y organizar su progreso en Steam, con consulta sin conexión de los datos guardados. No tiene afiliación, patrocinio ni aprobación de Valve Corporation. Steam es marca de Valve. La aplicación no desbloquea logros en Steam, no modifica juegos ni altera archivos de guardado.

> Para notas históricas del lanzamiento inicial, consulta la etiqueta [`v1.0.0`](https://github.com/Sandr0F/PLATINEXOS/releases/tag/v1.0.0) en las Releases oficiales.

## Novedades de la versión 1.1.0

- **Cinco modos de sincronización + sincronización individual:** **Toda la biblioteca**, **Juegos seleccionados**, **Pendientes y desactualizados**, **Solo favoritos** y **Juegos recientes**, además de **Sincronizar este juego** en la ficha del título (conservando el registro de la última sincronización colectiva).
- **Cancelación segura y reanudación manual:** detén una sincronización colectiva y usa **Continuar** dentro de los 7 días contados desde el inicio registrado del plan, en la misma cuenta y modo.
- **Descubrimiento ampliado y sincronizaciones más rápidas:** mayor cobertura de títulos devueltos por la Steam Web API, reutilización de catálogos válidos por cuenta/juego/idioma, espaciado adaptativo y manejo de límites de la API.
- **Categorías especiales:** insignias terracota (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), contador lateral y filtro por subcategoría.
- **Juegos recientes (45 días):** considera títulos jugados en los últimos 45 días cuando la API proporciona la última ejecución (decisión de producto de PLATINEXOS), con respaldo de 14 días.
- **Diagnósticos persistentes y Ayuda ampliada:** informes detallados guardados en archivo JSON local (`%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json`) para consulta tras reabrir la aplicación y Ayuda integrada actualizada en los tres idiomas.

## Correcciones y refinamientos

- **Recta Final** refinada para exigir catálogo conocido, al menos 1 logro desbloqueado y entre 1 y 10 logros restantes.
- Corrección del selector de juegos con búsqueda (escritura continua sin pérdida de foco, eliminación de tooltip redundante y prevención de reapertura indebida tras la selección).
- Cierre automático de menús desplegables al mover o redimensionar la ventana.
- Compactación del panel lateral de favoritos manteniendo títulos de hasta dos líneas.

## Instalación, actualización y migración de datos

1. Descarga `PLATINEXOS-1.1.0-win-x64-Portable.zip` y `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` exclusivamente desde las [Releases oficiales](https://github.com/Sandr0F/PLATINEXOS/releases).
2. En PowerShell, dentro de la carpeta de descarga, verifica el hash:
   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
   ```
   SHA-256 esperado del paquete: `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` (`102.949.608` bytes).
3. Extrae **todo** el contenido del ZIP en una carpeta separada de tu usuario (al actualizar desde `1.0.0`, conserva la carpeta anterior).
4. Ejecuta `Platinexos.exe` sin privilegios de administrador.
5. Tus datos permanecen en `%LOCALAPPDATA%\SteamAchievementTracker`. Al confirmar la migración al esquema SQLite **v11**, se crea y verifica automáticamente una copia de seguridad de la base anterior. Volver a `1.0.0` requiere cerrar todas las instancias de la aplicación y restaurar una copia v9 o anterior siguiendo [Migración y recuperación](../MIGRACION-RESPALDO-Y-RECUPERACION.md).

## Requisitos, seguridad y transparencia

- **Plataforma oficial:** Windows 11 x64 (Windows 10 x64 probado solo como compatibilidad experimental).
- **Firma digital:** el ejecutable no tiene firma digital (`NotSigned`); verifica el SHA-256 oficial sin desactivar el antivirus ni las protecciones de Windows.
- **Análisis antimalware (ZIP completo):** VirusTotal `0/58` detecciones el 09/12/2026 ([informe](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)) y Kaspersky OpenTIP `Clean` el 10/12/2026 ([informe](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)). Estos análisis no constituyen una garantía absoluta de seguridad.
- **Privacidad y Steam Web API:** PLATINEXOS nunca solicita tu contraseña de Steam, realiza únicamente consultas de lectura con tu clave personal (`https://steamcommunity.com/dev/apikey`) y la guarda únicamente en el **Administrador de credenciales de Windows** cuando lo autorizas expresamente (nunca en la carpeta de datos de la aplicación). Los contadores pueden diferir del perfil público de Steam según los criterios y la disponibilidad de la API.

## Agradecimiento

Un agradecimiento especial a **jhonyguest**, quien dedicó parte de su tiempo a probar PLATINEXOS en bibliotecas extensas, compartir sus experiencias e identificar situaciones que contribuyeron directamente a diversas mejoras de la versión 1.1.0.
