### 9.1 Requisitos de almacenamiento de información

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





### 9.2 Requisitos funcionales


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

| **RF–02** | **Emisión de Recompensas** |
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

| **RF–03** | **Validación de Actividades** |
|-------------------------|------------------------------|
| **Requisitos Asociados** | RI–03 Información sobre actividades |
| **Descripción**         | El sistema debe validar las actividades realizadas por los usuarios y registrarlas en su perfil para la acumulación de recompensas. |
| **Secuencia Normal**        | 1. El usuario registra su participación en una actividad. <br> 2. El sistema solicita detalles de la actividad (fecha, tipo, duración). <br> 3. El sistema verifica la validez de la actividad. <br> 4. Si es válida, la actividad se registra en el perfil del usuario. |
| **Excepciones**         | Si los detalles de la actividad son incompletos o incorrectos, el sistema solicita una corrección. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---

| **RF–04** | **Canje de Recompensas** |
|-------------------------|------------------------------------------|
| **Requisitos Asociados** | RI–04 Información sobre transacciones de canje |
| **Descripción**         | El sistema permitirá a los usuarios canjear sus recompensas acumuladas por beneficios específicos en establecimientos afiliados. |
| **Secuencia Normal**        | 1. El usuario accede a la sección de recompensas y selecciona una recompensa disponible para canjear. <br> 2. El sistema verifica que el usuario cuenta con suficientes puntos. <br> 3. Si la transacción es válida, el sistema actualiza el saldo de recompensas del usuario y emite un comprobante de canje. <br> 4. El usuario recibe el comprobante de canje y lo utiliza en el establecimiento correspondiente. |
| **Excepciones**         | Si el usuario no tiene puntos suficientes, el sistema muestra un mensaje indicando el saldo insuficiente. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---

| **RF–05** | **Consulta de Historial de Recompensas** |
|-------------------------|-----------------------------------------------|
| **Requisitos Asociados** | RI–05 Información sobre historial de recompensas |
| **Descripción**         | El sistema debe permitir a los usuarios consultar su historial de recompensas y actividades registradas. |
| **Secuencia Normal**        | 1. El usuario accede a la sección de historial en su perfil. <br> 2. El sistema muestra una lista detallada de recompensas obtenidas y actividades realizadas. <br> 3. El usuario puede filtrar el historial por fechas o tipos de actividad. |
| **Excepciones**         | Si no existen registros en el historial, el sistema muestra un mensaje indicando que no se encontraron resultados. |
| **Frecuencia Esperada** | Diario |
| **Estabilidad**         | Alta |
| **Comentarios**         | Ninguno |

---





### 9.2.1 Diagramas de casos de uso

**Diagrama de casos de uso 1**

![4](https://github.com/user-attachments/assets/fcc749d5-f674-4f1f-8abd-3b05fe20592d)


---



### 9.2.2 Definición de actores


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





### 9.3 Requisitos no funcionales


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

