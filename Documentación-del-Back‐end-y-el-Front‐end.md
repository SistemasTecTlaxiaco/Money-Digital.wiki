**Back-End**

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

<html>
<body>
<!--StartFragment--><html><head></head><body>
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

</body></html><!--EndFragment-->
</body>
</html>

