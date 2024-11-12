### 1. Requisitos de almacenamiento de información

---

| **RI–01**       | **Información sobre actividades de los usuarios**                |
|-------------------------------|----------------------------------------------------------|
| **Objetivos Asociados**       | OBJ–01 Gestionar registros de actividades                |
| **Requisitos Asociados**      | RF–01 Registro de usuario <br> RF–02 Envío de actividades <br> RF–05 Consulta de historial de actividades |
| **Descripción**               | El sistema debe almacenar la información relacionada con las actividades de los usuarios, incluyendo detalles sobre las actividades registradas en la plataforma. |
| **Datos Específicos**         | - Tipo de actividad <br> - Fecha y hora de envío <br> - Recompensas o tokens asociados <br> - Estado de la actividad (completada, pendiente, etc.) |
| **Intervalo Temporal**        | Solo presente                                            |
| **Estabilidad**               | Alta                                                     |
| **Comentarios**               | Ninguno                                                  |

---

| **RI–02**       | **Información sobre recompensas y transacciones** |
|-------------------------------|----------------------------------------------------------|
| **Objetivos Asociados**       | OBJ–03 Gestionar la emisión y seguimiento de recompensas |
| **Requisitos Asociados**      | RF–03 Emisión de recompensas <br> RF–07 Historial de transacciones <br> RF–08 Canje de recompensas |
| **Descripción**               | El sistema debe almacenar los datos relacionados con las recompensas emitidas a los usuarios y hacer seguimiento de todas las transacciones realizadas en la plataforma. |
| **Datos Específicos**         | - Tipo y cantidad de recompensa <br> - Fecha de transacción <br> - Saldo de la cuenta de usuario <br> - Estado del canje |
| **Intervalo Temporal**        | Solo presente                                            |
| **Estabilidad**               | Alta                                                     |
| **Comentarios**               | Los datos deben almacenarse de manera segura para asegurar la trazabilidad de las transacciones |

---

| **RI–03**       | **Información sobre participación en la comunidad**          |
|-------------------------------|----------------------------------------------------------|
| **Objetivos Asociados**       | OBJ–04 Fomentar la participación en la comunidad          |
| **Requisitos Asociados**      | RF–09 Participación en eventos <br> RF–10 Recolección de comentarios <br> RF–11 Contribuciones a la comunidad |
| **Descripción**               | El sistema debe registrar la participación de los usuarios en eventos comunitarios, así como las contribuciones y comentarios proporcionados. |
| **Datos Específicos**         | - Nombre y descripción del evento <br> - Estado de participación <br> - Comentarios o retroalimentación de los usuarios <br> - Valoración de la comunidad (si aplica) |
| **Intervalo Temporal**        | Pasado y presente                                       |
| **Estabilidad**               | Media                                                   |
| **Comentarios**               | Los datos pueden ayudar a evaluar el impacto de la plataforma en la participación comunitaria |

---





### 2. Requisitos funcionales


| **RF–01** | **Alta de Usuario** |
|-------------------------|-----------------------------------------------|
| **Objetivos Asociados** | OBJ–01 Gestionar la autenticación de usuarios |
| **Requisitos Asociados** | RI–01 Información sobre usuarios |
| **Descripción**         | El sistema deberá permitir el registro de nuevos usuarios, proporcionando un acceso seguro y personalizado a la plataforma. |
| **Secuencia Normal**        | 1. El usuario accede a la pantalla de registro. <br> 2. El sistema solicita los datos de identificación del usuario (nombre, correo electrónico, contraseña, etc.). <br> 3. El sistema valida la información proporcionada y crea una cuenta de usuario. <br> 4. El sistema confirma el registro exitoso y proporciona acceso al usuario. |
| **Excepciones**         | Si los datos proporcionados son incorrectos o ya existen en el sistema, se muestra un mensaje de error y el usuario debe corregirlos. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---

| **RF–02**               | **Baja de Usuario**                                                                                           |
|-------------------------|-----------------------------------------------------------------------------------------------------------|
| **Objetivos Asociados** | OBJ–02 Gestionar la eliminación de usuarios del sistema                                                   |
| **Requisitos Asociados** | RI–02 Información de usuarios registrados                                                                |
| **Descripción**         | El sistema deberá permitir la eliminación de registros de estudiantes cuando ya no estén activos en la plataforma. |
| **Secuencia Normal**        | 1. El administrador accede a la opción de baja de estudiante. <br> 2. El sistema muestra la lista de estudiantes registrados. <br> 3. El administrador selecciona al estudiante a dar de baja. <br> 4. El sistema confirma la eliminación del registro y borra la información del estudiante de la plataforma. |
| **Excepciones**         | Si el estudiante seleccionado no existe en el sistema, se muestra un mensaje de error indicando que el registro no se encuentra. |
| **Frecuencia Esperada** | Mensual, según sea necesario |
| **Estabilidad**         | Media |
| **Comentarios**         | Esta función debe realizarse con precaución para evitar la pérdida de información importante.             |

---

| **RF–03**               | **Edición de Datos del usuario**|
|-------------------------|-----------------------------------------------------------------------------------------------------------|
| **Campo**               | **Descripción**                                                                                           |
| **Objetivos Asociados** | OBJ–03 Gestionar la actualización de información de los usuarios                                          |
| **Requisitos Asociados** | RI–03 Información de usuarios actualizable                                                               |
| **Descripción**         | El sistema deberá permitir a los usuarios actualizar su información personal, manteniendo los datos al día. |
| **Secuencia Normal**        | 1. El usuario accede a la sección de edición de perfil. <br> 2. El sistema muestra los datos actuales del usuario. <br> 3. El usuario edita los datos que desea actualizar. <br> 4. El sistema valida los nuevos datos y guarda los cambios. <br> 5. El sistema confirma la actualización exitosa de los datos del usuario. |
| **Excepciones**         | Si la información ingresada es incorrecta o no cumple con los formatos requeridos, se muestra un mensaje de error y el usuario debe corregirla. |
| **Frecuencia Esperada** | Diario, según necesidad de los usuarios |
| **Estabilidad**         | Alta |
| **Comentarios**         | Es importante que los cambios realizados en los datos no afecten la seguridad ni la integridad del sistema. |


---

| **RF–04** | **Emisión de Recompensas** |
|-------------------------|----------------------------------|
| **Objetivos Asociados** | OBJ–02 Gestionar las recompensas |
| **Requisitos Asociados** | RI–02 Información sobre recompensas |
| **Descripción**         | El sistema debe permitir la emisión de recompensas a los usuarios que cumplan con los criterios establecidos (participación en actividades académicas o extracurriculares). |
| **Secuencia Normal**        | 1. El administrador accede al sistema para asignar recompensas. <br> 2. El sistema verifica que el usuario cumple con los criterios para recibir recompensas. <br> 3. El sistema emite la recompensa y la registra en la cuenta del usuario. <br> 4. El sistema notifica al usuario sobre la recompensa obtenida. |
| **Excepciones**         | Si el usuario no cumple con los requisitos, el sistema muestra un mensaje al administrador. |
| **Frecuencia Esperada** | Semanal |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |


---

| **RF–05** | **Validación de Actividades** |
|-------------------------|------------------------------|
| **Requisitos Asociados** | RI–03 Información sobre actividades |
| **Descripción**         | El sistema debe validar las actividades realizadas por los usuarios y registrarlas en su perfil para la acumulación de recompensas. |
| **Secuencia Normal**        | 1. El usuario registra su participación en una actividad. <br> 2. El sistema solicita detalles de la actividad (fecha, tipo, duración). <br> 3. El sistema verifica la validez de la actividad. <br> 4. Si es válida, la actividad se registra en el perfil del usuario. |
| **Excepciones**         | Si los detalles de la actividad son incompletos o incorrectos, el sistema solicita una corrección. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---

| **RF–06** | **Canjeo de Recompensas** |
|-------------------------|------------------------------------------|
| **Requisitos Asociados** | RI–04 Información sobre transacciones de canje |
| **Descripción**         | El sistema permitirá a los usuarios canjear sus recompensas acumuladas por beneficios específicos en establecimientos afiliados. |
| **Secuencia Normal**        | 1. El usuario accede a la sección de recompensas y selecciona una recompensa disponible para canjear. <br> 2. El sistema verifica que el usuario cuenta con suficientes puntos. <br> 3. Si la transacción es válida, el sistema actualiza el saldo de recompensas del usuario y emite un comprobante de canje. <br> 4. El usuario recibe el comprobante de canje y lo utiliza en el establecimiento correspondiente. |
| **Excepciones**         | Si el usuario no tiene puntos suficientes, el sistema muestra un mensaje indicando el saldo insuficiente. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---

| **RF–07** | **Consulta de Historial de Recompensas** |
|-------------------------|-----------------------------------------------|
| **Requisitos Asociados** | RI–05 Información sobre historial de recompensas |
| **Descripción**         | El sistema debe permitir a los usuarios consultar su historial de recompensas y actividades registradas. |
| **Secuencia Normal**        | 1. El usuario accede a la sección de historial en su perfil. <br> 2. El sistema muestra una lista detallada de recompensas obtenidas y actividades realizadas. <br> 3. El usuario puede filtrar el historial por fechas o tipos de actividad. |
| **Excepciones**         | Si no existen registros en el historial, el sistema muestra un mensaje indicando que no se encontraron resultados. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---





### 2.1 Diagrama de casos de uso

**Diagrama de registro de Usuario**

![5](https://github.com/user-attachments/assets/e97c05b2-1db6-4e76-a5e2-4dfbb42155c5)

**Diagrama de Asignacion de Actividades**

![6](https://github.com/user-attachments/assets/754a01c4-7568-400b-88e0-0302bbea8b1b)

**Diagrama de Alta de Actividades por parte del Usuario**

![7](https://github.com/user-attachments/assets/76d0104b-8b0c-4a87-9c4c-1fc28ab23791)

---



### 2.2 Definición de actores


|   **ACT-01**    |           **Usuario**                                                                       |
|-------------|----------------------------------------------------------------------------------------------|
| **Descripción** | Representa a los usuarios que interactúan con el sistema para solicitar y registrar servicios. |
| **Comentarios** | Ninguno                                                                                  |

---

| **ACT-02**       | **Administrador**                                                                                  |
|-------------|----------------------------------------------------------------------------------------------|
| **Descripción** | Persona que gestiona las actividades del sistema y asigna tareas a los usuarios.        |
| **Comentarios** | Ninguno                                                                                  |

---

| **ACT-03**       | **Prestador de Servicios**                                                                                  |
|-------------|----------------------------------------------------------------------------------------------|
| **Descripción** | Representa a los proveedores que ejecutan servicios solicitados por los usuarios.        |
| **Comentarios** | Ninguno                                                                                  |

---

| **ACT-04**       | **Administrador del Sistema**                                                                                  |
|-------------|----------------------------------------------------------------------------------------------|
| **Descripción** | Responsable de la supervisión y verificación de la identificación de los usuarios en el sistema. |
| **Comentarios** | Ninguno                                                                                  |

---

### 2.3 Casos de uso del sistema


| **Caso de Uso: Registro de Usuario**              | **Descripción**                                                                                                                                                                   |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–01 Registro de Usuario                                                                                                                                                |
| **Versión**            | 1.0 (08/11/2024)                                                                                                                                                                 |
| **Autor**            | Daniel                                                                                                                                                               |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                       |
| **Objetivos asociados**| OBJ–01 Gestionar autenticación y registro de usuarios                                                                                                                            |
| **Requisitos asociados** | RF–01 Registro de usuario                                                                                                                                                |
| **Descripción**        | Este caso de uso describe el proceso por el cual un usuario se registra en la plataforma para poder acceder a las funcionalidades del sistema.                                  |
| **Precondición**       | El usuario no debe estar registrado previamente en el sistema.                                                                                                                   |
| **Secuencia**          | 1. El usuario accede a la pantalla de registro. <br> 2. El sistema solicita los datos del usuario (nombre, correo electrónico, contraseña). <br> 3. El usuario confirma los datos ingresados. <br> 4. El sistema valida y crea la cuenta, enviando una confirmación de registro. |
| **Poscondición**       | El usuario queda registrado en la plataforma y puede iniciar sesión.                                                                                                            |
| **Excepciones**        | - Si el usuario ya está registrado, el sistema muestra un mensaje de error. <br> - Si algún dato es inválido, el sistema solicita la corrección.                               |
| **Rendimiento**        | El sistema debe responder en menos de 3 segundos al validar el registro.                                                                                                         |
| **Frecuencia esperada** | 10 veces/día                                                                                                                                                                    |
| **Importancia**        | Alta                                                                                                                                                                             |
| **Comentarios**        | Es fundamental para permitir el acceso a usuarios nuevos en la plataforma.                                                                                                       |

---

| **Caso de Uso: Baja de Usuario**                | **Descripción**                                                                                                                                                            |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–02 Baja de Estudiante                                                                                                                                                  |
| **Versión**              | 1.0 (12/11/2024)                                                                                                                                                           |
| **Autor**                | Daniel                                                                                                                                                                     |
| **Fuentes**              | Documentación del proyecto                                                                                                                                                 |
| **Objetivos asociados**  | OBJ–02 Gestionar la eliminación de registros de estudiantes                                                                          |
| **Requisitos asociados** | RF–02 Baja de Estudiante                                                                                                                                                   |
| **Descripción**          | Este caso de uso describe el proceso mediante el cual un administrador elimina el registro de un estudiante inactivo del sistema.                                          |
| **Precondición**         | El estudiante debe estar registrado previamente en el sistema y autorizado para ser eliminado.                                                                             |
| **Secuencia**            | 1. El administrador accede a la opción de baja de estudiante. <br> 2. El sistema muestra la lista de estudiantes registrados. <br> 3. El administrador selecciona al estudiante para dar de baja. <br> 4. El sistema solicita confirmación de eliminación. <br> 5. El sistema elimina el registro y notifica al administrador. |
| **Poscondición**         | El estudiante es eliminado del sistema y ya no aparece en la lista de estudiantes.                                                                                         |
| **Excepciones**          | - Si el estudiante seleccionado no existe, se muestra un mensaje de error. <br> - Si ocurre un error al eliminar el registro, el sistema solicita reintentar el proceso. |
| **Rendimiento**          | La eliminación del registro debe realizarse en menos de 3 segundos.                                                                                                        |
| **Frecuencia esperada**  | Mensual, según las necesidades de actualización de estudiantes activos                                                                                                     |
| **Importancia**          | Media                                                                                                                                                                      |
| **Comentarios**          | La eliminación debe manejarse con cuidado para evitar la pérdida de información importante.                                                                                |

---

| **Caso de Uso: Edición de Datos de Usuario**                | **Descripción**                                                                                                                                                            |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–03 Edición de Datos de Usuario                                                                                                                                         |
| **Versión**              | 1.0 (12/11/2024)                                                                                                                                                           |
| **Autor**                | Daniel                                                                                                                                                                     |
| **Fuentes**              | Documentación del proyecto                                                                                                                                                 |
| **Objetivos asociados**  | OBJ–03 Mantener la información actualizada de los usuarios                                                                                                                |
| **Requisitos asociados** | RF–03 Edición de Datos de Usuario                                                                                                                                          |
| **Descripción**          | Este caso de uso describe el proceso mediante el cual un usuario puede actualizar sus datos personales en el sistema.                                                     |
| **Precondición**         | El usuario debe estar registrado y autenticado en el sistema.                                                                                                             |
| **Secuencia**            | 1. El usuario accede a la sección de edición de su perfil. <br> 2. El sistema muestra los datos actuales del usuario. <br> 3. El usuario edita la información deseada. <br> 4. El sistema valida los cambios ingresados. <br> 5. El sistema guarda los cambios y muestra una confirmación de actualización. |
| **Poscondición**         | Los datos del usuario se actualizan en el sistema y se reflejan en su perfil.                                                                                             |
| **Excepciones**          | - Si algún dato ingresado es inválido, el sistema solicita corrección. <br> - Si ocurre un error al actualizar, el sistema informa al usuario y solicita reintentar.       |
| **Rendimiento**          | Los cambios deben reflejarse en el perfil en menos de 3 segundos.                                                                                                         |
| **Frecuencia esperada**  | Diario, según la necesidad de los usuarios                                                                                                                                |
| **Importancia**          | Alta                                                                                                                                                                      |
| **Comentarios**          | La precisión en la edición de datos es clave para mantener la integridad de la información del usuario.                                                                   |


---


| **Caso de Uso: Emisión de Recompensas**              | **Descripción**                                                                                                                                                                   |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–04 Emisión de Recompensas                                                                                                                                                |
| **Versión**            | 1.0 (08/11/2024)                                                                                                                                                                 |
| **Autor**            | Daniel                                                                                                                                                               |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                       |
| **Objetivos asociados**| OBJ–02 Asignar recompensas a los usuarios                                                                                                                                        |
| **Requisitos asociados** | RF–02 Emisión de recompensas                                                                                                                                             |
| **Descripción**        | Este caso de uso describe el proceso mediante el cual un administrador otorga recompensas a los usuarios que han cumplido con los requisitos establecidos.                       |
| **Precondición**       | El usuario debe haber completado actividades o criterios definidos para recibir la recompensa.                                                                                   |
| **Secuencia**          | 1. El administrador selecciona al usuario. <br> 2. El sistema verifica el cumplimiento de los requisitos. <br> 3. El sistema emite la recompensa. <br> 4. El usuario recibe una notificación de la recompensa obtenida. |
| **Poscondición**       | La recompensa queda registrada en el perfil del usuario.                                                                                                                         |
| **Excepciones**        | - Si el usuario no cumple con los requisitos, se muestra un mensaje de error al administrador.                                                                                   |
| **Rendimiento**        | El sistema debe procesar la emisión en menos de 2 segundos.                                                                                                                      |
| **Frecuencia esperada** | 20 veces/mes                                                                                                                                                                    |
| **Importancia**        | Media                                                                                                                                                                            |
| **Comentarios**        | Facilita la motivación y participación de los usuarios en las actividades de la plataforma.                                                                                       |

---

| **Caso de Uso: Canjeo de Recompensas**              | **Descripción**                                                                                                                                                                   |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–05 Canje de Recompensas                                                                                                                                               |
| **Versión**            | 1.0 (08/11/2024)                                                                                                                                                                 |
| **Autor**            | Daniel                                                                                                                                                               |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                       |
| **Objetivos asociados**| OBJ–03 Gestionar el canje de recompensas                                                                                                                                        |
| **Requisitos asociados** | RF–03 Canje de recompensas                                                                                                                                             |
| **Descripción**        | Este caso de uso permite al usuario canjear sus recompensas acumuladas por beneficios en los establecimientos afiliados.                                                         |
| **Precondición**       | El usuario debe tener puntos o tokens suficientes acumulados.                                                                                                                    |
| **Secuencia**          | 1. El usuario selecciona la recompensa a canjear. <br> 2. El sistema verifica el saldo de puntos. <br> 3. Se genera un comprobante de canje. <br> 4. El usuario recibe el comprobante para usar en el establecimiento. |
| **Poscondición**       | El saldo de recompensas del usuario se actualiza.                                                                                                                                |
| **Excepciones**        | - Si el saldo es insuficiente, el sistema muestra un mensaje de error.                                                                                                           |
| **Rendimiento**        | El sistema debe completar el canje en menos de 3 segundos.                                                                                                                       |
| **Frecuencia esperada** | 30 veces/día                                                                                                                                                                    |
| **Importancia**        | Alta                                                                                                                                                                             |
| **Comentarios**        | Fomenta el uso de la plataforma al ofrecer recompensas tangibles a los usuarios.                                                                                                 |

---

| **Caso de Uso: Consulta de Historial de Recompensas**              | **Descripción**                                                                                                                                                                   |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador y nombre** | CU–06 Consulta de Historial de Recompensas                                                                                                                                |
| **Versión**            | 1.0 (08/11/2024)                                                                                                                                                                 |
| **Autor**            | Daniel                                                                                                                                                               |
| **Fuentes**            | Documentación del proyecto                                                                                                                                                       |
| **Objetivos asociados**| OBJ–04 Proporcionar transparencia en el historial de recompensas                                                                                                                 |
| **Requisitos asociados** | RF–04 Consulta de historial de recompensas                                                                                                                                      |
| **Descripción**        | Este caso de uso permite al usuario consultar su historial de actividades y recompensas acumuladas en su perfil.                                                                 |
| **Precondición**       | El usuario debe estar autenticado en el sistema.                                                                                                                                  |
| **Secuencia**          | 1. El usuario accede a la sección de historial en su perfil. <br> 2. El sistema muestra las actividades y recompensas acumuladas. <br> 3. El usuario puede filtrar resultados por fecha o tipo de actividad. |
| **Poscondición**       | El usuario obtiene una vista detallada de su historial de recompensas.                                                                                                           |
| **Excepciones**        | - Si no hay registros, el sistema muestra un mensaje indicando que no hay actividades.                                                                                           |
| **Rendimiento**        | El sistema debe mostrar el historial en menos de 3 segundos.                                                                                                                     |
| **Frecuencia esperada** | Diario                                                                                                                                                                          |
| **Importancia**        | Media                                                                                                                                                                            |
| **Comentarios**        | Es importante para que el usuario pueda llevar un control de sus logros y recompensas en la plataforma.                                                                          |

---




### 3. Requisitos no funcionales


| **RNF-01**                | Seguridad de Datos                       |
|---------------------------|------------------------------------------|
| **Objetivos Asociados**   | OBJ–04: Identificar y verificar usuarios |
| **Requisitos Asociados**  | Autenticación segura de usuarios, encriptación de datos personales |
| **Descripción**           | El sistema debe proteger los datos personales de estudiantes mediante protocolos de encriptación y garantizar que solo usuarios válidos puedan acceder. |
| **Comentarios**           | Implementar autenticación multifactor y encriptación SSL/TLS para datos en tránsito y almacenamiento seguro. |

---

| **RNF-02**                | Experiencia de Usuario                   |
|---------------------------|------------------------------------------|
| **Objetivos Asociados**   | OBJ–01: Gestionar el registro de actividades, OBJ–07: Verificar y mostrar detalles de actividades |
| **Requisitos Asociados**  | Diseño de interfaz amigable, accesible y adaptable a diferentes dispositivos |
| **Descripción**           | La interfaz debe ser clara, fácil de usar y accesible para estudiantes en dispositivos móviles y de escritorio. |
| **Comentarios**           | Debe cumplir con estándares de accesibilidad web (WCAG) y estar optimizada para navegadores populares. |

---

| **RNF-03**                | Disponibilidad                          |
|---------------------------|------------------------------------------|
| **Objetivos Asociados**   | OBJ–06: Registrar estado y mantenimiento de servicios |
| **Requisitos Asociados**  | Sistema disponible al menos el 95% del tiempo, con tiempos de mantenimiento planificados |
| **Descripción**           | El sistema debe estar operativo la mayor parte del tiempo, con ventanas de mantenimiento programadas en horarios no pico. |
| **Comentarios**           | Utilizar un sistema de respaldo para minimizar interrupciones en el servicio. |

---

| **RNF-04**                | Rendimiento                             |
|---------------------------|------------------------------------------|
| **Objetivos Asociados**   | OBJ–03: Clasificar servicios y actividades |
| **Requisitos Asociados**  | El sistema debe responder en menos de 15 segundos bajo carga estándar de usuarios |
| **Descripción**           | El sistema debe gestionar eficientemente las solicitudes de los usuarios sin retrasos notables, aún en momentos de alta demanda. |
| **Comentarios**           | Realizar pruebas de carga periódicas y optimizar consultas y almacenamiento de datos. |

---

| **RNF-05**                | Integración con Plataformas Externas     |
|---------------------------|------------------------------------------|
| **Objetivos Asociados**   | OBJ–01: Gestionar el registro de actividades, OBJ–02: Gestionar la asignación de actividades |
| **Requisitos Asociados**  | Compatibilidad con plataformas educativas (ej., MindBox, Google Classroom) para sincronización de datos |
| **Descripción**           | El sistema debe integrarse con plataformas del instituto para facilitar la validación de asistencia y tareas en tiempo real. |
| **Comentarios**           | La integración debe ser estable y permitir la actualización automática de datos académicos. |

---

