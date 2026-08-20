# Para desarrolladores

Esta página resume la arquitectura y el flujo de trabajo del proyecto. Para el paso a paso de cómo levantar el entorno, correr los tests y las reglas antes de abrir un PR, la referencia completa es [CONTRIBUTING.md](https://github.com/Arodriasen/VideoGameLibraryLocal/blob/master/CONTRIBUTING.md).

## Stack

WPF (.NET 8), Entity Framework Core 8 + SQLite, CommunityToolkit.Mvvm, MaterialDesignInXAML 5.1.0, Newtonsoft.Json, ClosedXML.

## Estructura de carpetas

Patrón plano, sin capas separadas por proyecto:

- `Models/` — entidades (`Game`, etc.).
- `Data/` — `GameDbContext` y la factoría de tiempo de diseño para migraciones.
- `Services/` — lógica sin UI: `GameApiService` (búsqueda por código de barras / nombre), `GameRepository` (acceso a datos, backup/VACUUM), `ImportService`, `ExportService`, `LoggingService`, `UpdateCheckService`, `AppDialogService`.
- `ViewModels/` — MVVM con CommunityToolkit.Mvvm (`[ObservableProperty]`, `[RelayCommand]`).
- `Views/` — ventanas y diálogos XAML.
- `Converters/` — converters de binding reutilizables.
- `Migrations/` — migraciones de EF Core.

No hay contenedor de inyección de dependencias: se usa un localizador estático en `App`.

## Cadena de búsqueda por código de barras

`Services/GameApiService.cs` es la pieza más específica del dominio. Pipeline en dos fases (casi ninguna API de videojuegos resuelve directo por código de barras):

1. **Resolución por barcode** (primer acierto gana): ScanDex → UPCitemdb.
2. **Enriquecimiento por nombre** (solo rellena huecos): IGDB → RAWG → TheGamesDB (solo portada).

Todas las claves son opcionales — si falta una, esa fuente se salta sin romper nada. Ver [Claves de API](Claves-de-API) para el detalle orientado a usuario.

## Base de datos (SQLite, multi-archivo)

A diferencia de la versión cloud, aquí se conserva el soporte multi-`.db`: `App.xaml.cs` gestiona la selección/creación/cambio de archivo (`GetOrSelectDatabase`, `SwitchDatabaseInteractiveAsync`, `RenameDatabaseFileAsync`). El esquema se gestiona con migraciones reales de EF Core (`dotnet ef migrations add ...`).

`GameRepository` incluye además:

- `BackupTo(path)` — usa `VACUUM INTO` (parametrizado) para una copia consistente, en vez de copiar el archivo `.db` a nivel de sistema de ficheros con la conexión abierta.
- `Vacuum()` — compacta el archivo activo. Se expone como acción manual en Ajustes → Mantenimiento a propósito: automatizarlo tras cada borrado degradaría el rendimiento en colecciones grandes, ya que reescribe el archivo entero.

## Tests

Proyecto `VideoGameLibrary.Tests` (xUnit + `Xunit.StaFact` para los tests que instancian un `ViewModel` que toca MaterialDesignThemes, que exige hilo con Dispatcher de WPF). Cubre `ImportService`, `GameRepository`, `MainViewModel` y las utilidades internas de `GameApiService`.

```
dotnet test VideoGameLibrary.Tests\VideoGameLibrary.Tests.csproj
```

## CI

`.github/workflows/build.yml` corre en `windows-latest` (obligatorio: WPF no compila en Linux/macOS) en cada push a `master`/`features/*` y en cada Pull Request contra `master`:

1. Restaura y compila la solución.
2. Verifica el formato con `dotnet format VideoGameLibraryLocal.sln --verify-no-changes`.
3. Corre los tests.

A diferencia del repositorio cloud, aquí no hace falta preparar Postgres en el runner — los tests usan SQLite directamente.

## Flujo de ramas

- `master` es la rama estable — de ahí salen las releases.
- El trabajo nuevo entra por `features/dev` (o una rama propia a partir de ella) y se fusiona a `master` cuando está probado.
- Para un cambio pequeño, una rama propia a partir de `features/dev` y un Pull Request contra `master` es lo más simple.

## Cómo publicar una release

1. Sube el número en `<Version>` del `.csproj`.
2. Fusiona a `master`.
3. Publica el ejecutable:
   ```
   dotnet publish VideoGameLibraryLocal.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
   ```
4. Crea el tag y la release adjuntando el ejecutable:
   ```
   gh release create vX.Y.Z publish\VideoGameLibraryLocal.exe --repo Arodriasen/VideoGameLibraryLocal
   ```

## Antes de abrir un Pull Request

- Que el proyecto compile y los tests pasen en local.
- No incluir claves de API, rutas de disco personales, ni el archivo `config.json` ni ninguna base de datos `.db` propia — todo eso vive fuera del repo (ver `.gitignore`).
- Describe brevemente el qué y el porqué del cambio en la descripción del PR.
