Sistema de Toma de Asistencia para la Carrera de Ing. en Informática
A partir de un archivo Excel proporcionado por el soporte administrativo el cual contiene los
datos de todos los estudiantes inscriptos en el SIU correspondientes a la carrera de Ingeniería
en Informática, organizados por materias y comisiones, se desarrollará un sistema integral de
toma de asistencia.
Este sistema tiene como principal objetivo facilitar el control y la gestión de las asistencias de
los estudiantes con el propósito de implementar una solución tecnológica escalable y de fácil
mantenimiento.
Se llevará adelante el desarrollo del sistema a través de las siguientes etapas:3
1. Diseño de la Base de Datos en MySQL
Se desarrollará una base de datos en MySQL para almacenar toda la información necesaria
sobre estudiantes, materias, comisiones y registros de asistencia. La estructura de la base de
datos incluirá las tablas correspondientes para gestionar de forma eficiente estos datos.
• Se crearán tablas específicas para estudiantes, asistencia, materias y comisiones.
• Se usarán claves foráneas para garantizar la integridad de los datos y la relación entre
las distintas tablas.
• Se implementarán procedimientos almacenados (stored procedures) para calcular
automáticamente el porcentaje de asistencia de cada alumno en cada materia y
comisión, lo que facilitará la generación de reportes y alertas.
2. Desarrollo de la API para la Gestión de Asistencias
Se construirá una API RESTful utilizando Python (Flask), que permitirá gestionar la información
de la base de datos de manera sencilla.
• La API contará con endpoints para realizar operaciones CRUD (crear, leer, actualizar y
eliminar) sobre los registros de alumnos, materias, comisiones y asistencias.
• Habrá endpoints dedicados a consultar el porcentaje de asistencia de cada alumno y
para registrar una nueva asistencia mediante la lectura de códigos QR.
• Se implementará autenticación y autorización de usuarios para garantizar que solo
personas autorizadas puedan acceder a la API.
• La API será compatible con futuras integraciones, como podría ser una aplicación móvil
3. Generación Automática de Códigos QR
Se desarrollará un sistema de generación automática de códigos QR que permitirá a los
estudiantes registrar su asistencia de forma rápida y segura.
• Cada día, un cron job en el servidor generará un nuevo código QR único para cada
sesión de clase.
• El código QR contendrá una URL vinculada a un endpoint de la API que registrará la
asistencia del estudiante de manera automática.
• Los códigos QR generados se almacenarán en un directorio accesible por la API, lo que
permitirá su visualización o integración en interfaces externas.
• La idea principal es que el profesor tenga el QR generado en su dispositivo y los
estudiantes lo scaneen desde el dispositivo del profesor.
4. Configuración del Entorno de Desarrollo con Docker
Para garantizar que la aplicación funcione correctamente en diferentes entornos, se utilizará
Docker para contenerizar la aplicación y sus dependencias.
• Se crearán archivos de configuración como Dockerfile y docker-compose.yml para
definir los contenedores necesarios para la API, la base de datos MySQL y otros
servicios.
• Se configurarán redes internas en Docker para facilitar la comunicación segura entre la
API y la base de datos.
5. Funcionalidades Adicionales
Durante el desarrollo del sistema, se podrán incorporar funcionalidades adicionales para
mejorar la experiencia del usuario y optimizar la gestión de asistencias:
• Un panel de administración web donde se podrán visualizar estadísticas de asistencia
en tiempo real.
• Notificaciones automáticas por correo electrónico o Telegram para alertar a los
estudiantes que tengan un porcentaje de asistencia bajo.4
• La capacidad de exportar reportes en formatos PDF o Excel
