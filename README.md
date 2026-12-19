# JBWATCH Launcher · actualizaciones

Este repositorio tiene que ser **público**: los relojes descargan de aquí sin contraseña.
El launcher (Ajustes › Buscar actualización) lee `version.json`:

```json
{
  "versionCode": 63,
  "versionName": "1.53",
  "url": "https://raw.githubusercontent.com/jbwatchfaces/jbwatch-updates/main/JBWATCH_Launcher_1.53.apk",
  "notes": "Novedades…"
}
```

- `versionCode`: número interno. **Solo se sube cuando el APK nuevo ya está subido**, y tiene que ser el mismo que trae ese APK (te lo dice Claude al compilarlo: 1.53 = 63, 1.53 = 64…).
- `versionName`: lo que ve el usuario.
- `url`: enlace del APK de este repositorio (cambia solo el nombre del archivo).
- `notes`: novedades.

## Publicar una versión nueva (p. ej. 1.53)
1. **Add file › Upload files** › arrastra `JBWATCH_Launcher_1.53.apk` › **Commit changes**.
2. Abre `version.json` › lápiz ✏️ › pon `64`, `"1.53"`, en la `url` el nombre `JBWATCH_Launcher_1.53.apk` y las `notes` › **Commit changes**.
3. Cuando ya hayan actualizado los relojes, puedes borrar el APK viejo (ábrelo › ⋯ › Delete file).
4. En el reloj: **Ajustes › Buscar actualización › Descargar e instalar**.
   La primera vez Android pide permitir «Instalar apps desconocidas» para JBWATCH.

Notas
- El APK tiene que estar firmado con la firma JBWATCH; si no, Android no deja actualizar. Ajustes y esferas se mantienen.
- Cada archivo como máximo 100 MB (el launcher ocupa ~11 MB).
- Nunca subas aquí la firma privada ni el código: eso va en el repositorio privado.
