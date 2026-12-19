# JBWATCH Launcher · actualizaciones

El launcher (Ajustes › Buscar actualización) lee `version.json` de este repositorio:

- `versionCode`: número de la versión (tiene que subir en cada versión nueva).
- `versionName`: nombre que se muestra (1.51, 1.52…).
- `url`: enlace del APK subido en **Releases**.
- `notes`: novedades que ve quien actualiza.

## Publicar una versión nueva
1. Releases › *Draft a new release* › etiqueta `v1.52` › arrastra `JBWATCH_Launcher_1.52.apk` › *Publish release*.
2. Edita `version.json`: sube `versionCode`, cambia `versionName`, la `url` (con la nueva etiqueta y nombre) y las `notes`.
3. En el reloj: Ajustes › Buscar actualización.

El APK tiene que estar firmado con la firma JBWATCH; si no, Android no deja actualizar.
