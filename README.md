# KinetiSubs

Subtítulos dinámicos para DaVinci Resolve Studio: el panel escucha tu video, reparte las palabras en tres tipografías y las genera como Text+ editables, cada una con su animación.

**Necesitas:** Windows 10 u 11 y DaVinci Resolve **Studio** 21.2.1 o posterior.

## Instalar
1. Descarga `Instalar-KinetiSubs-….exe` de la [última versión](../../releases/latest) y ábrelo. Windows puede avisar de que el editor es desconocido: «Más información» › «Ejecutar de todas formas».
2. Cierra DaVinci Resolve y vuelve a abrirlo.
3. Abre tu proyecto y ve a **Área de trabajo › Integraciones de dinámicas de trabajo › KinetiSubs** (Workspace › Workflow Integrations).

Si el panel dice que no puede conectar, en Preferencias › Sistema › General deja los scripts externos en «Local» (External scripting using: Local) y reinicia Resolve.

## Usar
1. Con la línea de tiempo de tu video abierta, pulsa **Crear subtítulos**.
2. Corrige el texto y cambia lo que quieras resaltar.
3. Pulsa **Generar en Resolve**. Se crea una copia de tu línea de tiempo con los subtítulos; la original no cambia.

## Actualizar
Cuando hay una versión nueva, el panel lo avisa arriba y se instala con un botón.

## Quitar
Cierra Resolve y borra `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Workflow Integration Plugins\SubtitulosDinamicos`. Tus subtítulos están en `Documentos\KinetiSubs`.

Hecho por Marketea, con la colaboración de Claude.
