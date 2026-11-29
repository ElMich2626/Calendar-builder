# Calendar Builder

Generador de calendarios y agendas personalizables mediante archivos INI y hojas de estilo CSS, ejecutado directamente en el navegador.

Calendar Builder es una herramienta práctica para generar calendarios a partir de un período y eventos definidos en archivos INI. La presentación se puede modificar mediante hojas de estilo CSS independientes.

## Características

- Generación de calendarios a partir de un período definido.
- Eventos puntuales, recurrentes y de varios días.
- Organización de eventos mediante categorías.
- Incorporación de archivos INI adicionales y anidados.
- Avisos sobre problemas de configuración.
- Personalización visual mediante CSS.
- Impresión o guardado como PDF desde el navegador.

## Requisitos

- Navegador moderno con JavaScript habilitado.
- El programa fue probado en Brave. Se espera que funcione en otros navegadores basados en Chromium, aunque la compatibilidad no está garantizada.

No requiere instalación ni servidor: se ejecuta localmente en el navegador.

## Uso

1. Descargá o cloná el repositorio.
2. Abrí el archivo HTML de Calendar Builder en el navegador.
3. Cargá el archivo principal `Instrucciones.ini`.
4. Cargá también los archivos INI adicionales utilizados por la configuración.
5. Seleccioná una hoja de estilo CSS.
6. Generá y revisá el calendario.
7. Usá la función de impresión del navegador para imprimirlo o guardarlo como PDF.

Los archivos INI de ejemplo incluidos en el repositorio permiten probar el programa sin utilizar información personal.

## Configuración de `Instrucciones.ini`

El archivo principal define el período del calendario y contiene los eventos o las referencias a otros archivos INI.

### Período del calendario

La sección `[Calendario]` establece el período que se generará. Puede configurarse para un año, un rango de años o un rango de fechas.

```ini
[Calendario]
Periodo = 2027
```

Consultá el archivo `Instrucciones.ini` de ejemplo para ver la sintaxis exacta de los rangos admitidos.

### Eventos

Los eventos se escriben entre corchetes: primero la fecha y luego el nombre del evento.

```ini
[Eventos]
[26/07/2027][Evento de una fecha]
[26/07][Evento recurrente anual]
[10/08/2027 - 12/08/2027][Evento de varios días]
```

- `[dd/mm/yyyy][Evento]`: evento de una fecha específica.
- `[dd/mm][Evento]`: evento recurrente cada año.
- `[fecha inicial - fecha final][Evento]`: evento que abarca un intervalo de fechas.

### Categorías

Las categorías permiten agrupar eventos. Se escriben con el nombre entre corchetes, seguido de llaves:

```ini
[Cumples]{
    [26/07][Cumpleaños]
}
```

### Incorporar archivos INI

Se pueden incluir otros archivos INI escribiendo su nombre entre corchetes:

```ini
[Cumples]{
    [cumples_amigos.ini]
}
```

Los archivos incorporados pueden contener eventos y categorías. También se permiten incorporaciones anidadas.

### Comentarios

Las líneas que comienzan con `#` son comentarios y no se procesan como eventos.

```ini
# Este es un comentario
```

## Personalización con CSS

La apariencia del calendario se controla mediante archivos CSS externos. Podés seleccionar una hoja de estilo disponible o crear una nueva.

El HTML generado solo contiene la información (meses, días de la semana, días y eventos); todo lo visual lo define el CSS. Por eso, cambiando únicamente la hoja de estilo se obtiene otra presentación del mismo calendario.

Las hojas de estilo se encuentran en la carpeta `CSS/`:

- `Calendar-Builder-Plantilla.css`: plantilla comentada para crear tu propio diseño. Describe la estructura del HTML generado, con las clases y los atributos disponibles.
- `Calendar_Mensual.css`: diseño mensual listo para usar, con un mes por página en A4 horizontal.

Se podrán agregar nuevos diseños a medida que evolucione el proyecto.

## Ejemplo

El repositorio incluye archivos INI de ejemplo y `Calendar Builder DEMO.pdf`, un PDF que muestra el resultado generado a partir de esa configuración.

## Estado del proyecto

Calendar Builder v1.0 es la primera versión funcional. El proyecto continuará mejorándose y ampliándose con el tiempo, incluyendo nuevas hojas de estilo CSS.

# Desarrollo asistido por IA

Este proyecto fue desarrollado con asistencia de inteligencia artificial.

Las decisiones sobre el funcionamiento, la estructura y las características del proyecto fueron definidas durante el proceso de desarrollo, con revisión y validación de los resultados.

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).