# Diario de trabajo — TPI Sistemas Operativos 1

## Datos iniciales

- **Grupo:** 7
- **Versión del libro:** LFS 13.1-systemd
- **Fecha de inicio:** 16/10/2026
- **Origen de las fuentes:** Manual oficial Linux From Scratch, edición estable systemd 13.1.
- **Erratas consultadas al inicio:** Erratas oficiales de LFS 13.1-systemd; sin erratas misceláneas vigentes en la consulta inicial.
- **Avisos de seguridad consultados al inicio:** Registros sa-13.1-001 a sa-13.1-065. El 02/12/2026 se realizó una nueva revisión de avisos posteriores; véase el registro de esa fecha.

## Registro de actividades

| Fecha | Tarea | Participantes | Decisiones | Problemas | Solución | Resultado | Evidencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 16/10/2026 | Preparación del anfitrión | Sergio Monteggia | Utilizar Rocky Linux 10.2 como sistema anfitrión. | Ninguno pendiente. | Instalación y configuración de herramientas. | Anfitrión preparado. | `evidencias/parte1/anfitrion.txt` |
| 16/10/2026 | Preparación del disco LFS | Sergio Monteggia | Utilizar el segundo disco, `/dev/sdb1`, con ext4 y montaje persistente en `/mnt/lfs`. | Ninguno pendiente. | Configuración de `/etc/fstab`, `LFS` y `umask`. | Disco preparado para LFS. | `evidencias/parte1/disco-lfs.txt` |
| 16/10/2026 | Verificación del anfitrión | Sergio Monteggia | Mantener LFS 13.1-systemd durante todo el TP. | El script informó `ERROR: yacc is NOT Bison`. | Se corrigió el enlace de `yacc` a Bison y se repitió la verificación. | `version-check.sh` finalizó sin errores. | `evidencias/parte1/version-check.txt` |
| 16/10/2026 | Registro de evidencia del snapshot inicial | José Duarte | Documentar el punto de restauración del entorno LFS. | Ninguno. | No se requirieron correcciones. | Captura del snapshot inicial incorporada al repositorio. | `evidencias/parte1/snapshot-00.png` |
| 02/12/2026 | Verificación del anfitrión y preparativos de los capítulos 2 y 4 | Sergio Monteggia | Mantener Rocky Linux 10.2 como anfitrión y `/mnt/lfs` como punto de montaje. | En la sesión de `root` no estaban definidas las variables específicas del entorno `lfs`; esto no implicaba que faltaran en la cuenta `lfs`. | Se verificó el entorno iniciando sesión como `lfs` y se revisaron sus archivos de configuración. | Todas las comprobaciones del `version-check.sh` dieron `OK`; se verificaron 4 núcleos lógicos, el montaje ext4, el usuario `lfs`, las variables, `umask`, los directorios y los enlaces principales. | `evidencias/parte1/evidencias-capitulos-2-4.txt` |
| 02/12/2026 | Revisión de paquetes, parches y avisos de seguridad | Sergio Monteggia | Conservar LFS 13.1-systemd estable como manual base y documentar por separado las versiones de paquetes seleccionadas al revisar los avisos oficiales. | Algunas versiones actualizadas provienen de publicaciones posteriores al libro estable; la verificación de sumas por sí sola no confirma la compatibilidad de sus instrucciones de compilación. | Se comparó la lista original con la lista final, se conservaron las listas originales y se generó un archivo de diferencias. | La lista final contiene 93 URL y 93 entradas de comprobación. Se mantuvo pendiente la revisión de compatibilidad de cada paquete actualizado antes de iniciar su compilación. | `docs/diferencias-paquetes.txt`; `config/lfs/wget-list-trabajo-final`; `config/lfs/md5sums-trabajo-final` |
| 02/12/2026 | Actualización y verificación de OpenSSL | Sergio Monteggia | Seleccionar OpenSSL 4.0.4 para actualizar la lista de fuentes. | La lista final inicialmente apuntaba a OpenSSL 4.1.0. | Se descargó OpenSSL 4.0.4 y se verificó el SHA-256 publicado junto al archivo por la fuente de descarga. Se actualizó la lista URL y la lista de sumas; después se ejecutó la comprobación completa. | SHA-256 verificado: `88224ea8adb1e1802465e2c9095decc7ab8b44b55b9bcf734745bfc2acfa4cd2`. La comprobación final informó 93 sumas coincidentes y código de salida 0. | `evidencias/parte1/verificacion-final-sumas.log`; `config/lfs/wget-list-trabajo-final`; `config/lfs/md5sums-trabajo-final` |
| 02/12/2026 | Incorporación de evidencias al repositorio | Sergio Monteggia | Guardar documentación y listas en las carpetas existentes del repositorio del grupo. | Los archivos de origen estaban distribuidos entre `/home/soladmin/lfs-host-check/` y `/mnt/lfs/sources/` en la máquina virtual. | Se clonó el repositorio, se copiaron los seis archivos a sus carpetas de destino y se realizó el commit y el push a `main`. | La subida terminó correctamente. Commit informado por Git: `d5a6288`, mensaje `Agregar evidencias LFS capítulos 2-4`. | Repositorio: `https://github.com/GioMonteggia/grupo_7_SO1_2S26` |

## 30/10/2026 — Verificación del entorno anfitrión

**Participantes:** José Duarte y Sergio Monteggia.

**Actividad:**

Se verificaron los recursos del sistema anfitrión y el montaje de la partición destinada a LFS.

**Resultados:**

- CPU: 4 procesadores virtuales.
- RAM: 11 GiB.
- Partición LFS: `/dev/sdb1`, 30 GB.
- Sistema de archivos: ext4.
- Punto de montaje: `/mnt/lfs`.
- Montaje verificado correctamente.

**Evidencias:**

- `evidencias/parte1/cpu-anfitrion.png`
- `evidencias/parte1/recursos-disco.png`
- `evidencias/parte1/montaje-lfs.png`

**Estado:** Preparación del anfitrión verificada. Construcción de LFS todavía pendiente.

## 02/12/2026 — Revisión complementaria de avisos y estado de la construcción

Se revisaron nuevamente las erratas y los avisos oficiales de seguridad de LFS 13.1-systemd, incluyendo avisos posteriores a la revisión inicial. Entre las fuentes revisadas se identificaron recomendaciones de actualización para paquetes incluidos en la lista de fuentes.

Se preparó una lista final de fuentes y su correspondiente lista de sumas. Entre las versiones seleccionadas figuran D-Bus 1.16.4, Expat 2.11.0, libffi 3.8.2, Linux 7.3.6, OpenSSL 4.0.4, Patch 2.8.1, PCRE2 10.49, pkgconf 3.0.11, Python 3.15.2, Shadow 4.20.4, util-linux 2.42.4, Vim 9.2.1434, XZ 5.8.4 y zlib 1.4. También se seleccionó `glibc-2.44-upstream_fixes-5.patch`; en una copia temporal de glibc 2.44 se comprobó que se aplicara después de `glibc-fhs-1.patch`, sin errores de aplicación.

**Resultado de integridad:** el SHA-256 de OpenSSL 4.0.4 coincidió con el valor publicado para el archivo descargado. Luego, `md5sum -c md5sums-trabajo-final` informó 93 sumas coincidentes y finalizó con código 0. El MD5 incluido para OpenSSL se calculó localmente después de verificar el SHA-256 oficial. La coincidencia de sumas verifica la correspondencia entre los archivos y sus valores registrados, pero no demuestra que todas las instrucciones de compilación del libro estable sean compatibles con cada versión actualizada.

**Estado al cierre de esta sesión:** los preparativos del anfitrión y el registro de fuentes están documentados; no se han iniciado compilaciones de paquetes. Antes de comenzar la construcción se debe finalizar la revisión de compatibilidad de las instrucciones correspondientes a cada paquete actualizado. Las listas originales del manual se conservaron por separado.

## Evidencias incorporadas al repositorio

- `evidencias/parte1/evidencias-capitulos-2-4.txt`
- `evidencias/parte1/verificacion-final-sumas.log`
- `docs/registro-capitulos-2-4.txt`
- `docs/diferencias-paquetes.txt`
- `config/lfs/wget-list-trabajo-final`
- `config/lfs/md5sums-trabajo-final`
