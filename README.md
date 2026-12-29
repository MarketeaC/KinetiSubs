# KinetiSubs

Subtítulos dinámicos para DaVinci Resolve Studio: el panel escucha tu video, reparte las palabras en tres tipografías y las genera como Text+ editables, cada una con su animación.

**Necesitas:** Windows 10 u 11 y DaVinci Resolve **Studio** 21.2.1 o posterior.

## Instalar
1. Descarga `Instalar-KinetiSubs-….msi` de la [última versión](../../releases/latest) y ábrelo. Si sale «Windows protegió su PC», pulsa «Más información» › «Ejecutar de todas formas» ([¿por qué sale?](#el-aviso-de-windows)).
2. Cierra DaVinci Resolve y vuelve a abrirlo.
3. Abre tu proyecto y ve a **Área de trabajo › Integraciones de dinámicas de trabajo › KinetiSubs** (Workspace › Workflow Integrations).

Si el panel dice que Resolve no responde, espera a que termine de cargar. Si sigue igual, en Preferencias › Sistema › General pon «Programación externa mediante» (External scripting using) en «Local», guarda y reinicia Resolve.

### El aviso de Windows
«Windows protegió su PC» sale porque el instalador todavía no lleva firma digital y Windows no conoce al editor. No significa que haya encontrado un virus.

El instalador de la versión 1.13.2 se analizó en VirusTotal el 26 de diciembre de 2026 y ninguno de los 63 antivirus lo marcó: [ver el análisis](https://www.virustotal.com/gui/file/c698de8341435372187b39b00bf4704dd543357c107a828cb08f603dab9fe246). Descárgalo siempre desde esta página.

### Sin el instalador
Si prefieres no usar el instalador, puedes copiar los archivos a mano:

1. Descarga `KinetiSubs-….zip` de la [última versión](../../releases/latest).
2. Pega esta ruta en la barra de direcciones del Explorador de archivos y pulsa Intro:

   `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Workflow Integration Plugins`

   Si la última carpeta no existe, créala con ese mismo nombre dentro de `Support`.
3. Crea ahí una carpeta llamada `SubtitulosDinamicos`.
4. Abre el `.zip`, copia todo lo que hay dentro y pégalo en esa carpeta. El archivo `manifest.xml` tiene que quedar directamente en `SubtitulosDinamicos`, no en una subcarpeta.
5. Cierra DaVinci Resolve y vuelve a abrirlo.

Las actualizaciones funcionan igual, con el botón del panel.

## Usar
1. Con la línea de tiempo de tu video abierta, pulsa **Crear subtítulos**.
2. Corrige el texto y cambia lo que quieras resaltar.
3. Pulsa **Generar en Resolve**. Se crea una copia de tu línea de tiempo con los subtítulos; la original no cambia.

## Actualizar
Cuando hay una versión nueva, el panel lo avisa arriba y se instala con un botón.

## Reparar
Si el panel dice que falta un archivo o deja de funcionar, cierra Resolve y vuelve a abrir el instalador de la misma versión: pulsa **Reparar archivos**. Tus subtítulos se conservan.

## Quitar
Cierra Resolve y ve a **Configuración de Windows › Aplicaciones › KinetiSubs › Desinstalar**. Si no aparece ahí (versiones 1.13.1 y anteriores, o copia a mano), borra `C:\ProgramData\Blackmagic Design\DaVinci Resolve\Support\Workflow Integration Plugins\SubtitulosDinamicos`. Tus subtítulos están en `Documentos\KinetiSubs`.

Hecho por Marketea, con la colaboración de Claude.
