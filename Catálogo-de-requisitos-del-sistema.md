### 9.1 Requisitos de almacenamiento de información

#### Tabla9 Seguridad y Autenticación

| **Elemento**               | **Descripción**                                                                                                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Seguridad y Autenticación** | Solo los usuarios autenticados pueden acceder al sistema, protegiendo la información y asegurando que sea accesible solo para los autorizados.                                     |

---

#### Tabla10 Persistencia de Datos

| **Elemento**               | **Descripción**                                                                                                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Persistencia de Datos**   | El sistema debe almacenar los datos de recompensas y transacciones, así como la validación de cada conector emitido, garantizando que la información esté disponible para futuras consultas. |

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

![1](https://github.com/user-attachments/assets/2e30a0ed-7719-4934-a4a4-c0ca8da2a27f)

**Diagrama de casos de uso 2**

![2](https://github.com/user-attachments/assets/1f72ea2f-8d13-4d21-b805-362bb086eea2)

**Diagrama de casos de uso 3**

![3](https://github.com/user-attachments/assets/dd589042-619d-4347-9a59-d295a71988d6)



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

