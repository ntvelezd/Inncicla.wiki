# DOCUMENTO DE ARQUITECTURA

Inncicla

## 1. Alcance:
El Sistema a desarrollar es un aplicativo llamado Inncicla, que permita a los habitantes de la ciudad de Medellín crear un usuario y hacer uso de las bicicletas de Encicla. El fin de la aplicación es facilitar la usabilidad de las bicicletas, y más allá de esto busca ser inclusivo con las minorías con discapacidades cognitivas. Para lograr este objetivo la aplicación contará con un mapa que despliegue las diferentes estaciones y sus bicicletas, además de tener la posibilidad de guiarte entre estaciones; la aplicación contará con botones grandes, de colores llamativos y con símbolos acordes a sus acciones, para que de esta manera su usabilidad sea amigable con las personas con discapacidades cognitivas. Adicional a esto la aplicación le pedirá al usuario las características de su condición (si acepta a esto), y en adición con su tipo de sangre, su cédula y la información del contacto de emergencia, se dispondrá una notificación en la página principal del dispositivo móvil con esta información en caso de que el usuario sufra un accidente y necesite atención. 

"en esta sección se agregará más adelante el Mockup con el producto mínimo viable"

### Requisitos funcionales:
- RF01 El sistema debe permitir a los usuarios registrarse, ingresando los datos requeridos.
- RF02 El sistema debe preguntar al usuario si tiene alguna discapacidad mental y si acepta compartir información al respecto.
- RF03 El sistema debe permitir a los usuarios registrados ingresar al sistema.
- RF04 Si el usuario que ingresó  tiene una discapacidad, el sistema debe presentarle la vista para discapacitados.
- RF05 Si el usuario que ingresó no tiene discapacidad, el sistema debe presentarle la vista para no discapacitados.
- RF06 El sistema debe permitir al usuario ver y editar su información.
- RF07 El sistema debe permitir al usuario ver y editar la información de su contacto de emergencia.
- RF08 El sistema debe mostrar un mapa con las estaciones de bicicletas de Encicla.
- RF09 El sistema debe mostrar en el mapa la ruta hasta la estación que se ponga como destino.
- RF10 El sistema debe mostrar una notificación en la pantalla de inicio del usuario con información relevante en caso de un accidente.
- RF11 El sistema debe detectar si un usuario es administrador y dirigirlo a la sección correspondiente.
- RD12 El sistema debe permitir al administrador crear, editar y eliminar usuarios y administradores.

## 2. Descripción de componentes: 
- Usuario: El Usuario se conecta a la aplicación a través de un dispositivo.
- Sistema de presentación: Es el encargado de la interacción con el usuario. Acá se encuentra la interfaz de login, de registro, la interfaz de notificaciones, y el panel de administrador.
- Sistema de control de acceso: Es el encargado de hacer la validación de usuarios. 
- Sistema de gestión de usuarios: es el encargado de obtener datos de usuario, buscarlos en el gestor de bases de datos y editar los campos necesarios.
- Sistema de gestión de datos: Es el encargado de obtener elementos de la base de datos, ingresar elementos a la base de datos y modificar elementos en la base de datos.
- Sistema de procesamiento: es el encargado del funcionamiento correcto de la aplicación, donde se gestiona el sistema de notificaciones de alerta y la implementación de la API de maps.
- API Maps: Es la API que se implementara para usar como mapa de medellín.

## 3. Dimensión del sistema:
### Requisitos no funcionales:
- RNF01 El sistema debe estar disponible a toda hora y todos los días.
- RNF02 El sistema debe soportar el uso de toda el área metropolitana (4 millones aprox.).
- RNF03 Las acciones del sistema deben responder en máximo 3 segundos.
- RNF04 Los datos deben ser actualizados en la base de datos después de ser modificados en el sistema.
- RNF05 El sistema debe mostrar mensajes error cuando se realizan acciones fuera del uso regular.
## 4. Otros requisitos no funcionales:
- RNF06 El sistema debe usar un código de colores acorde a la marca Encicla.
- RNF07 La sección para discapacitados debe tener letra grande y comprensible.
- RNF08 La sección para discapacitados debe tener colores y símbolos que ayuden a la comprensión del sistema.
- RNF09 El sistema debe garantizar que la experiencia de usuario sea sencilla e intuitiva.
## 6. Tentativa de diagrama de componentes:
![DiagramaDeComponentesInncicla](https://user-images.githubusercontent.com/71339584/155048944-9eb5bfcd-f5e8-479e-859c-d79da85c3678.jpg)
"esto es solo una tentativa, puede ser modificada más adelante"
