**9.1 Requisitos de almacenamiento de información**

* Seguridad y Autenticación : Solo los usuarios autenticados pueden acceder al sistema, protegiendo la información y asegurando que sea accesible solo para los autorizados.

* Persistencia de Datos : El sistema debe almacenar los datos de recompensas y transacciones, así como la validación de cada conector emitido, garantizando que la información esté disponible para futuras consultas.

**9.2 Requisitos funcionales**

* Registro y Autenticación de Usuarios : Permitir a los usuarios registrarse y autenticarse en el sistema, asegurando su identidad mediante un proceso de validación.

* Emisión de Recompensas : Generar y validar conectores de recompensas para los estudiantes que cumplen ciertos criterios.

* Asignación de Premios : Facilitar la asignación de premios a través de canales específicos definidos en el sistema.

* Actualización de Conexiones : Gestionar las conexiones de usuarios en tiempo real para asegurar la emisión de conectores y asignación de recompensas adecuadas.


**9.2.1 Diagramas de casos de uso **

+------------------------------------------------+
|                   Inicio                       |
+------------------------------------------------+
               |
               V
+------------------------------------------------+
|   Autenticación de Usuario                     |
|   - El sistema verifica la identidad           |
|     del estudiante                             |
+------------------------------------------------+
               |
               V
+------------------------------------------------+
|   Gestión de Conectores                        |
|   - Emisión de conectores de recompensa        |
|   - Validación de conectores                   |
+------------------------------------------------+
               |
               V
+------------------------------------------------+
|   Asignación de Premios                        |
|   - Selección de premios por parte del         |
|     estudiante                                 |
|   - Entrega de premios a través de canales     |
|     específicos                                |
+------------------------------------------------+
               |
               V
+------------------------------------------------+
|   Gestión de Fuentes de Ingreso                |
|   - Configuración de monetización y fuentes    |
|     de ingresos                                |
+------------------------------------------------+
               |
               V
+------------------------------------------------+
|                   Fin                          |
+------------------------------------------------+



**9.2.2 Definición de actores** 

* Estudiante : Usuario principal que recibe las recompensas e interactúa con el sistema.

* Administrador del Sistema : Gestiona la emisión de recompensas y tiene acceso a la configuración de las reglas de negocio.

* Comunidad : Entidad que se beneficia indirectamente de la participación de estudiantes en actividades.

**9.2.3 Casos de uso del sistema**

**Estudiantes del grupo 5BS**: Son los usuarios principales del sistema, quienes acumularán tokens al participar en actividades académicas y/o extracurriculares, de tal modo que podrán canjear estos tokens por recompensas que son válidos en la institución.

**Docentes y Administradores del Instituto Tecnológico de Tlaxiaco**: Son los responsables de registrar y validar la participación de los estudiantes en actividades que otorgarán tokens.

**Comercios locales**: Son las entidades que colaborarán con la plataforma, ofreciendo descuentos o productos a cambio de tokens, promoviendo la integración de la comunidad estudiantil con la economía local.

**9.3 Requisitos no funcionales**

* Usabilidad : El sistema debe ser fácil de usar para estudiantes sin conocimientos técnicos.

* Disponibilidad : Accesible al menos 95% del tiempo durante horarios académicos.

* Escalabilidad : El sistema debe permitir la inclusión de nuevos usuarios y la expansión de premios y recompensas.

* Seguridad : Protección de datos de usuario y validación de transacciones para evitar el uso indebido.