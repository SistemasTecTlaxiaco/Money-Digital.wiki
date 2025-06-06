**BACK-END**

----------------
1. Introducción
El back-end del sistema es el núcleo lógico que orquesta la autenticación de usuarios, la asignación de conectores (puntos), la comunicación con los contratos inteligentes y el almacenamiento de datos. Se ha desarrollado con un enfoque modular para garantizar escalabilidad, seguridad y rendimiento.
--------------
2. Arquitectura General
Lenguaje principal: Node.js

Lenguaje complementario: Rust (componentes críticos)

Base de datos: MySQL

Blockchain: Stellar XLM 

Contratos inteligentes: Desarrollados con tecnología de Stellar (soroban)

Interfaz con blockchain: Vue.js

--------------

3. Funcionalidades Principales
Autenticación con JWT y roles (estudiante, docente, negocio)

Registro de actividades con validación cruzada

Asignación y consulta de conectores (puntos)

Validación y ejecución de transacciones on-chain

Notificaciones de estado (transacción enviada, confirmada, fallida)

---------------

4. Flujos Importantes


Flujo / Componente | FLU–01: Registro de Actividades | FLU–02: Canje de Recompensas | FLU–03: Consulta de Historial
-- | -- | -- | --
Descripción del Flujo | El docente registra una actividad asociada a uno o más estudiantes. Se validan los datos y se ejecuta el contrato Soroban que asigna XLM. | El estudiante solicita canjear XLM por una recompensa. Se valida el saldo y se transfiere a la cuenta del comercio en Stellar. | El usuario (estudiante/docente) accede a un historial de actividades y transacciones relacionadas.
Participantes | Docente, Sistema, Contrato Soroban | Estudiante, Sistema, Comercio, Contrato Soroban | Usuario (estudiante o docente), Sistema
Blockchain | Stellar (contrato invocado para asignar XLM) | Stellar (contrato ejecuta transferencia de XLM) | Stellar (consulta de hash o ID de transacción)
Base de datos | Guarda actividad, vínculo con usuario y TX hash | Guarda transacción de canje, ID de comercio y hash de blockchain | Consulta transacciones y actividades registradas
Contrato Inteligente Involucrado | ✔ Soroban – Asignación de recompensa en XLM | ✔ Soroban – Transferencia de XLM a comercio | ✖ No aplica (solo lectura)
Validaciones | Verificación de datos de actividad y autenticidad del docente | Validación de saldo en XLM, existencia de recompensa y validez del comercio | Validación de token de sesión y permisos del usuario
Resultado Esperado | Actividad registrada, XLM asignado al estudiante, TX confirmada | XLM transferido, recompensa canjeada, comercio notificado | Historial visualizado con detalles y enlaces a Stellar
Riesgos Potenciales | Errores en validación de datos o firma de TX | Intento de canje sin saldo suficiente o comercio inválido | Saturación de consultas o falta de sincronización
Estabilidad del Proceso | Alta | Media–Alta | Alta
Comentarios | Puede integrarse con módulos de seguimiento docente | Se recomienda interfaz de confirmación en tiempo real | Ideal para auditorías internas y revisión académica

--------------
5. Consideraciones Técnicas
Costo de transacciones (fees): Se minimiza utilizando cuentas de batch y manejando límites diarios.

Escalabilidad: Compatible con futuros despliegues en sidechains de Stellar o Soroban localnets.

Seguridad: Toda operación sensible se firma con claves criptográficas seguras gestionadas en el servidor.

------------
![image](https://github.com/user-attachments/assets/658fab5d-cba7-4d15-bcc2-9691625685ab)

![image](https://github.com/user-attachments/assets/8364bec6-413e-4a9a-9d94-212916cbb261)

![image](https://github.com/user-attachments/assets/10186c65-9f04-4db4-b223-f259240d968d)

![image](https://github.com/user-attachments/assets/8da627d3-dd7c-4de7-8605-df909c832b53)

![image](https://github.com/user-attachments/assets/d5e69ff5-5e4a-4fec-8882-b366a7268c96)

![image](https://github.com/user-attachments/assets/85bdc5bd-4fbe-44ef-8fc8-fa4f98071422)

-----------------

**FRONT-END**

----------------

1. Introducción
El front-end del sistema ofrece una interfaz web amigable e intuitiva para que los usuarios interactúen con la plataforma: registren actividades, consulten sus recompensas en XLM, participen en eventos y canjeen sus incentivos en negocios aliados.

-------

2. Roles y Funcionalidades
Estudiantes
Visualizar actividades asignadas

Consultar su saldo de XLM

Canjear recompensas en comercios locales

Ver historial de transacciones

Docentes
Registrar nuevas actividades

Asignar recompensas a estudiantes

Validar cumplimiento de eventos

Comercios
Verificar validez de canjes

Confirmar recepción de transacciones

Publicar catálogo de recompensas

---------

![image](https://github.com/user-attachments/assets/a216b4a9-caf8-49d2-b6c2-df990207cfb0)

![image](https://github.com/user-attachments/assets/67cf680a-7f60-4451-bbe2-6cb362473e5a)

![image](https://github.com/user-attachments/assets/04fea314-e109-4332-ad2a-00578d3fd75f)

![image](https://github.com/user-attachments/assets/4cd4a23f-ae71-49a8-b896-6a8062fc7557)

![image](https://github.com/user-attachments/assets/8120f583-a16c-4268-b4dd-8b2f6713a6bb)

![image](https://github.com/user-attachments/assets/2d6e8aeb-994c-4043-a26b-d49977d75f4b)

![image](https://github.com/user-attachments/assets/2c9317f7-87b7-4a04-b7f3-ad0d138a0098)
