# Gestionar tu base de datos

VideoGameLibraryLocal guarda tu colección en un único archivo **SQLite (`.db`)** en tu propio equipo. No hay ningún servidor ni cuenta externa: el archivo es tuyo por completo, y también la responsabilidad de conservarlo (copias de seguridad, no perderlo si formateas el PC, etc.).

## Elegir o crear el archivo

Al arrancar por primera vez, la app te pide elegir dónde crear (o abrir, si ya tienes uno) el archivo `.db` de tu colección. Puedes cambiar de archivo más adelante desde Ajustes en cualquier momento — por ejemplo, para tener varias colecciones separadas (una por plataforma, una compartida con otra persona del mismo hogar, etc.) y alternar entre ellas.

## Copia de seguridad

Desde Ajustes → Mantenimiento, el botón **"GUARDAR COPIA DE SEGURIDAD..."** genera una copia consistente del archivo `.db` en la ruta que elijas. Usa el mecanismo nativo de SQLite para copias seguras, así que es preferible a copiar el archivo `.db` "a mano" desde el explorador mientras la app está abierta.

En Ajustes → Mantenimiento también verás un indicador de "hace X días" desde la última copia, en naranja si nunca hiciste una o si pasó demasiado tiempo — como recordatorio, no como aviso de error.

## Compactar (VACUUM)

Cuando borras juegos, el espacio que ocupaban en el archivo `.db` no se libera automáticamente (es el comportamiento normal de SQLite: la fila se borra a nivel lógico, pero los bytes no se reescriben hasta que la página se reutiliza o se compacta). El botón **"COMPACTAR BASE DE DATOS"** en Ajustes → Mantenimiento ejecuta un `VACUUM` que reescribe el archivo entero de forma más compacta.

Esta operación es **manual a propósito**: con colecciones grandes, compactar automáticamente después de cada borrado degradaría el rendimiento cada vez que eliminas un juego. Ejecútalo de vez en cuando, no hace falta hacerlo tras cada borrado.

## Detector de duplicados

Ajustes → Mantenimiento → **"BUSCAR DUPLICADOS"** compara la colección consigo misma (por código de barras, o por título + plataforma si no hay código) y te deja revisar y borrar los que sobren — el borrado sigue siendo el mismo mecanismo de papelera reversible que el resto de la app.

## Dónde vive todo lo demás

Las claves de API y otras preferencias (tema, última ruta usada, fecha de la última copia) se guardan por separado en `%AppData%\VideoGameLibrary\config.json`, cifradas con DPAPI — ver [Claves de API](Claves-de-API). El archivo `.db` en sí lo guardas tú, donde tú decidas.
