# Calendar Builder - Especificaciones v1.0

> Documento maestro de especificaciones del proyecto.  
> Estado de referencia: versión v1.0 del proyecto y hoja de estilos CSS plantilla.

## Índice

[[1. Descripción general]]</br>
[[2. Objetivos del proyecto]]</br>
[[3. Arquitectura y archivos]]</br>
[[4. Formato de configuración INI]]</br>
[[5. Configuración del calendario]]</br>
[[6. Sistema de eventos]]</br>
[[7. Categorías]]</br>
[[8. Importación de archivos]]</br>
[[9. Validaciones y errores]]</br>
[[10. Registro de ejecución]]</br>
[[11. Generación del HTML]]</br>
[[12. Implementación de CSS]]</br>
[[13. Interfaz de usuario]]</br>
[[14. Impresión y PDF]]</br>
[[15. Compatibilidad y limitaciones conocidas]]</br>
[[16. Estado de desarrollo]]</br>
[[17. Criterios para futuras modificaciones]]</br>

---

## 1. Descripción general

Calendar Builder es una herramienta para generar calendarios y agendas a partir de instrucciones definidas en archivos `.ini`.

La implementación v1.0 consiste en un archivo HTML con JavaScript que lee un archivo principal `Instrucciones.ini`, procesa los eventos y genera el HTML del calendario. La presentación visual se controla mediante hojas de estilo CSS externas. La distribución inicial incluye una hoja CSS de ejemplo y plantilla; los diseños finales se incorporarán posteriormente como hojas independientes.

El proyecto se publica en GitHub como una aplicación de uso local en el navegador. Una interfaz web alojada puede evaluarse en el futuro, si resulta compatible con las capacidades de lectura de archivos requeridas.

## 2. Objetivos del proyecto

- Generar calendarios a partir de archivos `.ini`.
- Permitir definir un período de fechas concreto.
- Admitir eventos puntuales, recurrentes y de varios días.
- Organizar eventos mediante categorías personalizadas.
- Importar eventos desde múltiples archivos `.ini`.
- Incorporar feriados como eventos ordinarios mediante categorías e importaciones.
- Mostrar todos los eventos que coincidan en una misma fecha.
- Separar completamente la lógica de generación de la presentación visual.
- Permitir que distintos archivos CSS transformen la presentación del calendario sin modificar la lógica de generación. Los diseños previstos incluyen calendario mensual, semanal y agenda personal.
- Permitir imprimir el calendario o guardarlo como PDF desde el navegador.
- Mantener un registro de advertencias y errores de ejecución.

## 3. Arquitectura y archivos

### 3.1. Estructura prevista

```text
Calendar Builder/
├── Calendar Builder.html
├── Calendar Builder.css
├── Calendar Builder - Plantilla.css
├── Instrucciones.ini
├── Eventos/
│   ├── Familia.ini
│   ├── Aniversarios.ini
│   ├── Cumpleanios Familia.ini
│   ├── Cumpleanios Amigos.ini
│   ├── Feriados Argentina.ini
│   └── Feriados Uruguay.ini
└── README.md
```

Los nombres y archivos de ejemplo representan la estructura prevista del proyecto. Los archivos importados pueden variar según la configuración de cada usuario.

### 3.2. Responsabilidades

| Archivo o componente | Responsabilidad |
|---|---|
| `Calendar Builder.html` | Interfaz, lógica JavaScript, lectura y procesamiento de instrucciones y generación del HTML |
| `Calendar Builder.css` | Hoja de estilos de ejemplo utilizada como base de referencia |
| `Instrucciones.ini` | Configuración principal del calendario, eventos e importaciones |
| Archivos `.ini` de eventos | Almacenar eventos y categorías reutilizables; pueden organizarse en carpetas según el uso |
| Archivos de eventos | Almacenar eventos, incluidos feriados, de distintos tipos o regiones |
| `Calendar Builder - Plantilla.css` | Ejemplo comentado y plantilla de estilos personalizable |
| `README.md` | Documentación de uso y del proyecto |

La lógica JavaScript no debe depender de una distribución visual específica. El CSS debe poder cambiar la presentación sin tener que reescribir el parser de instrucciones.

## 4. Formato de configuración INI

El proyecto utiliza un formato `.ini` propio, adaptado a las necesidades de Calendar Builder.

### 4.1. Comentarios

Las líneas que comienzan con `#` son comentarios y no deben procesarse como instrucciones.

### 4.2. Secciones

Las secciones principales se identifican mediante corchetes:

```ini
[Calendario]
[Eventos]
```

### 4.3. Ejemplo de archivo principal

```ini
# ==========================================
# CALENDAR BUILDER
# ==========================================

[Calendario]
Periodo = 01/01/2026 - 31/12/2026

[Eventos]

[15/03/2026][Comienzo de clases]
[20/05][Aniversario]
[15/06/2026 - 20/06/2026][Vacaciones]

[Cumples]{
    [15/03][Persona A]
    [20/05][Persona B]
}

[Aniversarios]{
    [Aniversarios.ini]
}

[Feriados]{
    [Feriados Argentina.ini]
    [Feriados Uruguay.ini]
}

[Familia.ini]
```

Los feriados se incorporan dentro de `[Eventos]` como una categoría ordinaria. Los archivos importados utilizan la misma sintaxis que cualquier otro archivo de eventos.

## 5. Configuración del calendario

La sección `[Calendario]` define el período que se debe generar.

### 5.1. Formatos admitidos para `Periodo`

Se admiten las siguientes variantes:

| Formato | Ejemplo | Resultado |
|---|---|---|
| Un año | `Periodo = 2027` | Todo el año 2027 |
| Rango de años | `Periodo = 2026 - 2028` | Desde el 1 de enero de 2026 hasta el 31 de diciembre de 2028 |
| Fechas exactas | `Periodo = 01/01/2026 - 26/07/2026` | Desde la fecha inicial hasta la fecha final indicadas |

El inicio y el fin del período deben estar definidos. El programa no debe inferir fechas faltantes.

### 5.2. Período inválido

Si el período no puede interpretarse o validarse, se debe detener la generación del calendario y registrar el error correspondiente.

## 6. Sistema de eventos

Los eventos se definen mediante fechas entre corchetes, seguidas por el nombre del evento entre otro par de corchetes.

### 6.1. Evento puntual con año

Formato:

```ini
[dd/mm/aaaa][Nombre del evento]
```

Ejemplo:

```ini
[15/03/2026][Comienzo de clases]
```

Es un evento asociado a una fecha específica y no se repite automáticamente en otros años.

### 6.2. Evento recurrente anual

Formato:

```ini
[dd/mm][Nombre del evento]
```

Ejemplo:

```ini
[20/05][Aniversario]
```

Se repite cada año dentro del período generado.

### 6.3. Evento de varios días

Formato:

```ini
[fecha inicial - fecha final][Nombre del evento]
```

Ejemplo:

```ini
[15/06/2026 - 20/06/2026][Vacaciones]
```

Los rangos pueden especificar el año en ambas fechas o no especificarlo en ninguna.

- Si ambas fechas incluyen año, el rango corresponde a fechas concretas.
- Si ninguna incluye año, el rango es recurrente anual.
- No se admite que solo una de las fechas incluya año.

### 6.4. Rangos recurrentes que cruzan de año

Los rangos recurrentes pueden cruzar diciembre y enero. Por ejemplo, un evento que comienza en diciembre y termina en enero debe poder representarse como un mismo rango recurrente.

### 6.5. Fechas especiales

- Los eventos del 29/02 se omiten en los años no bisiestos.
- Cada omisión por año no bisiesto debe generar un warning.
- Los eventos que quedan fuera del período no deben crear días adicionales fuera del calendario solicitado.
- Si varios eventos coinciden en una fecha, todos deben mostrarse.

### 6.6. Rangos inválidos

Cuando un evento con año definido tiene una fecha final anterior a la fecha inicial, se debe registrar un warning y omitir ese evento.

## 7. Categorías

Las categorías permiten organizar eventos y aplicarles estilos visuales desde CSS.

### 7.1. Sintaxis

```ini
[Nombre de categoría]{
    [15/03][Evento de ejemplo]
    [20/05/2026][Otro evento]
}
```

### 7.2. Categorías personalizadas

No existe una lista cerrada de categorías. El usuario puede crear categorías con nombres propios.

### 7.3. Herencia de categoría

- Los eventos definidos dentro de una categoría heredan esa categoría.
- Las importaciones realizadas dentro de una categoría heredan la categoría contenedora.
- Una importación realizada fuera de una categoría conserva las categorías originales definidas en el archivo importado.

### 7.4. Mayúsculas y minúsculas

Los nombres de categorías que solo difieren en mayúsculas o minúsculas deben considerarse equivalentes.

Se debe conservar una escritura canónica para representar la categoría en el resultado.

## 8. Importación de archivos

### 8.1. Sintaxis

Los archivos se importan indicando su nombre entre corchetes:

```ini
[Familia.ini]
```

También pueden importarse dentro de una categoría:

```ini
[Cumples]{
    [Cumpleanios Familia.ini]
    [Cumpleanios Amigos.ini]
}
```

### 8.2. Múltiples archivos

Se permite importar varios archivos en una misma configuración.

### 8.3. Importaciones anidadas

Un archivo importado puede importar otros archivos. Se permite la anidación de importaciones.

### 8.4. Archivo inexistente

Si un archivo importado no existe o no puede encontrarse, se debe registrar un warning y continuar con el procesamiento de las demás instrucciones.

### 8.5. Importación circular

Si una cadena de importaciones vuelve a intentar cargar un archivo que ya se encuentra en la rama de importación actual, se debe detectar la circularidad, registrar un warning y cortar esa rama.

El resto del procesamiento debe continuar.

## 9. Validaciones y errores

El programa debe distinguir entre errores que impiden generar el calendario y problemas localizados que permiten continuar.

| Situación | Comportamiento |
|---|---|
| Período inválido | Detener la generación |
| Evento inválido | Registrar warning y omitir solo ese evento |
| Fecha final anterior a la inicial en un evento con año | Registrar warning y omitir el evento |
| Archivo importado inexistente | Registrar warning y continuar |
| Importación circular | Registrar warning y cortar esa rama |
| Evento del 29/02 en año no bisiesto | Omitir esa ocurrencia y registrar warning |

Los warnings de eventos inválidos deben incluir, cuando corresponda, el nombre del evento y la información de la fecha o del error que provocó su omisión.

## 10. Registro de ejecución

El registro permite consultar los eventos procesados, advertencias y errores.

### 10.1. Formato y contenido

El registro contiene entradas de ejecución con información de nivel, como `WARNING`, y los detalles del problema detectado.

### 10.2. Presentación en la interfaz

Desde la versión v0.4, el registro se muestra en una pestaña propia de la interfaz denominada `Log`.

- El contenido se presenta dentro de un elemento `<pre id="cb-log-content">`.
- El encabezado del registro es `CALENDAR BUILDER - REGISTRO DE EJECUCIÓN`.
- Se incluye una marca temporal.
- Se muestran las entradas almacenadas durante la ejecución.
- El registro se actualiza al finalizar la generación o cuando se produce un error de configuración o una excepción.

### 10.3. Advertencias visibles

- Si se produce un único warning, se muestra el mensaje correspondiente en la interfaz.
- Si se producen dos o más warnings, se muestra la cantidad y se indica que se consulte la pestaña `Log`.
- Si no se producen warnings, no se muestra el aviso.
- Los avisos se limpian al comenzar una nueva generación.
- Los warnings no deben aparecer en la impresión o PDF.

### 10.4. Descarga del registro

La descarga del archivo `Calendar Builder.log` fue reemplazada por la pestaña `Log` en la interfaz. El botón y el código de descarga fueron retirados en v0.4.

## 11. Generación del HTML

El HTML generado debe representar la información del calendario de forma semántica y estructurada.

### 11.1. Independencia de la presentación

La estructura HTML debe exponer clases y atributos `data-*` que permitan al CSS identificar:

- Calendarios.
- Meses.
- Días.
- Fechas.
- Eventos.
- Categorías.
- Inicio y final de rangos de eventos.

Los nombres concretos de clases y atributos deben mantenerse consistentes entre el generador y las hojas de estilo.

### 11.2. Distribución visual

El JavaScript no debe imponer una distribución mensual, anual o de agenda. Esa responsabilidad corresponde al CSS.

### 11.3. Información del rango

Los inicios y finales de eventos de varios días deben estar representados en el HTML para que el CSS pueda aplicar el diseño correspondiente.

### 11.4. Días fuera del período

Los eventos que queden fuera del período no deben provocar la generación de días adicionales fuera de los límites configurados.

## 12. Implementación de CSS

El CSS es un componente independiente y controla la presentación del calendario generado.

### 12.1. Objetivo

Permitir que el mismo HTML pueda mostrarse mediante diferentes diseños sin modificar la lógica que procesa los archivos `.ini`.

### 12.2. Diseños previstos

La intención es crear hojas de estilos independientes para distintas formas de visualizar la información:

- Calendario mensual.
- Calendario semanal.
- Agenda personal.

Estos diseños se incorporarán posteriormente. La versión v1.0 incluye únicamente la plantilla CSS, no las hojas de estilos finales.

### 12.3. CSS incluido en la versión v1.0: plantilla

La versión v1.0 incluye `Calendar Builder - Plantilla.css`, una hoja de estilos de ejemplo basada en `Calendar Builder.css`. Está comentada, organizada por secciones y contiene una paleta de colores modificable al comienzo del archivo.

La plantilla sirve como punto de partida para crear estilos propios. No representa todavía los diseños finales de calendario mensual, semanal o agenda personal.

La primera propuesta visual de calendario mensual que sirvió como referencia para la plantilla contemplaba:

- Papel A4 en orientación horizontal.
- Un mes por hoja.
- Mes identificado mediante un título en la parte superior.
- Semana distribuida en siete columnas.
- Cuadrícula mensual con seis filas para cubrir todos los posibles calendarios mensuales.
- Bordes finos y grises entre las celdas.
- Fondo blanco.
- Tipografía gris, sencilla y sin adornos.
- Fechas ubicadas en la parte superior de cada celda.
- Eventos ubicados debajo de la fecha.
- Diferenciación visual de eventos mediante clases CSS y categorías.
- Estilos específicos para pantalla e impresión.

Estas características son una referencia para el futuro diseño mensual, no una descripción de una hoja final incluida en v1.0.

### 12.4. Selectores de referencia de la plantilla CSS

La plantilla toma como referencia los siguientes selectores de `Calendar Builder.css`:

| Selector | Uso previsto |
|---|---|
| `.cb-calendar` | Contenedor general del calendario |
| `.cb-month` | Contenedor de un mes |
| `.cb-month-title` | Título del mes |
| `.cb-days` | Cuadrícula de días |
| `.cb-day` | Celda de un día |
| `.cb-date` | Número o fecha del día |
| `.cb-day-events` | Contenedor de eventos del día |
| `.cb-event` | Evento individual |
| `.cb-event-name` | Nombre del evento |
| `.cb-event-endpoint` | Indicador de inicio o final de un evento |

Estos selectores describen la estructura utilizada como referencia por la plantilla. Deben coincidir con el HTML generado; la correspondencia debe verificarse al desarrollar cada hoja de estilos de uso final.

### 12.5. Encabezados y alineación de los días

Para representar correctamente una cuadrícula mensual, el HTML debe incluir los nombres de los días de la semana y las celdas vacías necesarias para alinear el primer día del mes.

La hoja CSS por sí sola no puede determinar de forma fiable qué fecha corresponde a cada posición si esa información no está representada en el HTML. Este punto debe verificarse antes de implementar el diseño mensual final.

## 13. Interfaz de usuario

### 13.1. Selección de archivos

La interfaz permite seleccionar directamente el archivo `Instrucciones.ini`.

También incluye un selector opcional de carpeta para facilitar el acceso a archivos importados.

### 13.2. Pestañas

La interfaz cuenta con dos pestañas:

- `Vista previa`: muestra el calendario generado.
- `Log`: muestra el registro de ejecución.

### 13.3. Botones

Los botones principales son:

- `Generar calendario`.
- `Imprimir / Guardar calendario`.

El botón de descarga del log fue eliminado en v0.4.

### 13.4. Estados y avisos

La interfaz muestra el estado de la operación, los errores de configuración y los warnings correspondientes.

## 14. Impresión y PDF

La impresión se realiza mediante la función de impresión del navegador (`window.print()`).

El usuario puede utilizar la opción del navegador para guardar el resultado como PDF.

La impresión debe mostrar el calendario y no los controles de la aplicación.

En la versión v0.4, el CSS de impresión del HTML:

- Oculta el encabezado y el panel de carga.
- Oculta las pestañas.
- Oculta los estados y avisos.
- Oculta el panel del log.
- Fuerza la visualización del panel de vista previa, incluso si la pestaña seleccionada era `Log`.

La hoja de estilos `Calendar Builder.css` añade las reglas de impresión para A4 horizontal y un mes por página.

## 15. Compatibilidad y limitaciones conocidas

- La primera implementación está basada en HTML, CSS y JavaScript ejecutados en el navegador.
- La lectura de archivos y carpetas depende de las capacidades y permisos disponibles en el navegador.
- La selección de carpeta es opcional.
- El proyecto todavía no cuenta con una interfaz web alojada en GitHub.
- La versión v1.0 incluye una CSS plantilla comentada; las hojas finales mensual, semanal y de agenda personal quedan para futuras versiones.
- La referencia visual requiere encabezados de días de la semana y celdas de alineación; la generación de esos elementos está pendiente.
- La sintaxis JavaScript de la versión v0.10 fue validada con `node --check`, pero la interfaz y la impresión todavía deben probarse en un navegador real.

## 16. Estado de desarrollo

### 16.1. Versiones del HTML

| Versión | Cambios principales |
|---|---|
| Original | Primera versión del proyecto |
| v0.2 | Selector directo de INI, selector opcional de carpeta y mejoras en el análisis del período |
| v0.3 | Warnings visibles en la interfaz |
| v0.4 | Pestañas Vista previa y Log, registro dentro de la interfaz, mejoras en warnings y ajustes de impresión |
| v0.5 | Selector de CSS independiente y aislamiento del CSS de calendario |
| v0.6 | Navegación de páginas en la vista previa |
| v0.7 | Ajustes de posición de navegación y proporción de la vista previa |
| v0.8 | Vista previa a ancho completo con proporción A4 horizontal |
| v0.9 | Selectores de archivos reorganizados en una fila adaptable |
| v0.10 | Eliminación de la sección especial de feriados; pasan a ser eventos ordinarios |
| v1.0 | Primera versión funcional publicada; incluye README, LICENSE, ejemplos INI y una CSS plantilla comentada |

### 16.2. Versión v0.2

- Se añadió un selector directo para `Instrucciones.ini`.
- Se añadió un selector opcional de carpeta para recursos importados.
- Se aclaró el comportamiento del selector de carpetas.
- Se mejoró `parsePeriod` para admitir año, rango de años y fechas exactas.
- Se permitió `Origen =` vacío cuando `Mostrar = no`.
- Se validó la sintaxis JavaScript.
- No se realizó una prueba completa en navegador.

### 16.3. Versión v0.3

- Se añadió un aviso visual para warnings.
- Un único warning muestra su mensaje.
- Dos o más warnings muestran la cantidad y una indicación para consultar el registro.
- El aviso anterior se limpia al iniciar una nueva generación.
- Se validó la sintaxis JavaScript.

### 16.4. Versión v0.4

- Los warnings no aparecen en la impresión o PDF.
- Los warnings de eventos inválidos incluyen el nombre del evento.
- Se añadieron las pestañas `Vista previa` y `Log`.
- El log se representa dentro de la interfaz.
- Se eliminó el botón y el código de descarga del log.
- Se ajustó el mensaje para dos o más warnings.
- La impresión fuerza la vista previa del calendario aunque esté seleccionada la pestaña Log.
- Se validó la sintaxis JavaScript con `node --check`.
- Se comprobó que no quedaran referencias al mecanismo de descarga anterior.
- No se realizó una prueba completa en navegador.

### 16.5. Versión v0.10

- Se eliminó el procesamiento especial de la sección `[Feriados]`.
- Se retiraron los parámetros `Mostrar` y `Origen` para feriados.
- Los feriados se definen como eventos comunes dentro de `[Eventos]`.
- Se pueden agrupar bajo la categoría `[Feriados]{ ... }`.
- Los archivos de feriados se importan dentro de esa categoría y heredan `Feriados`.
- Se eliminó la carga separada de archivos de feriados.
- Los feriados utilizan el mismo parser, expansión de importaciones, validación y tratamiento de categorías que los demás eventos.

### 16.6. Archivos de referencia de la versión v1.0

- Aplicación HTML: archivo principal de Calendar Builder.
- CSS: `Calendar Builder - Plantilla.css`.
- Configuración y eventos: `Instrucciones.ini` y archivos `.ini` de ejemplo.
- Documentación: `README.md`, `LICENSE` y este documento de especificaciones.

La CSS plantilla es un ejemplo comentado y personalizable. No es una hoja de estilos final para una vista específica.

### 16.7. Próximo trabajo

1. Verificar la estructura HTML generada y la correspondencia con los selectores CSS.
2. Completar, si todavía es necesario, los encabezados de los días de la semana y las celdas de alineación mensual.
3. Desarrollar hojas de estilos de uso final independientes para calendario mensual, calendario semanal y agenda personal.
4. Probar cada diseño en pantalla.
5. Comprobar la impresión y el guardado como PDF de cada diseño.

## 17. Criterios para futuras modificaciones

- Mantener separadas la lógica JavaScript, la estructura HTML y la presentación CSS.
- No introducir en JavaScript decisiones visuales que correspondan a CSS.
- No modificar funcionalidades existentes al trabajar en una parte independiente del proyecto, salvo que sea necesario y se acuerde.
- Mantener la compatibilidad con el formato `.ini` definido en este documento.
- Conservar el comportamiento de warnings y errores establecido.
- Cuando se modifique el generador HTML, comprobar que las hojas CSS sigan teniendo acceso a toda la información necesaria.
- Validar la sintaxis JavaScript después de cada modificación.
- Distinguir entre validación sintáctica y pruebas reales en navegador.
- Mantener un historial de versiones y registrar los cambios relevantes.
- La versión publicada v1.0 incluye una CSS plantilla; las hojas de estilos de uso final se incorporarán en futuras actualizaciones.
