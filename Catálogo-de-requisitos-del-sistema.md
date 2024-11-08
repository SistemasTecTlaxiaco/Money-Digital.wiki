### 9.1 Requisitos de almacenamiento de información

| **RI-01** |**User Activity Information** |
|---------------------------|-----------------------------|
| **Objectives Associated** |**OBJ–01 Manage activity logs**|
| **Requirements Associated** | RF–01 User registration <br> RF–02 Activity submission <br> RF–05 Review activity history |
| **Description** | The system must store user activity information, particularly details about logged activities on the platform. |
| **Specific Data** | - Activity type <br> - Submission timestamp <br> - Associated rewards or tokens <br> - Status of activity (completed, pending, etc.) |
| **Temporal Interval** | Present only |
| **Stability** | High |
| **Comments** | None |

---


| **RI–02** | **Reward and Transaction Data** |
|---------------------------|-------------------------------------------|
| **Objectives Associated** | **OBJ–03 Manage reward issuance and tracking** |
| **Requirements Associated** | RF–03 Reward issuance <br> RF–07 Transaction history <br> RF–08 Reward redemption |
| **Description** | The system should store data related to rewards issued to users and track all transactions conducted within the platform. |
| **Specific Data** | - Reward type and amount <br> - Transaction date <br> - User account balance <br> - Redemption status |
| **Temporal Interval** | Present only |
| **Stability** | High |
| **Comments** | Data should be securely stored to ensure transaction traceability |

---

| **RI–03** | **Community Engagement Data** |
|---------------------------|----------------------------------------|
| **Objectives Associated** | OBJ–04 Enhance community involvement |
| **Requirements Associated** | RF–09 Event participation <br> RF–10 Feedback collection <br> RF–11 Community contributions |
| **Description** | The system must track user participation in community events, recording contributions and feedback provided by users. |
| **Specific Data** | - Event name and description <br> - Participation status <br> - Feedback or comments from users <br> - Community rating (if applicable) |
| **Temporal Interval** | Past and present |
| **Stability** | Medium |
| **Comments** | Data can help evaluate the platform's impact on community engagement |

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

