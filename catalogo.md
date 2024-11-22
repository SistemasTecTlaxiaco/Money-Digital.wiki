1. Requisitos de Almacenamiento de Información

RI–01 | Información sobre usuarios registrados
-- | --
Objetivos Asociados | OBJ–01 Gestionar registros de usuarios
Requisitos Asociados | RF–01 Registro de usuario  RF–02 Edición de datos del usuario
Descripción | El sistema debe almacenar la información personal de los usuarios registrados, asegurando la integridad y seguridad de los datos.
Datos Específicos | - Nombre completo <br> - Matrícula <br> - Correo electrónico <br>  - Contraseña (encriptada) <br> - Carrera <br> - Semestre
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Se debe garantizar la encriptación de contraseñas y la protección de datos sensibles.

RI–02 | Información sobre recompensas disponibles
-- | --
Objetivos Asociados | OBJ–02 Gestionar recompensas del sistema
Requisitos Asociados | RF–03 Consulta de recompensas  RF–04 Canjeo de recompensas
Descripción | El sistema debe almacenar información detallada sobre las recompensas disponibles para que los usuarios puedan visualizarlas y canjearlas.
Datos Específicos | - Nombre de la recompensa <br> - Puntos requeridos <br> - Descripción <br> - Disponibilidad <br> - Establecimientos afiliados <br>
Intervalo Temporal | Variable, según disponibilidad
Stabilidad | Media
Comentarios | Las recompensas deben ser actualizadas periódicamente por el administrador del sistema.


RI–03 | Gestión de usuarios: Alta, edición y baja
-- | --
Objetivos Asociados | OBJ–01 Gestionar registros de usuarios
Requisitos Asociados | RF–01 Registro de usuario  RF–02 Edición de datos del usuario  RF–03 Baja de usuario
Descripción | El sistema debe permitir registrar, modificar y eliminar la información de los usuarios registrados en la plataforma.
Datos Específicos | - Nombre completo <br> - Matrícula <br> - Correo electrónico <br> - Contraseña (encriptada) <br> - Carrera <br> - Semestre <br> - Estado del usuario (activo/inactivo)
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | La eliminación de usuarios debe ser lógica (desactivación) para mantener consistencia en el historial de actividades.


RI–04 | Información sobre actividades realizadas por usuarios
-- | --
Objetivos Asociados | OBJ–02 Registrar actividades académicas y extracurriculares
Requisitos Asociados | RF–04 Registro de actividades  RF–05 Consulta de historial
Descripción | El sistema debe almacenar información sobre las actividades realizadas por los usuarios, permitiendo registrar, consultar y mantener un historial detallado.
Datos Específicos | - Nombre de la actividad <br> - Fecha y hora de realización <br> - Puntos obtenidos <br> - Tipo de actividad (académica/extracurricular) <br> - Estado (pendiente/completada)
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Las actividades deben registrarse automáticamente tras la validación del administrador.


RI–05 | Historial de recompensas canjeadas
-- | --
Objetivos Asociados | OBJ–03 Brindar transparencia en el uso de puntos acumulados
Requisitos Asociados | RF–06 Consulta de recompensas  RF–07 Canjeo de recompensas
Descripción | El sistema debe registrar y mantener un historial de recompensas canjeadas por los usuarios, incluyendo detalles relevantes.
Datos Específicos | - Nombre de la recompensa <br> - Puntos utilizados <br> - Fecha del canje <br> - Establecimiento afiliado asociado <br>
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | El historial debe estar disponible para el usuario y el administrador.


RI–06 | Información de establecimientos afiliados
-- | --
Objetivos Asociados | OBJ–04 Gestionar negocios afiliados al sistema de recompensas
Requisitos Asociados | RF–08 Registro de establecimientos  RF–09 Modificación de establecimientos
Descripción | El sistema debe almacenar la información de los establecimientos afiliados, asegurando que estén vinculados a las recompensas correspondientes.
Datos Específicos | - Nombre del establecimiento <br> - Dirección <br> - Contacto (teléfono/correo) <br> - Recompensas asociadas <br>
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Los datos deben ser gestionados únicamente por el administrador del sistema.


RI–07 | Seguridad y autenticación de usuarios
-- | --
Objetivos Asociados | OBJ–05 Proteger la información del usuario y evitar accesos no autorizados
Requisitos Asociados | RF–10 Inicio de sesión  RF–11 Recuperación de contraseña
Descripción | El sistema debe garantizar la seguridad de las cuentas de usuario mediante un sistema de autenticación robusto.
Datos Específicos | - Correo electrónico <br> - Contraseña (encriptada) <br> - Token de validación para recuperación de contraseña <br>
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Se deben implementar medidas como cifrado de contraseñas y validación de sesiones.






2. Requisitos Funcionales

RF–01 | Alta de Usuario
-- | --
Objetivos Asociados | OBJ–01 Gestionar la autenticación de usuarios
Requisitos Asociados | RI–01 Información sobre usuarios
Descripción | El sistema deberá permitir el registro de nuevos usuarios, proporcionando un acceso seguro y personalizado a la plataforma.
Secuencia Normal | 1. El usuario accede a la pantalla de registro.  2. El sistema solicita los datos de identificación del usuario (nombre, correo electrónico, contraseña, etc.).  3. El sistema valida la información proporcionada y crea una cuenta de usuario.  4. El sistema confirma el registro exitoso y proporciona acceso al usuario.
Excepciones | Si los datos proporcionados son incorrectos o ya existen en el sistema, se muestra un mensaje de error y el usuario debe corregirlos.
Frecuencia Esperada | Diario
Estabilidad | Alta
Comentarios | Ninguno

RF–02 | Iniciar Sesión
-- | --
Objetivos Asociados | OBJ–02 Gestionar la sesión del usuario
Requisitos Asociados | RI–02 Autenticación de usuarios
Descripción | El sistema debe permitir a los usuarios registrados iniciar sesión de manera segura en la plataforma utilizando sus credenciales.
Secuencia Normal | 1. El usuario ingresa su correo electrónico y contraseña en la pantalla de inicio de sesión.  2. El sistema valida las credenciales ingresadas.  3. Si las credenciales son correctas, el sistema permite el acceso a la plataforma.  4. Si las credenciales son incorrectas, el sistema muestra un mensaje de error.
Excepciones | Si el usuario olvida su contraseña, se le proporciona una opción para restablecerla.
Frecuencia Esperada | Diario
Estabilidad | Alta
Comentarios | Ninguno

RF–03 | Solicitud de Recompensa
-- | --
Objetivos Asociados | OBJ–03 Incentivar la participación de los estudiantes
Requisitos Asociados | RI–03 Información sobre recompensas
Descripción | El sistema debe permitir a los estudiantes solicitar recompensas, seleccionando de una lista de opciones disponibles, utilizando los puntos acumulados por actividades.
Secuencia Normal | 1. El estudiante inicia sesión en el sistema.  2. El estudiante consulta las recompensas disponibles.  3. El estudiante selecciona una recompensa y confirma la solicitud.  4. El sistema valida que el estudiante tiene suficientes puntos para realizar el canje.  5. El sistema confirma la solicitud de recompensa.
Excepciones | Si el estudiante no tiene suficientes puntos, el sistema muestra un mensaje informando que no es posible realizar la solicitud.
Frecuencia Esperada | Diario
Estabilidad | Alta
Comentarios | Ninguno


RF–04 | Consultar Historial de Actividades
-- | --
Objetivos Asociados | OBJ–04 Gestionar las actividades del estudiante
Requisitos Asociados | RI–04 Historial de actividades y recompensas
Descripción | El sistema debe permitir a los estudiantes consultar un historial detallado de sus actividades y las recompensas obtenidas.
Secuencia Normal | 1. El estudiante inicia sesión en el sistema.  2. El estudiante selecciona la opción para ver su historial.  3. El sistema muestra una lista de las actividades realizadas, puntos acumulados y recompensas canjeadas.
Excepciones | Si el estudiante no ha realizado actividades o canjeado recompensas, se muestra un mensaje informando que no hay registros.
Frecuencia Esperada | Diario
Estabilidad | Alta
Comentarios | Ninguno



RF–05 | Gestionar Usuario (Admin)
-- | --
Objetivos Asociados | OBJ–05 Administrar el sistema de usuarios
Requisitos Asociados | RI–05 Gestión de usuarios
Descripción | El administrador puede agregar, modificar o eliminar usuarios desde el sistema para gestionar el acceso a la plataforma.
Secuencia Normal | 1. El administrador inicia sesión en el sistema.  2. El administrador selecciona la opción para agregar, modificar o eliminar un usuario.  3. El sistema valida la acción y realiza la modificación en la base de datos.
Excepciones | Si el administrador intenta eliminar un usuario con puntos pendientes de canje, el sistema muestra un mensaje advirtiendo sobre la necesidad de resolver el canje antes de eliminar al usuario.
Frecuencia Esperada | Bajo (cuando se necesite gestionar un usuario)
Estabilidad | Alta
Comentarios | Ninguno


RF–06 | Gestionar Recompensas (Admin)
-- | --
Objetivos Asociados | OBJ–06 Gestionar recompensas para estudiantes
Requisitos Asociados | RI–06 Recompensas disponibles
Descripción | El administrador puede agregar, modificar o eliminar recompensas disponibles en el sistema.
Secuencia Normal | 1. El administrador inicia sesión en el sistema.  2. El administrador selecciona la opción para agregar, modificar o eliminar una recompensa.  3. El sistema valida la acción y actualiza las recompensas disponibles.
Excepciones | Si una recompensa es eliminada y tiene solicitudes pendientes, el sistema muestra un mensaje informando sobre las solicitudes afectadas.
Frecuencia Esperada | Bajo (cuando se necesite gestionar una recompensa)
Estabilidad | Alta
Comentarios | Ninguno


RF–07 | Dar de Baja a Usuario
-- | --
Objetivos Asociados | OBJ–01 Gestionar la autenticación de usuarios
Requisitos Asociados | RI–01 Información sobre usuarios
Descripción | El sistema debe permitir al administrador eliminar usuarios del sistema. Esta acción eliminará su cuenta y todos los datos asociados, incluyendo el historial de actividades y recompensas.
Secuencia Normal | 1. El administrador inicia sesión en el sistema.  2. El administrador selecciona la opción de dar de baja a un usuario.  3. El sistema solicita confirmar la acción de eliminación.  4. El administrador confirma la eliminación del usuario.  5. El sistema elimina al usuario y su información asociada del sistema.
Excepciones | Si el usuario tiene recompensas pendientes de canje o actividades no completadas, el sistema muestra una advertencia antes de proceder con la eliminación.
Frecuencia Esperada | Bajo (solo cuando se requiera eliminar un usuario)
Estabilidad | Alta
Comentarios | Ninguno

RF–08 | Modificar Datos de Usuario
-- | --
Objetivos Asociados | OBJ–01 Gestionar la autenticación de usuarios
Requisitos Asociados | RI–01 Información sobre usuarios
Descripción | El sistema debe permitir que un administrador o el propio usuario modifiquen los datos de su cuenta (como nombre, correo electrónico, contraseña, etc.). Esta modificación debe ser validada por el sistema antes de realizarse.
Secuencia Normal | 1. El usuario o administrador inicia sesión en el sistema.  2. El usuario selecciona la opción de modificar sus datos (para el administrador, selecciona el usuario que desea modificar).  3. El sistema solicita la nueva información (nombre, correo electrónico, contraseña, etc.).  4. El sistema valida los datos ingresados.  5. El sistema confirma la modificación exitosa de los datos.
Excepciones | Si los datos ingresados no son válidos (por ejemplo, un correo electrónico ya registrado), el sistema muestra un mensaje de error y solicita al usuario que ingrese información válida.
Frecuencia Esperada | Bajo (cuando el usuario desee cambiar sus datos)
Estabilidad | Alta
Comentarios | Ninguno




2.2  Definición de Autores

ACT–01 | Estudiante
-- | --
Descripción | Usuario principal del sistema que acumula puntos mediante actividades académicas y extracurriculares. También consulta su historial y solicita recompensas.
Comentarios | Este actor representa a todos los estudiantes registrados en el Tecnológico de Tlaxiaco.


ACT–02 | Administrador
-- | --
Descripción | Persona responsable de gestionar el sistema, incluyendo usuarios, recompensas y actividades.
Comentarios | Este actor tiene privilegios avanzados para modificar datos, gestionar el catálogo de recompensas y supervisar el sistema.


ACT–03 | Negocio Afiliado
-- | --
Descripción | Establecimientos que ofrecen recompensas y validan su canje mediante la plataforma.
Comentarios | Representa socios comerciales que participan en el programa de recompensas.


ACT–04 | Sistema
-- | --
Descripción | Plataforma web que permite la gestión de usuarios, actividades y recompensas, asegurando el correcto funcionamiento del programa.
Comentarios | Funciona como intermediario entre los actores principales para registrar, procesar y mostrar información.

**CASO DE USO** 

Caso de Uso | Registro de Usuario
-- | --
Identificador y nombre | CU–01 Registro de Usuario
Versión | 1.0 (22/11/2024)
Autor | Jaczibeth
Fuentes | Documentación del proyecto, Reuniones de diseño del sistema
Objetivos asociados | OBJ–01 Gestionar autenticación y registro de usuarios
Requisitos asociados | RF–01 Alta de usuario
Descripción | Este caso de uso describe cómo un estudiante se registra en la plataforma para acceder a las funcionalidades del sistema, como acumular puntos y solicitar recompensas.
Precondición | El usuario no debe estar registrado previamente en el sistema y debe proporcionar información válida.
Secuencia | 1. El usuario accede a la pantalla de registro.  2. El sistema solicita los datos del usuario (nombre, correo electrónico, contraseña).  3. El usuario confirma los datos ingresados.  4. El sistema valida y crea la cuenta, enviando una confirmación de registro.
Poscondición | El usuario queda registrado en la plataforma y puede iniciar sesión.
Excepciones | - Si el usuario ya está registrado, el sistema muestra un mensaje de error.  - Si algún dato es inválido o está incompleto, el sistema solicita la corrección.
Rendimiento | El sistema debe completar el proceso de registro en menos de 5 segundos bajo condiciones normales.
Frecuencia esperada | 20 veces/día
Importancia | Alta
Comentarios | Este caso de uso es crucial para permitir el acceso a nuevos usuarios y garantizar su interacción con el sistema.




Caso de Uso | Baja de Usuario
-- | --
Identificador y nombre | CU–02 Baja de Usuario
Versión | 1.0 (22/11/2024)
Autor | Jaczibeth
Fuentes | Documentación del proyecto, Reuniones de diseño del sistema
Objetivos asociados | OBJ–02 Gestionar la eliminación de usuarios
Requisitos asociados | RF–02 Baja de usuario
Descripción | Este caso de uso describe cómo un administrador puede eliminar a un usuario del sistema.
Precondición | El usuario debe existir en el sistema y no tener transacciones pendientes.
Secuencia | 1. El administrador accede al módulo de gestión de usuarios.  2. Selecciona al usuario que desea eliminar.  3. El sistema solicita confirmación de la acción.  4. El sistema elimina al usuario y sus datos asociados.
Poscondición | El usuario y sus datos quedan eliminados del sistema.
Excepciones | - Si el usuario tiene transacciones pendientes, el sistema no permite su eliminación.  - Si el usuario no existe, se muestra un error.
Rendimiento | El sistema debe completar la operación en menos de 5 segundos.
Frecuencia esperada | 5 veces/mes
Importancia | Media
Comentarios | La funcionalidad debe ser manejada con cuidado, ya que elimina permanentemente información del sistema.


Caso de Uso | Modificación de Datos del Usuario
-- | --
Identificador y nombre | CU–03 Modificación de Datos del Usuario
Versión | 1.0 (22/11/2024)
Autor | Jaczibeth
Fuentes | Documentación del proyecto, Reuniones de diseño del sistema
Objetivos asociados | OBJ–03 Mantener información actualizada de los usuarios
Requisitos asociados | RF–03 Modificación de datos de usuario
Descripción | Este caso de uso describe cómo un usuario o administrador puede actualizar la información del perfil del usuario en el sistema.
Precondición | El usuario debe estar registrado en el sistema y autenticado.
Secuencia | 1. El usuario accede a la sección de configuración de perfil.  2. Modifica los datos deseados (nombre, correo electrónico, contraseña, etc.).  3. El sistema valida los cambios y los guarda.
Poscondición | La información del usuario queda actualizada en el sistema.
Excepciones | - Si los datos proporcionados son inválidos, el sistema muestra un error y solicita correcciones.  - Si no se tiene permiso para modificar ciertos datos, se informa al usuario.
Rendimiento | El sistema debe procesar los cambios en menos de 3 segundos.
Frecuencia esperada | 15 veces/día
Importancia | Alta
Comentarios | La funcionalidad permite mantener la información precisa y actualizada, lo que es esencial para el correcto funcionamiento del sistema.

 
Caso de Uso | Canje de Recompensas
-- | --
Identificador y nombre | CU–04 Canje de Recompensas
Versión | 1.0 (22/11/2024)
Autor | Jaczibeth
Fuentes | Documentación del proyecto, Reuniones con negocios afiliados
Objetivos asociados | OBJ–04 Incentivar la participación de los estudiantes mediante recompensas
Requisitos asociados | RF–04 Canjeo de recompensas
Descripción | Este caso de uso describe cómo un estudiante puede canjear los puntos acumulados por recompensas en los negocios afiliados.
Precondición | El usuario debe tener puntos suficientes para canjear la recompensa deseada.
Secuencia | 1. El estudiante accede al catálogo de recompensas.  2. Selecciona la recompensa deseada.  3. El sistema verifica los puntos disponibles.  4. Se confirma el canje y se emite un código o comprobante para el uso en el negocio afiliado.
Poscondición | Los puntos del usuario se descuentan y la recompensa queda registrada en el sistema como canjeada.
Excepciones | - Si no hay puntos suficientes, el sistema muestra un mensaje de error.  - Si la recompensa no está disponible, se notifica al usuario.
Rendimiento | El sistema debe procesar el canje en menos de 5 segundos.
Frecuencia esperada | 20 veces/día
Importancia | Alta
Comentarios | Este caso de uso es esencial para mantener el interés y la participación activa de los estudiantes en el programa.



3. Requisitos no funcionales

RNF-01 | Seguridad de Datos
-- | --
Objetivos Asociados | OBJ–04 Garantizar la privacidad y seguridad de los datos de los usuarios
Requisitos Asociados | Autenticación segura de usuarios, encriptación de datos personales
Descripción | El sistema debe proteger los datos personales de los usuarios mediante protocolos de encriptación y garantizar que solo usuarios autenticados puedan acceder.
Comentarios | Implementar autenticación multifactor (MFA) y encriptación SSL/TLS para datos en tránsito y almacenamiento seguro.


RNF-02 | Rendimiento del Sistema
-- | --
Objetivos Asociados | OBJ–01 Asegurar la eficiencia del sistema durante su operación
Requisitos Asociados | Procesamiento rápido en registros, modificaciones y bajas
Descripción | El sistema debe responder en menos de 3 segundos a las solicitudes comunes, como registro de usuarios, modificación de datos y eliminación de usuarios.
Comentarios | Realizar pruebas de carga para garantizar un tiempo de respuesta estable bajo alta concurrencia.


RNF-03 | Disponibilidad del Sistema
-- | --
Objetivos Asociados | OBJ–05 Garantizar el acceso continuo al sistema
Requisitos Asociados | Acceso ininterrumpido a las funcionalidades principales
Descripción | El sistema debe estar disponible al menos el 99.9% del tiempo, garantizando mínima interrupción durante horarios pico.
Comentarios | Implementar estrategias de recuperación ante fallos y realizar mantenimientos en horarios de baja actividad.


RNF-04 | Usabilidad
-- | --
Objetivos Asociados | OBJ–03 Facilitar el uso intuitivo del sistema
Requisitos Asociados | Interfaces claras y procesos simplificados para los usuarios
Descripción | El sistema debe contar con una interfaz intuitiva y accesible que permita realizar tareas como registro, modificación y eliminación de usuarios sin necesidad de asistencia técnica.
Comentarios | Realizar pruebas de usabilidad con usuarios finales y ajustar la interfaz según los resultados obtenidos.


RNF-05 | Escalabilidad
-- | --
Objetivos Asociados | OBJ–06 Permitir el crecimiento del sistema según las necesidades
Requisitos Asociados | Soporte para un mayor número de usuarios y funcionalidades
Descripción | El sistema debe ser capaz de manejar un incremento del 50% en el número de usuarios y operaciones sin disminuir el rendimiento.
Comentarios | Diseñar la arquitectura del sistema para soportar mayor carga mediante estrategias de escalado horizontal y vertical.

