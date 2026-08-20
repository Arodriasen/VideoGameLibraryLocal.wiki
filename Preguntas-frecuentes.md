# Preguntas frecuentes

### Windows me avisa de que el `.exe` no es seguro (SmartScreen)

El ejecutable no está firmado digitalmente, así que Windows SmartScreen puede mostrar un aviso la primera vez que lo ejecutas. Pulsa "Más información" → "Ejecutar de todas formas". Es un aviso estándar para cualquier ejecutable sin firma, no un indicio de problema real.

### ¿Necesito internet para usar la app?

No, salvo para las búsquedas de datos por código de barras/nombre (que usan las APIs opcionales) y para el aviso de actualizaciones. La colección en sí se guarda en un archivo local y no depende de conexión.

### ¿En qué se diferencia de VideoGameLibrary (la versión cloud)?

[VideoGameLibrary](https://github.com/Arodriasen/VideoGameLibrary) es la versión hermana que guarda la colección en una base de datos Postgres en la nube (por ejemplo Neon), pensada para acceder a la misma colección desde varios dispositivos, incluida una futura versión móvil, pero requiere conexión a internet siempre. VideoGameLibraryLocal (este repositorio) guarda todo en un archivo SQLite en tu equipo: solo se usa desde ese PC, pero no depende de ningún servicio externo ni de tener internet para abrir la app.

### ¿Dónde está mi archivo `.db`?

Donde tú lo hayas guardado — la app te lo pregunta al crearlo o abrirlo, y puedes tener varios y cambiar entre ellos desde Ajustes. Ver [Gestionar tu base de datos](Gestionar-base-de-datos).

### Borré un juego pero sigo viendo el texto si abro el `.db` con un editor de texto

No es un error. Es el comportamiento normal de SQLite: al borrar una fila se marca como eliminada a nivel lógico, pero los bytes no se sobrescriben hasta que la página se reutiliza o compactas la base de datos manualmente (VACUUM, ver [Gestionar tu base de datos](Gestionar-base-de-datos)).

### ¿Cómo hago una copia de seguridad?

Ajustes → Mantenimiento → "GUARDAR COPIA DE SEGURIDAD...". Ver el detalle en [Gestionar tu base de datos](Gestionar-base-de-datos). No hay copia automática periódica — es una acción manual.

### ¿Cómo reporto un error?

Abre un [issue](https://github.com/Arodriasen/VideoGameLibraryLocal/issues) describiendo qué esperabas que pasara y qué pasó en realidad. Si es un fallo concreto, adjunta el log correspondiente si puedes: se genera automáticamente en `%AppData%\VideoGameLibrary\logs\` y también puedes verlo dentro de la app desde el icono ⚠ de la barra de herramientas.

### No tengo ninguna clave de API, ¿puedo usar la app igualmente?

Sí. Sin ninguna clave configurada, el escaneo usa únicamente UPCitemdb (sin registro), y siempre puedes rellenar los datos a mano si alguna búsqueda no encuentra el juego. Ver [Claves de API](Claves-de-API) para qué mejora cada una.
