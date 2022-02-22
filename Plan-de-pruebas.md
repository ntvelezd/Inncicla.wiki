
# Equipo de trabajo

**LÍDER ANALISTA ÁGIL:** Tatiana Vélez

**DUEÑO DE PRODUCTO:**  Liliana Gonzalez

**ARQUITECTURA**: David Peláez

**OPERACIONES:** Adelaida Maldonado

**DESARROLLO:** Maria Camila Morales

**CALIDAD:** Jesus Esteban Zapata

***

# Contexto del proyecto
El sistema Encicla presta el servicio a los ciudadanos del área metropolitana del préstamo de bicicletas que permiten la movilidad en la ciudad, este sistema funciona por medio de alianza con el metro de Medellín y el préstamo se realizó por medio de la cívica, es así como esta cuenta con estaciones distribuidas en la ciudad pero el acceso de la sociedad es restringida debido a que no es un sistema inclusivo, de esta manera nace Inncicla con el objetivo de expandir el publico objetivo, desarrollando un software interactivo para su uso y ademas acoplado para las personas que poseen discapacidades cognitivas que le impiden usar bien el aplicativo, aquí se pretende servir como fuente de información y guía para las personas, permitiendo hacer mas intuitivo su uso y de más seguridad para las personas.

***

# Análisis de riesgos
| Riesgo | Probabilidad | Impacto  | Mitigación |
| ------------- | ------------- | ------------- | ------------- |
|Atraso en la entrega de las pruebas de un incremento debido a la entrega tardía por parte del equipo de desarrollo.| Media  | Alto  | Planes de contingencia |
| Atraso en la entrega debido a complicaciones al implementar nuevas tecnologías por primera vez al momento del desarrollo  | Alta  | Alto  | Buscar apoyo con el asesor técnico  |
| Complicaciones al momento de escalar la aplicación web a una app móvil debido a características que no sean responsiva en el front. | Baja | Medio | Implementar plantillas que sean responsivas por defecto |
| Complicaciones en las migraciones debido a datos especiales que no habían sido contemplados previamente. | Media | Medio | Analizar el archivo de la migración para evitar el error|
| Irregularidades en los entornos locales de cada desarrollador que causen dificultados al momento de clonar el proyecto en distintas maquinas. | Media | Bajo | Conocer las especificación de cada entorno y sistema operativo|


***

# Alcance y estrategia

| Alcance | Estrategia |
| --- | --- |
| Se probará la creación de un usuario y que este quede almacenado en la base de datos. | Se llenará el formulario de inscripción dos veces, con información de una persona en estado de discapacidad y otra que no. Para luego verificar si las vistas al iniciar sesión con consistentes con la necesidades del usuario demostrando que el atributo fue guardado en base de datos. |
| Se probará la eficiencia al dar direcciones usando el mapa de la API de Google. | Se ingresaran distintas direcciones a las cuales la aplicación debe sugerir una ruta sin llevar a la persona por vías muy congestionadas o de trafico a alta velocidad que pueda llegar a atentar contra la seguridad del usuario |
| En caso de accidente la aplicacion debe notificar a la persona guardada como contacto de emergencia | Se le harán varios test al celular de la persona para reconocer si es capaz de detectar caidad o a su vez de seguir la ruta de la persona por si se comienza a alejar mas de lo normal de esta dando un indicio de que esta perdida. La aplicacion debe repsponder enviando un mensaje al contacto de emergia para que chekee a la persona y en la pantalla del celular del usuario debe aparecer toda la informacion de este en caso de que una persona pueda socorrerlo. |
| El usuario puede cambiar la informacion de contacto y su persona de confianza en caso de emergencia | Se creará una cuenta para luego editar el numero y el correo del contacto de emegia para luego verificar si el envio de la notificación llega a la persona indicada |
| La aplicacion debe diferenciar los tipos de usuario de manera atomatica y respondir con la vista a las necesidades de cada uno | Se registrarán tres cuentas, un administrador, un discapacidado y un usuario sin discapacidad para luego iniciar sesion con sus credenciales y verificar si la pagina retorna la vista correspondiente a cada uno. |

***

# Estimación proyecto

| Actividad | Horas estimadas |
| --- | --- |
| Crear cuenta | 3 |
| Implementar login | 3 |
| Editar usuario | 1 |
| CRUD de usuarios como admin | 4 |
| Generar diseño grafico | 2 |
| Implementar menu principal | 3 |
| Implementar menu principal admin | 2 |
| Visualizar usuarios registrados  | 1 |
| **Total horas** | 19 |

***

# Diagrama de arquitectura
<img width="895" alt="Screen Shot 2022-02-22 at 12 47 06 AM" src="https://user-images.githubusercontent.com/53226947/155070820-e128c24a-c133-47de-9dc8-e37a0026e347.png">

***

# Tipos de pruebas a ejecutar

| Tipo de prueba | Justificación |
| --- | --- |
| Pruebas unitarias | Se evaluaran las funciones de la aplicación de manera individual en distintos casos |
| Pruebas de integración | Lugo de verificar que se [uede crear correctamente un usuario se probara cómo con esas credenciales ya creadas se puede ingresar a la pagina. Son las encargadas de verificar el funcionamiento de la aplicación como un solo sistema |
| Pruebas de Humo | Para verificar que todo el entorno de desarrollo y despliegue se encuentre correctamente implementado |
| Pruebas de aceptación | Se haranpara verificar que todas las funcionalidades de la pagina cumplen con las necesidades del cliente y can a corte a los criterios de aceptación de la historia de usuario |
| Pruebas de regresión | Luego de verificar que las funciones cumplen lo planeado se trataran de encontrar bugs o errores en casos especiales |

***

# Precondiciones
* Se debe contar el con entorno virtual configurado y con los lenguajes de programación instalado al igual que con el gestor de bases de datos.
* Tener la base de datos y a su vez ponerla a disposición en las Settings del proyecto.
* Tener el gestor de dependencias instalado para el framework que se usará.
* Disponibilidad de todo el equipo al momento del despliegue.
