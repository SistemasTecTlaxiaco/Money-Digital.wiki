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




