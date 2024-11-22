1. Requisitos de Almacenamiento de Información

RI–01 | Información sobre usuarios registrados
-- | --
Objetivos Asociados | OBJ–01 Gestionar registros de usuarios
Requisitos Asociados | RF–01 Registro de usuario  RF–02 Edición de datos del usuario
Descripción | El sistema debe almacenar la información personal de los usuarios registrados, asegurando la integridad y seguridad de los datos.
Datos Específicos | - Nombre completo  - Matrícula  - Correo electrónico  - Contraseña (encriptada)  - Carrera  - Semestre
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Se debe garantizar la encriptación de contraseñas y la protección de datos sensibles.

RI–02 | Información sobre recompensas disponibles
-- | --
Objetivos Asociados | OBJ–02 Gestionar recompensas del sistema
Requisitos Asociados | RF–03 Consulta de recompensas  RF–04 Canjeo de recompensas
Descripción | El sistema debe almacenar información detallada sobre las recompensas disponibles para que los usuarios puedan visualizarlas y canjearlas.
Datos Específicos | - Nombre de la recompensa  - Puntos requeridos  - Descripción  - Disponibilidad  - Establecimientos afiliados
Intervalo Temporal | Variable, según disponibilidad
Stabilidad | Media
Comentarios | Las recompensas deben ser actualizadas periódicamente por el administrador del sistema.


RI–03 | Gestión de usuarios: Alta, edición y baja
-- | --
Objetivos Asociados | OBJ–01 Gestionar registros de usuarios
Requisitos Asociados | RF–01 Registro de usuario  RF–02 Edición de datos del usuario  RF–03 Baja de usuario
Descripción | El sistema debe permitir registrar, modificar y eliminar la información de los usuarios registrados en la plataforma.
Datos Específicos | - Nombre completo  - Matrícula  - Correo electrónico  - Contraseña (encriptada)  - Carrera  - Semestre  - Estado del usuario (activo/inactivo)
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | La eliminación de usuarios debe ser lógica (desactivación) para mantener consistencia en el historial de actividades.


RI–04 | Información sobre actividades realizadas por usuarios
-- | --
Objetivos Asociados | OBJ–02 Registrar actividades académicas y extracurriculares
Requisitos Asociados | RF–04 Registro de actividades  RF–05 Consulta de historial
Descripción | El sistema debe almacenar información sobre las actividades realizadas por los usuarios, permitiendo registrar, consultar y mantener un historial detallado.
Datos Específicos | - Nombre de la actividad  - Fecha y hora de realización  - Puntos obtenidos  - Tipo de actividad (académica/extracurricular)  - Estado (pendiente/completada)
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Las actividades deben registrarse automáticamente tras la validación del administrador.


RI–05 | Historial de recompensas canjeadas
-- | --
Objetivos Asociados | OBJ–03 Brindar transparencia en el uso de puntos acumulados
Requisitos Asociados | RF–06 Consulta de recompensas  RF–07 Canjeo de recompensas
Descripción | El sistema debe registrar y mantener un historial de recompensas canjeadas por los usuarios, incluyendo detalles relevantes.
Datos Específicos | - Nombre de la recompensa  - Puntos utilizados  - Fecha del canje  - Establecimiento afiliado asociado
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | El historial debe estar disponible para el usuario y el administrador.


RI–06 | Información de establecimientos afiliados
-- | --
Objetivos Asociados | OBJ–04 Gestionar negocios afiliados al sistema de recompensas
Requisitos Asociados | RF–08 Registro de establecimientos  RF–09 Modificación de establecimientos
Descripción | El sistema debe almacenar la información de los establecimientos afiliados, asegurando que estén vinculados a las recompensas correspondientes.
Datos Específicos | - Nombre del establecimiento  - Dirección  - Contacto (teléfono/correo)  - Recompensas asociadas
Intervalo Temporal | Permanente
Estabilidad | Alta
Comentarios | Los datos deben ser gestionados únicamente por el administrador del sistema.


RI–07 | Seguridad y autenticación de usuarios
-- | --
Objetivos Asociados | OBJ–05 Proteger la información del usuario y evitar accesos no autorizados
Requisitos Asociados | RF–10 Inicio de sesión  RF–11 Recuperación de contraseña
Descripción | El sistema debe garantizar la seguridad de las cuentas de usuario mediante un sistema de autenticación robusto.
Datos Específicos | - Correo electrónico  - Contraseña (encriptada)  - Token de validación para recuperación de contraseña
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
