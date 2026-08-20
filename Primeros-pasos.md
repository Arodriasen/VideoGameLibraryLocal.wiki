# Primeros pasos

## Requisitos

- Windows 10/11 de 64 bits.
- Para compilar el proyecto tú mismo: [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). No hace falta si solo vas a ejecutar un `.exe` ya publicado.

No necesitas crear ninguna cuenta ni servicio en la nube: toda la colección se guarda en un archivo en tu propio equipo.

## Opción 1: descargar el ejecutable

Si solo quieres usar la app sin tocar el código, descarga el `.exe` desde la [última release](https://github.com/Arodriasen/VideoGameLibraryLocal/releases/latest). No necesita instalación ni tener .NET instalado — es un ejecutable autocontenido para `win-x64`.

> **Aviso de SmartScreen:** al no estar firmado digitalmente, Windows puede mostrar un aviso la primera vez que lo ejecutes. Pulsa "Más información" → "Ejecutar de todas formas".

La propia app te avisará dentro de la interfaz cuando salga una versión más nueva en GitHub, con un acceso directo para descargarla.

## Opción 2: compilar desde el código fuente

1. Clona el repositorio.
2. Para probarlo directamente sin generar un ejecutable:
   ```
   dotnet run --project VideoGameLibraryLocal.csproj
   ```
3. Para generar un `.exe` autocontenido (no necesita tener .NET instalado en el equipo donde se ejecute):
   ```
   dotnet publish VideoGameLibraryLocal.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
   ```
   El ejecutable queda en `publish\VideoGameLibraryLocal.exe`.

También puedes abrir `VideoGameLibraryLocal.sln` directamente con Visual Studio 2022.

## Primer arranque

La primera vez que abras la app te pedirá elegir o crear el archivo de base de datos (`.db`) donde se guardará tu colección — ver [Gestionar tu base de datos](Gestionar-base-de-datos). En el mismo momento se abre la ventana de Ajustes para que rellenes las [claves de API](Claves-de-API), todas opcionales; puedes omitirlas y añadirlas más tarde desde el icono de engranaje de la barra de herramientas.

## Siguiente paso

Continúa con [Gestionar tu base de datos](Gestionar-base-de-datos) para entender cómo funciona el archivo `.db`, o pasa directamente a la [Guía de funcionalidades](Guia-de-funcionalidades) si ya tienes la app en marcha.
