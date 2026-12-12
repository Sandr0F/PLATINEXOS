# Migración, respaldo y recuperación de la Portable

[English](MIGRATION-BACKUP-AND-RECOVERY.md) | [Português (Brasil)](MIGRACAO-BACKUP-E-RECUPERACAO.md) | [Español (Latinoamérica)](MIGRACION-RESPALDO-Y-RECUPERACION.md)

Esta guía describe el formato de datos **v11** de la versión **1.1.0**. La versión pública **1.0.0** acepta bases v9 o anteriores.

## Antes de actualizar

1. Cierra PLATINEXOS. Copia la carpeta `%LOCALAPPDATA%\SteamAchievementTracker` a un lugar privado y seguro. Puede contener la base `tracker-demo.db`, la carpeta auxiliar `tracker-demo.db.sync-state`, copias de seguridad, preferencias, informes en `sync-diagnostics` y cachés en `Cache`.
2. Conserva la carpeta de la aplicación anterior. Extrae el nuevo paquete completo (`PLATINEXOS-1.1.0-win-x64-Portable.zip`) en otra carpeta, sin mezclar archivos de distintas versiones.
3. Abre la nueva versión con el mismo usuario de Windows. Al detectar una base anterior, la aplicación solicita confirmación antes de migrar. Si cancelas, la migración no comienza.
4. Si confirmas, la aplicación crea y verifica una copia local en el formato anterior, dentro de la carpeta de la base, antes de actualizarla a **v11**. Si la copia falla, la actualización no continúa. Conserva esa copia y tu respaldo manual.

La migración mantiene la ruta de datos y conserva los registros anteriores, incluidos logros, favoritos y objetivos. La clave guardada mediante autorización se almacena por separado en el **Administrador de credenciales de Windows** (nunca en la carpeta de datos de la aplicación). Los archivos de la base y sus copias locales no están cifrados por PLATINEXOS.

## Volver a la versión pública 1.0.0

1. **Cierra todas las instancias de la aplicación**, incluida cualquier ventana de la versión anterior. Confirma que tienes una copia en **v9 o anterior**, identificada por el respaldo previo a la migración o un registro confiable. Una copia de v10 recupera v10 y no sirve para `1.0.0`. Si el origen es incierto o falta la copia compatible, conserva los archivos y pide orientación antes de continuar.
2. Haz una copia privada de los datos actuales y conserva el respaldo compatible original. Mueve el `tracker-demo.db` actual fuera de la carpeta activa junto con `tracker-demo.db.sync-state` (si existe) y sus archivos auxiliares. Mantén ese conjunto separado de la copia restaurada.
3. Coloca **una copia** de la base compatible en `%LOCALAPPDATA%\SteamAchievementTracker\tracker-demo.db`. Abre la `1.0.0` desde su propia carpeta y revisa tu cuenta y registros antes de volver a sincronizar.
4. Si la copia no abre, cierra la aplicación y conserva ambos estados para diagnóstico. No intentes abrir ni convertir una base v11 con el ejecutable anterior.

Al restaurar una copia **v11**, con todas las instancias cerradas, resguarda primero el conjunto activo y restaura la carpeta auxiliar correspondiente cuando esté disponible. La restauración recupera el estado de la copia elegida; los cambios posteriores a su creación no aparecerán.

[Volver al README (ES-419)](README-Espanol.md) · [Informe de Seguridad](RELATORIO-DE-SEGURANCA-es-419.md)
