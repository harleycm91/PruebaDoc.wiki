# Documentación Técnica de AppSheet Bitácora de Proyectos
Palabras o frases en _"cursiva"_ explicadas en el punto 10.1 del documento. s

## 1. Introducción
Esta aplicación nació gracias a la necesidad de mantener un registro de las visitas semanales a los diferentes proyectos que están relacionados o a cargo de ciertos empleados de Construplaza. 

Como su título lo explica, consiste en una bitácora que almacena el registro y los datos respectivos a una visita o inspección, entre ellos, imágenes como evidencia para el respaldo y visualización del proceso, fecha y hora de la misma, el _"inspector"_ asociado, comentarios, documento y hasta un posible recordatorio si fuera necesario.

En la línea de tiempo donde surgió esta necesidad, la aplicación se desarrolló con el complemento de Google llamado _"AppSheet"_, la cual es una plataforma que permite crear aplicaciones móviles y web sin código de programación. Esta utiliza los datos de una hoja de cálculo para construir la aplicación personalizada, facilitando la gestión de información que se solicitó.

## 2. Descripción del Sistema

### 2.1 Funcionalidades
- **Creación de Inspección:** Funcionalidad principal, almacena el registro, la información y los datos de una inspección.
- **Edición de Inspección:** Solo el inspector relacionado puede editar su inspección, sin embargo, no todos los datos son editables, solo los permitidos.
- **Visualización de Inspecciones propias:** Cada inspector al ingresar a la aplicación tiene la capacidad de visualizar sus inspecciones creadas.
- **Visualización de todas las Inspecciones:** Todas las personas con acceso a la aplicación tienen la capacidad de revisar todas las inspecciones creadas y buscar la necesaria según se necesite.
- **Visualización de Seguimientos:** Si un inspector a la hora de crear una inspección seleccionó que ocupa seguimiento, podrá visualizar los pendientes en esta vista.
- **Creación de Proyecto:** Un inspector tiene la posibilidad de crear un nuevo proyecto encontrándose en la ubicación del mismo. A este se le da un nombre, un cliente relacionado, posibles constructoras, el departamento relacionado, quién lo creó y la fecha de su creación.
- **Edición de Proyecto:** Los inspectores pueden editar los detalles de un proyecto, aunque no es permitido modificar ciertos datos como lo es el nombre y ubicación del mismo.
- **Visualización de Proyectos en el mapa:** Se creó una vista para visualizar los proyectos creados utilizando el mapa de Google donde cada punto será un proyecto distinto.
- **Visualización de Proyectos en lista:** Existe también una vista que muestra la información de los proyectos en una tabla para una búsqueda más específica y rápida.
- **Gestión de Tipos de Inspección:** Cada inspección es diferente, por lo cual es categorizada con un tipo para diferenciarlas. Es posible modificar las existentes o crear uno nuevo que se ajuste a las nuevas necesidades.
- **Recordatorio vía correo electrónico:** Se automatizó un proceso que se encarga de recordar al inspector que ese día tiene un seguimiento programado.

### 2.2 Requisitos del Sistema
- Conexión a internet.
- Cuenta de Google incluida en la organización de Construplaza.
- Dispositivo móvil con cámara para capturar las fotos de las inspecciones.

### 2.3 Arquitectura del Sistema

#### 2.3.1 Componentes principales
A continuación se describen cada uno de los bloques que forma un AppSheet: 
- **Datos:** Módulo encargado de gestionar todo lo relacionado a la data tratada como tabla en la que se basa toda la aplicación. Cada dato o tabla que se muestra en la parte izquierda es una pestaña u hoja de cálculo de Google, y al seleccionarla, se visualizan las columnas de la misma, donde permite modificar y agregarles toda la configuración necesaria.
- **Vistas:** Sección encargada de manipular las opciones del menú y las vistas, en otras palabras pantallas, que la aplicación ofrece. Cada vista está relacionada a una tabla, con una relación de una a muchas, donde una tabla puede tener muchas vistas pero una vista solo puede estar relacionada a una tabla. Estas vistas ofrecen una variedad de tipos de visualización, se escoge el que más se ajuste a la data.
- **Acciones:** Segmento estructurado por las tablas de información de la aplicación, cada tabla tiene distintas acciones las cuales se basan en el modelo de "CRUD" (Create, Read, Update, Delete) equivalentes a las acciones de crear, ver, editar y eliminar los registros de datos. Estas acciones pueden ser condicionadas según las necesidades para que solo usuarios permitidos puedan ejecutarlas.
- **Bots:** AppSheet ofrece este módulo que permite estar alerta a un evento específico para ejecutar un proceso lanzado por un registro de una tabla, por ejemplo, para esta aplicación se envía un correo automático al inspector si este coordinó un recordatorio ese día relacionado a una inspección específica.
- **Chats:** Es posible crear una aplicación de AppSheet que esté relacionada a un Chat de Google, todo depende de las necesidades, ejemplo, se puede configurar un bot que en vez de enviar un correo electrónico, envíe un mensaje a un chat donde estarán las personas interesadas a la acción o evento programado.
- **Inteligencia:** Debido a la alta demanda en los últimos años de la Inteligencia Artificial, AppSheet tiene la capacidad de utilizar ciertas funciones según sea necesario, ejemplo, a lo largo de los bloques se evidencian sugerencias lanzadas tras el análisis de los datos de la aplicación.
- **Seguridad:** En esta sección se configura la seguridad general de la aplicación, para esta aplicación se escogió el proveedor de Google. Acá se muestran todas las opciones configurables para añadir la capa de seguridad deseada.
- **Configuración:** En este bloque se configura detalles de la aplicación tales como su nombre, descripción, categoría, propósito, tema, marca, logo, localización para ajustar al idioma español, entre otros.
- **Gestión:** Módulo encargado de gestionar el versionamiento, monitoreo, estadísticas y colaboraciones de la aplicación.
- **Aprender:** Sección que ofrece AppSheet para explorar sus funcionalidades y aprender sobre la creación de aplicaciones utilizando esta plataforma.

#### 2.3.2 Diagrama de flujo
![Diagrama de flujo](https://github.com/harleycm91/PruebaDoc/blob/main/DocSpace/BitacoraProyectos/DiagramaFlujo.drawio.png)

## 3. Especificaciones Técnicas

### 3.1 Lenguajes de Programación
- Ninguno. 

### 3.2 Herramientas y Tecnologías
- **AppSheet de Google:**  plataforma que permite crear aplicaciones móviles y web sin necesidad de programación. Utiliza hojas de cálculo como base de datos, lo que facilita el desarrollo de aplicaciones personalizadas para gestionar datos y procesos. Ideal para soluciones rápidas y eficientes.
- **Google Drive:** herramienta utilizada como almacenamiento principal para los datos que forman y dan sentido a la aplicación.
    
### 3.3 Base de Datos
Debido a la naturaleza de la tecnología utilizada, el almacenamiento de los datos es gestionado mediante una hoja de cálculo alojada en la nube de Google Drive. Hasta que se requiera mayor profundidad seguirá implementado de esta manera.

## 4. Diseño del Sistema

### 4.1 Diagrama Entidad - Relación
![Diagrama Entidad - Relación](https://github.com/harleycm91/PruebaDoc/blob/main/DocSpace/BitacoraProyectos/EntidadRelacion.drawio.png)

### 4.2 Wireframes de la interfaz de usuario
[Ver en el Proyecto de Figma](https://www.figma.com/design/1lGgiYbnNolFcLRfxYXNBv/Norberth-Fitoria?node-id=0-1&t=ykVnMLKasEYd03gX-1)
    
### 4.3 Flujos de navegación

#### 4.3.1 Para la creación de una Inspección:

1. Se abre AppSheet desde el dispositivo a conveniencia.
2. Se inicia sesión con Google utilizando la cuenta empresarial de Construplaza. 
3. En la pestaña llamada "Mis Inspecciones" en la esquina inferior derecha debe existir un botón circular con la acción de "AGREGAR" una nueva inspección, darle click.
4. En esta vista se debe seleccionar y añadir cada uno de los datos solicitados. Los que presentan un asterizco (*) significa que son obligatorios, los que no, son opcionales y los demás son rellenados automáticamente con el propósito de evitar alterar los mismos de manera maliciosa por parte del agente.
5. Una vez agregada toda la información relacionada a la nueva inspección se debe presionar el botón de "Guardar" colocado en la parte inferior de la vista.
6. En el momento que se guarde exitosamente la inspección, se creará el registro respectivo de la misma y será visible en las diferentes pestañas.
***

#### 4.3.2 Para la creación de un Proyecto:

1. Se abre AppSheet desde el dispositivo a conveniencia.
2. Se inicia sesión con Google utilizando la cuenta empresarial de Construplaza. 
3. En la pestaña llamada "Proyectos" en la esquina inferior derecha debe existir un botón circular con la acción de "Nuevo", darle click.
4. En esta vista se debe añadir cada uno de los datos solicitados. Los que presentan un asterizco (*) significa que son obligatorios, los que no, son opcionales. La ubicación es ingresada automáticamente ya que se debe estar en la ubicación del proyecto para crearse.
5. Una vez agregada toda la información relacionada al proyecto nuevo se debe presionar el botón de "Guardar" colocado en la parte superior de la vista.
6. En el momento que se guarde exitosamente el proyecto, se creará el registro respectivo del mismo y será visible en las diferentes pestañas.

## 5. Desarrollo

### 5.1 Explicación del Código
AppSheet es una plataforma que no necesita código de programación, sin embargo, entre sus capacidades existe un mundo de funciones y expresiones propias para validar y obtener información, la documentación se adjunta en el siguiente enlance: [Funciones y Expresiones de AppSheet](https://support.google.com/appsheet/table/10104782).

Se hizo uso de estas para los siguientes escenarios:
***
#### 5.1.1 Para obtener todas las inspecciones filtradas por inspector, se utilizó la siguiente condición en la vista llamada _Mis Inspecciones_:
```
[Inspector].[Correo] = USEREMAIL()
```
Esta condición busca entre todas los registros de inspecciones almacenadas en la aplicación y retorna únicamente las inspecciones donde el correo del inspector `[Inspector].[Correo]` sea igual `(=)` al correo del agente que actualmente esté utilizando la aplicación [`USEREMAIL()`](https://support.google.com/appsheet/answer/10108210?sjid=7868664954284690154-NA).
***
#### 5.1.2 Para obtener las inspecciones de la última semana de todos los agentes sin importar el día en el que se consulte, se utilizó la siguiente condición en la vista llamada _Reporte Global (Última Semana)_:
```
AND( [Fecha] > EOWEEK(TODAY() - 13)  , [Fecha] < EOWEEK(TODAY() - 7) )
```
La función [`EOWEEK()`](https://support.google.com/appsheet/answer/10108191?sjid=15880721117440111114-NA) retorna el último día de la semana de la fecha enviada como parámetro. 

Al colocarse en una validación con el operador [`AND()`](https://support.google.com/appsheet/answer/10107398?hl=en&ref_topic=10104782&sjid=15880721117440111114-NA) el dato `[Fecha]` de la inspección tiene que ser mayor (`>`) al último día de la semana de la fecha actual [`TODAY()`](https://support.google.com/appsheet/answer/10108286?sjid=7868664954284690154-NA) menos (`-`) trece días.

De igual manera, el dato `[Fecha]` de la inspección tiene que ser menor (`<`) al último día de la semana de la fecha actual `TODAY()` menos (`-`) siete días.

Esto genera un rango que independientemente el día de la semana **actual** en el que se consulten las inspecciones, el sistema retorne las correspondientes de la semana **anterior** desde el lunes hasta el viernes. 

La razón por la cual se decidió utilizar esta lógica nació de la necesidad de la correcta inclusión de inspecciones ya que si se utilizaba la siguiente expresión: 
```
[Fecha] > TODAY() - 7
```
las inspecciones que se realizaron el lunes de la semana **anterior**, al consultarlas el día viernes de la semana **actual**, no entran en la condición.
***
#### 5.1.3 Como usuario loggeado, para obtener las inspecciones realizadas durante la semana anterior en la vista llamada _Reporte de Mi Última Semana_ se utilizó:

```
AND( 
[Fecha] > EOWEEK(TODAY() - 13), 
[Fecha] < EOWEEK(TODAY() - 7),
[Inspector].[Correo] = USEREMAIL()
)
```
Esta validación es creada con la lógica del punto 5.1.1 y el 5.1.2 en conjunto, con el propósito de obtener las inspecciones realizadas durante la semana anterior que hayan sido creadas por el usuario que está haciendo uso de la aplicación. 
***
#### 5.1.4 Para obtener las inspecciones que se les haya configurado un que requieran de seguimiento, esto para la vista llamada _Mis Seguimientos_:
```
AND([Seguimiento Si/No]="Yes", [Inspector].[Correo]=USEREMAIL())
```
Esta condición obtiene el dato llamado `[Seguimiento Si/No]` de una inspección y valida que sea igual (`=`) a `Yes` que vendría siendo el conocido `true` en programación, de igual manera las filtra por medio del usuario registrado con la validación que se muestren solo las del mismo, y así retorna todas las inspecciones que el usuario registrado tenga con un seguimiento pendiente.

## 6. Implementación

### 6.1 Guía de Instalación
Existen varias opciones para utilizar la aplicación, se detallan a continuación:
- Desde cualquier navegador web:
    - Por medio del siguiente enlace [AppSheet Bitácora de Proyectos](https://www.appsheet.com/start/57eb5bbe-3da2-4e2a-b329-a83817f08084)
- Creando un Shortcut de la aplicación:
    - Por medio del siguiente enlace [Crear Shorcut](https://www.appsheet.com/newshortcut/57eb5bbe-3da2-4e2a-b329-a83817f08084)
- Utilizando la aplicación AppSheet:
    - Disponible para los diferentes sistemas operativos móviles [iOS](https://apps.apple.com/cr/app/appsheet/id732548900?l=en-GB) y [Google Play Store](https://play.google.com/store/apps/details?id=x1Trackmaster.x1Trackmaster&pcampaignid=web_share)

### 6.2 Configuración del Entorno
Pasos a seguir cuando se requiera entrar en modo desarrollo:
- Ir al siguiente enlace [Editor de AppSheet Bitácora de Proyectos](https://www.appsheet.com/Template/AppDef?appName=BitacoradeInspecciones-476696134&utm_source=share_app_link) 
- Se debe iniciar sesión con los credenciales de la cuenta de `soporte.construplaza@construplaza.com`
- Dirigirse al módulo "Manage" de la plataforma.
- Seleccionar la sección "Versions".
- En la sub-sección "Stable Version" establecer la versión actual como la versión estable por medio del botón "Make the current version (V #.######) the new stable version".
- Una vez hecho esto, se crea una nueva versión automáticamente y se puede empezar a realizar los cambios solicitados a la aplicación.
- Cuando se esté seguro de los ajustes realizados, seguir los pasos del punto 6.3.

### 6.3 Procedimientos de Implementación
Pasos a seguir para implementar la aplicación:
- Ir al siguiente enlace [Editor de AppSheet Bitácora de Proyectos](https://www.appsheet.com/Template/AppDef?appName=BitacoradeInspecciones-476696134&utm_source=share_app_link) 
- Se debe iniciar sesión con los credenciales de la cuenta de `soporte.construplaza@construplaza.com`
- Dirigirse al módulo "Manage" de la plataforma.
- Seleccionar la sección "Versions".
- Si todos los cambios son correctos y confirmados, en la sub-sección "Stable Version" establecer la versión actual como la versión estable por medio del botón "Make the current version (V #.######) the new stable version". Esto actualizará la aplicación con los cambios realizados en la próxima sincronización que ejecuten los agentes.
- Si los cambios ya no son necesarios o no resultaron como se esperaba, en la sub-sección "Version History" presionar el botón "Get version history" y seleccionar la versión que se estableció como estable antes de haber entrado en modo desarrollo. Esto sobre escribe los cambios realizados y devuelve la aplicación a la versión anterior.

## 7. Pruebas

### 7.1 Estrategia de Pruebas
Seleccionar un caso de uso donde el cambio solicitado tenga efecto y evidencie el funcionamiento correcto.

### 7.2 Casos de Prueba
Lista de casos de prueba diseñados:
1. Visualizar las inspecciones de la semana anterior sin importar el día que se consulte. El éxito de esta prueba consiste en la visualización de los datos de una inspección creada desde el día lunes hasta el día viernes de la semana anterior de un inspector.

### 7.3 Resultados de Pruebas
1. **Caso de Prueba 1:** Consultando las inspecciones un lunes 7 de Octubre del 2024, debería visualizar las inspecciones creadas desde el lunes 30 de Septiembre al viernes 4 de Octubre del 2024.

![Caso de Prueba 1](https://github.com/harleycm91/PruebaDoc/blob/main/DocSpace/BitacoraProyectos/Caso1.png)

## 8. Mantenimiento

### 8.1 Estrategia de Mantenimiento
Plan establecido para el mantenimiento del sistema:
- Recopilar y listar los cambios solicitados para posteriormente atacar uno a uno.
- Analizar la manera de acoplar los cambios a la versión actual para validar que lo que se solicita no genere repercusiones, diferencias o choques entre sí.
- Una vez se tenga la estrategia, configurar la aplicación en modo desarrollo explicada en el paso 6.2 de este documento.
- Desarrollar los cambios necesarios.
- Probar los cambios realizados.
- Una vez se esté seguro, implementar la nueva versión como la versión estable explicado en el punto 6.3.

## 9. Seguridad

### 9.1 Seguridad utilizada
- **Autenticación de Google:** esta aplicación puede utilizarse únicamente si la cuenta con la que se inició sesión en cualquiera de las opciones explicadas en el punto 6.1, se encuentra activa y fue seleccionada como un usuario permitido para el uso y gestión de la misma.

## 10. Anexos

### 10.1 Glosario de Términos
Definición de términos técnicos utilizados:
- _"inspector"_: también llamado agente, hace referencia al empleado de Construplaza encargado de la visita al proyecto u oficina.
- _"AppSheet"_: plataforma de Google para crear aplicaciones web y móviles a partir de los registros de una hoja de cálculo, detallado a profindidad en el punto 3.2.

### 10.2 Referencias
- [AppSheet](https://about.appsheet.com/home/) 
- [Documentación de AppSheet](https://support.google.com/appsheet/#topic=11981018)
- [Funciones AppSheet](https://support.google.com/appsheet/table/10104782)
- [Aplicación de AppSheet en App Store de Apple](https://apps.apple.com/cr/app/appsheet/id732548900?l=en-GB) 
- [Aplicación de AppSheet en Play Store de Google](https://play.google.com/store/apps/details?id=x1Trackmaster.x1Trackmaster&pcampaignid=web_share)

## 11. Bitácora de Documentación
Registro de todas las modificaciones realizadas al documento:
~~~
2024-10-03 - Norberth Fitoria - Se crea este documento para la documentacion del proyecto.

2024-10-04 - Norberth Fitoria - Inicio del desarrollo del contenido del documento.

2024-10-07 - Norberth Fitoria - Se envía este documento para revisión por parte de Harley Castro.

2024-10-08 - Norberth Fitoria - Se corrije el documento tras los cambios solicitados al documento.

2024-10-08 - Norberth Fitoria - Aprobación de este documento por parte de Harley Castro.

yyyy-mm-dd - Nombre Apellido - Descripcion
~~~