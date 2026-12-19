# JBWATCH Launcher · actualizaciones

El launcher (Ajustes › Buscar actualización) lee `version.json` de este repositorio:

- `versionCode`: número de la versión (tiene que subir en cada versión nueva).
- `versionName`: nombre que se muestra (1.51, 1.52…).
- `url`: enlace raw del APK subido a este repositorio.
- `notes`: novedades que ve quien actualiza.

## Publicar una versión nueva
1. *Add file › Upload files* › arrastra `JBWATCH_Launcher_1.52.apk` › *Commit changes*. (Puedes borrar el APK viejo.)
2. Edita `version.json` (lápiz ✏️): sube `versionCode`, cambia `versionName`, en la `url` pon el nombre del APK nuevo y cambia las `notes` › *Commit changes*.
   La url queda así: `https://raw.githubusercontent.com/jbwatchfaces/jbwatch-updates/main/JBWATCH_Launcher_1.52.apk`
3. En el reloj: Ajustes › Buscar actualización.

El APK tiene que estar firmado con la firma JBWATCH; si no, Android no deja actualizar.
