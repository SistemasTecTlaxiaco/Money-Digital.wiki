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

#### Tabla11 Registro y Autenticación de Usuarios

| **Elemento**                            | **Descripción**                                                                                                                                                                           |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Registro y Autenticación de Usuarios** | Permitir a los usuarios registrarse y autenticarse en el sistema, asegurando su identidad mediante un proceso de validación.                                                              |

---

#### Tabla12 Emisión de Recompensas

| **Elemento**                  | **Descripción**                                                                                                                                                                       |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Emisión de Recompensas**    | Generar y validar conectores de recompensas para los estudiantes que cumplen ciertos criterios.                                                                                       |

---

#### Tabla13 Asignación de Premios

| **Elemento**                   | **Descripción**                                                                                                                                                                       |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Asignación de Premios**       | Facilitar la asignación de premios a través de canales específicos definidos en el sistema.                                                                                           |

---

#### Tabla14 Actualización de Conexiones

| **Elemento**                    | **Descripción**                                                                                                                                                                       |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Actualización de Conexiones**  | Gestionar las conexiones de usuarios en tiempo real para asegurar la emisión de conectores y la asignación de recompensas adecuadas.                                                  |

---





### 9.2.1 Diagramas de casos de uso

**Diagrama de casos de uso 1**

![4](https://github.com/user-attachments/assets/fcc749d5-f674-4f1f-8abd-3b05fe20592d)


---



### 9.2.2 Definición de actores

#### Tabla15 Estudiantes

| **Actor**        | **Descripción**                                                                                                                                       |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Estudiante**   | Usuario principal que recibe las recompensas e interactúa con el sistema.                                                                             |

---

#### Tabla16 Administrador del Sistema

| **Actor**                   | **Descripción**                                                                                                                                       |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Administrador del Sistema** | Gestiona la emisión de recompensas y tiene acceso a la configuración de las reglas de negocio.                                                     |

---

#### Tabla17 Comunidad

| **Actor**       | **Descripción**                                                                                                                                       |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Comunidad**   | Entidad que se beneficia indirectamente de la participación de estudiantes en actividades.                                                            |

---

### 9.2.3 Casos de uso del sistema

#### Tabla18 Estudiantes del grupo 5BS

| **Caso de Uso**                   | **Descripción**                                                                                                                                                           |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Estudiantes del grupo 5BS**     | Son los usuarios principales del sistema, quienes acumularán tokens al participar en actividades académicas y/o extracurriculares, y podrán canjear estos tokens por recompensas válidas en la institución. |

---

#### Tabla19 Docentes y Administradores del Instituto Tecnológico de Tlaxiaco

| **Caso de Uso**                                        | **Descripción**                                                                                                                                                       |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Docentes y Administradores del Instituto Tecnológico de Tlaxiaco** | Son los responsables de registrar y validar la participación de los estudiantes en actividades que otorgarán tokens.                                                  |

---

#### Tabla20 Comercios locales

| **Caso de Uso**             | **Descripción**                                                                                                                                                           |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Comercios locales**       | Son las entidades que colaborarán con la plataforma, ofreciendo descuentos o productos a cambio de tokens, promoviendo la integración de la comunidad estudiantil con la economía local. |

---







### 9.3 Requisitos no funcionales

#### Tabla21 Usuabilidad

| **Requisito No Funcional** | **Descripción**                                                                                                                                                           |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Usuabilidad**             | El sistema debe ser fácil de usar para estudiantes sin conocimientos técnicos.                                                                                            |

---

#### Tabla22 Disponibilidad

| **Requisito No Funcional** | **Descripción**                                                                                                                                                           |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Disponibilidad**         | El sistema debe ser accesible al menos el 95% del tiempo durante horarios académicos.                                                                                     |

---

#### Tabla23 Escalabilidad

| **Requisito No Funcional** | **Descripción**                                                                                                                                                           |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Escalabilidad**          | El sistema debe permitir la inclusión de nuevos usuarios y la expansión de premios y recompensas.                                                                         |

---

#### Tabla24 Seguridad

| **Requisito No Funcional** | **Descripción**                                                                                                                                                           |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Seguridad**              | Protección de datos de usuario y validación de transacciones para evitar el uso indebido.                                                                                 |

