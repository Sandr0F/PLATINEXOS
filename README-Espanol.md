# PLATINEXOS Portable 1.1.0

[English](README.md) | [Português (Brasil)](README-pt-BR.md) | [Español (Latinoamérica)](README-Espanol.md)

[Notas de lanzamiento](Release/RELEASE-es-419.md) · [Changelog](CHANGELOG.md) · [Seguridad](RELATORIO-DE-SEGURANCA-es-419.md) · [Clave Steam Web API](Guia-Steam-Web-API-Key/GUIA-es-419.md) · [Migración y recuperación](MIGRACION-RESPALDO-Y-RECUPERACION.md) · [Capturas reales de la aplicación](IMAGENS-es-419.md)

PLATINEXOS es una aplicación gratuita e independiente, desarrollada para jugadores que disfrutan seguir sus logros, completar juegos y organizar su progreso en Steam.

Con ella, puedes seguir toda tu biblioteca en un solo lugar, identificar juegos cerca de alcanzar el 100%, organizar favoritos, establecer objetivos personales y consultar tus logros incluso sin conexión a internet.

Disponible para **Windows 11 x64**, con interfaz en **portugués brasileño**, **inglés estadounidense** y **español latinoamericano** *(la interfaz cuenta con soporte trilingüe, pero determinados contenidos editoriales de las guías pueden permanecer en su idioma original)*.

![Mi Steam — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/01-my-steam-en.png)
![Resumen — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/02-overview-en.png)

*Consulta las 14 capturas reales de la aplicación y los informes de seguridad en [Capturas reales de la aplicación](IMAGENS-es-419.md).*

La aplicación no desbloquea logros en Steam, no modifica juegos ni altera archivos de guardado. No tiene afiliación, patrocinio ni aprobación de Valve Corporation. Steam es marca de Valve Corporation.

PLATINEXOS se ofrece bajo una licencia gratuita de uso personal y no comercial, con código fuente propietario cerrado, conforme a los [Términos de Uso](TERMOS-DE-USO-Espanol.md). Los componentes de terceros conservan sus propias licencias.

## Funcionalidades principales

- **Seguimiento completo de la biblioteca:** visualiza tus juegos, logros desbloqueados, logros pendientes, porcentaje de avance y progreso general de la cuenta.
- **Identificación de juegos en la Recta Final:** acceso rápido a juegos que cuentan con catálogo conocido, al menos 1 logro desbloqueado y entre 1 y 10 logros restantes para completar el 100%.
- **Favoritos por cuenta:** fija tus juegos favoritos en la barra lateral para ver el progreso individual y el resumen colectivo destacado.
- **Objetivos personales y logros perdibles:** registra metas propias de avance y marca logros perdibles sin modificar los datos oficiales de Steam.
- **Múltiples cuentas y consulta sin conexión:** cambia entre cuentas de Steam registradas y explora la información ya sincronizada sin requerir conexión activa.
- **Ayuda integrada trilingüe:** manual *Cómo usar* y *Preguntas frecuentes* disponibles directamente dentro de la aplicación en los tres idiomas.

## Novedades de la versión 1.1.0

- **Cinco modos de sincronización colectiva + sincronización individual:** elige entre **Toda la biblioteca**, **Juegos seleccionados**, **Pendientes y desactualizados**, **Solo favoritos** y **Juegos recientes**, o actualiza un solo título con **Sincronizar este juego** (conservando el registro de la última sincronización colectiva).
- **Cancelación segura y reanudación manual:** detén una sincronización colectiva en curso conservando los resultados ya guardados; los planes colectivos elegibles pueden reanudarse con **Continuar** dentro de los 7 días contados desde el inicio registrado del plan, en la misma cuenta y modo.
- **Sincronizaciones posteriores más rápidas:** reutilización inteligente de catálogos de logros ya validados por cuenta, juego e idioma, reduciendo consultas repetidas a Steam y respetando los límites de solicitud del servicio.
- **Descubrimiento ampliado para bibliotecas extensas:** mayor cobertura de los títulos elegibles devueltos por la Steam Web API, permitiendo seguir bibliotecas grandes con mayor fidelidad.
- **Categorías especiales:** identificación automática de títulos con insignias terracota (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), contador dedicado en la barra lateral y filtro por subcategoría.
- **Juegos recientes ampliado (45 días):** considera títulos jugados en los últimos 45 días cuando los datos de última ejecución están disponibles en la API (decisión de producto de PLATINEXOS), utilizando el criterio de 14 días de la API como alternativa cuando sea necesario.
- **Diagnósticos persistentes:** los informes detallados de sincronización siguen disponibles incluso después de cerrar y volver a abrir la aplicación.
- **Mejoras visuales y de usabilidad:** selector de juegos con búsqueda corregido, cierre automático de menús desplegables al mover o redimensionar la ventana, compactación de la barra lateral y ampliación de la Ayuda integrada.

## Descarga oficial y requisitos

Descarga exclusivamente desde las [Releases oficiales de PLATINEXOS](https://github.com/Sandr0F/PLATINEXOS/releases) *(los enlaces directos de la versión 1.1.0 se activarán tras la publicación)*:

- Paquete portátil: `PLATINEXOS-1.1.0-win-x64-Portable.zip`
- Archivo de verificación de integridad: `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`

### Requisitos del sistema
- **Sistema operativo oficialmente compatible:** **Windows 11 x64** (el proyecto declara Windows 11 de 64 bits como plataforma mínima compatible).
- **Windows 10 x64:** fue probado de forma complementaria únicamente como **compatibilidad experimental**; no cuenta con soporte oficial.
- **Dependencias:** el paquete Portable es autónomo (*self-contained*, incluye .NET y Windows App SDK), sin necesidad de instalar runtimes previos ni el cliente de Steam para abrir la aplicación. La detección opcional de juegos instalados localmente utiliza los archivos del cliente de Steam cuando está presente. No se han establecido requisitos mínimos de CPU, memoria o espacio libre sin medición.

## Instalación y actualización

1. Lee los [Términos de Uso](TERMOS-DE-USO-Espanol.md), la [Política de Privacidad](POLITICA-DE-PRIVACIDADE-Espanol.md) y las [licencias de terceros](LICENCAS-DE-TERCEIROS.md).
2. Descarga `PLATINEXOS-1.1.0-win-x64-Portable.zip` y `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` desde la misma Release oficial.
3. Verifica la integridad del archivo ZIP mediante SHA-256 (consulta la sección [Verificación SHA-256 y Análisis de Seguridad](#verificación-sha-256-y-análisis-de-seguridad)).
4. Extrae **todo** el contenido del ZIP en una carpeta de tu usuario (al actualizar desde `1.0.0`, conserva tu carpeta anterior y extrae la `1.1.0` en una carpeta separada). No ejecutes desde dentro del ZIP, no copies solo el EXE ni lo ejecutes con privilegios de administrador.
5. Abre `Platinexos.exe`. Las actualizaciones de esta edición Portable se descargan manualmente.

## Migración y recuperación de datos

Todos los datos locales se almacenan en tu perfil de Windows en `%LOCALAPPDATA%\SteamAchievementTracker`:

- **Base de datos principal (`tracker-demo.db`):** guarda biblioteca, logros, favoritos, objetivos personales, planes de sincronización e historial de duración efectiva y cobertura en el esquema SQLite **v11**.
- **Informes de sincronización (JSON):** almacenados en `%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json` para consulta tras reabrir la aplicación.
- **Cachés locales:** almacenadas en `%LOCALAPPDATA%\SteamAchievementTracker\Cache` (portadas, íconos de logros, avatar y clasificaciones de categorías especiales).

Las credenciales de Steam Web API guardadas mediante autorización se almacenan por separado en el **Administrador de credenciales de Windows**, nunca en la carpeta de datos de la aplicación ni en la base SQLite.

Al abrir la versión 1.1.0 sobre una base anterior, la aplicación muestra un aviso y, tras tu confirmación, crea y verifica automáticamente una copia de seguridad antes de migrar al esquema **v11**. Si la verificación de la copia falla, la migración se cancela. Las bases migradas a v11 no son compatibles con la versión `1.0.0`; para volver a `1.0.0`, cierra todas las instancias de la aplicación y restaura una copia compatible (v9 o anterior) siguiendo [Migración y recuperación](MIGRACION-RESPALDO-Y-RECUPERACION.md).

## Seguridad y privacidad

PLATINEXOS está diseñado para respetar tu cuenta y tus datos locales:

- **Por qué se solicita la clave Steam Web API:** la clave personal permite consultar tu biblioteca y logros directamente en la API oficial de Valve, que requiere autenticación mediante clave para este tipo de lectura.
- **Consultas exclusivamente de lectura:** la aplicación solo lee información pública y datos autorizados de tu cuenta.
- **Sin contraseña de Steam:** PLATINEXOS **nunca solicita tu contraseña** ni códigos de Steam Guard y nunca inicia sesión en tu cuenta de Steam.
- **Sin modificaciones en los logros:** no existen funciones para desbloquear, bloquear o alterar logros en Steam.
- **Uso por sesión o almacenamiento opcional:** puedes usar la clave solo durante la sesión actual u optar expresamente por guardarla en el **Administrador de credenciales de Windows** tras una autenticación exitosa.
- **Sincronización al iniciar:** requiere autorización separada y explícita para cada cuenta registrada.
- **Independencia:** PLATINEXOS es una aplicación independiente, sin afiliación, patrocinio ni aprobación de Valve Corporation.

Para obtener tu clave personal directamente con Valve, visita: <https://steamcommunity.com/dev/apikey>

Consulta también: [Política de Privacidad (ES-419)](POLITICA-DE-PRIVACIDADE-Espanol.md) · [Privacy Policy (EN-US)](POLITICA-DE-PRIVACIDADE-English.md) · [Política de Privacidade (PT-BR)](POLITICA-DE-PRIVACIDADE.md) · [Informe de Seguridad (1.1.0)](RELATORIO-DE-SEGURANCA-v1.1.0.md)

## Información sobre la Steam Web API

Las cifras mostradas por PLATINEXOS reflejan los datos devueltos por la Steam Web API oficial para los catálogos disponibles de tu cuenta. Debido a diferencias de criterios y disponibilidad de la propia API, los contadores pueden diferir de los mostrados en el perfil público de Steam:

- **Juegos 100% completados:** consideran la finalización íntegra del catálogo actual de logros; si un DLC o actualización agrega nuevos logros, el porcentaje se recalcula según el catálogo vigente (el reconocimiento histórico de Steam puede usar criterios distintos).
- **Juegos recientes (45 días / respaldo de 14 días):** utiliza los últimos 45 días desde la última ejecución informada por la API como decisión de producto de PLATINEXOS (no es una regla oficial de Valve), recurriendo al criterio de 14 días de la API cuando dicha información no esté disponible.
- **Catálogos no disponibles:** algunos títulos no tienen catálogo devuelto por la API y pueden requerir verificación manual en la propia interfaz.

## Verificación SHA-256 y Análisis de Seguridad

En PowerShell, dentro de la carpeta donde descargaste el paquete:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
```

Compara el resultado obtenido con `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` y con el contenido del archivo `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`.

- **VirusTotal (ZIP completo, 09/12/2026):** `0/58` detecciones ([informe oficial](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)).
- **Kaspersky OpenTIP (ZIP completo, 10/12/2026):** `Clean` ([informe oficial](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)).

> [!NOTE]
> El ejecutable de esta edición Portable **no tiene firma digital (`NotSigned`)**. Por este motivo, Windows puede mostrar una advertencia de seguridad en la primera ejecución. El SHA-256 confirma la integridad del archivo y los análisis antimalware reflejan únicamente los resultados informados por los respectivos servicios en la fecha de consulta — ninguno sustituye firma digital del editor ni constituye garantía absoluta de seguridad. Verifica siempre la procedencia oficial y **no desactives** Microsoft Defender, el antivirus ni las protecciones del sistema.

## Limitaciones conocidas

- Los totales mostrados por PLATINEXOS pueden diferir de los contadores del perfil público de Steam debido a diferencias de criterios entre la Steam Web API y la web o cliente de Steam, así como a la disponibilidad de cada catálogo.
- El criterio de **Juegos recientes** (45 días) es una regla propia de PLATINEXOS cuando los datos de última ejecución están disponibles, con respaldo de 14 días.
- Algunos juegos sin catálogo disponible en la API requieren verificación manual del usuario para indicar presencia o ausencia de logros.
- Ejecutable sin firma digital.
- Únicamente **Windows 11 x64** cuenta con soporte oficial; Windows 10 x64 se probó solo como compatibilidad experimental.

## Documentación y soporte

- Guías y notas: [Notas de lanzamiento (ES-419)](Release/RELEASE-es-419.md) · [Changelog](CHANGELOG.md) · [Guía de clave Steam Web API](Guia-Steam-Web-API-Key/GUIA-es-419.md) · [Migración y recuperación](MIGRACION-RESPALDO-Y-RECUPERACION.md) · [Capturas de pantalla](IMAGENS-es-419.md)
- Documentación legal y seguridad: [Términos de Uso](TERMOS-DE-USO-Espanol.md) · [Política de Privacidad](POLITICA-DE-PRIVACIDADE-Espanol.md) · [Avisos de Derechos de Autor](AVISOS-DE-DIREITOS-AUTORAIS.md) · [Licencias de Terceros](LICENCAS-DE-TERCEIROS.md) · [Documentos y Licencias](DOCUMENTOS-E-LICENCAS-es-419.md) · [Seguridad y Confiabilidad](Seguranca/SECAO-SEGURANCA-E-CONFIABILIDADE-es-419.md)
- Problemas y sugerencias: [GitHub Issues](https://github.com/Sandr0F/PLATINEXOS/issues) *(revisa los informes completos antes de compartirlos para no exponer títulos, AppIDs o datos que prefieras mantener en privado)*.

## Agradecimientos

Un agradecimiento especial a **jhonyguest**, quien dedicó parte de su tiempo a probar PLATINEXOS, compartir sus experiencias e identificar situaciones que no se habían encontrado durante las pruebas iniciales.

Su colaboración fue fundamental para mejorar la sincronización de bibliotecas extensas y contribuyó directamente a diversas mejoras de la versión 1.1.0.
