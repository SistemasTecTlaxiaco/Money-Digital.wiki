 ##  PROPUESTA FINAL DE PROYECTO  


---

## 1. Justificación del Proyecto  

En la actualidad, la digitalización de los servicios financieros ha transformado la manera en que las personas administran, envían y reciben dinero. Sin embargo, dentro del entorno académico aún existe una brecha significativa en el conocimiento y uso de estas tecnologías, especialmente cuando se trata de herramientas basadas en **blockchain** y **contratos inteligentes**.  

El proyecto **Money Digital** nace con la finalidad de desarrollar una **aplicación descentralizada (DApp)** que permita la **gestión de finanzas digitales y recompensas académicas**, aprovechando la tecnología **blockchain** mediante **contratos inteligentes en la red Stellar (Soroban)**.  

Esta DApp tiene como objetivo brindar a los usuarios —principalmente estudiantes y docentes— una plataforma que les permita:  
- Administrar y consultar sus recompensas o tokens.  
- Realizar transacciones digitales de manera segura.  
- Conocer su historial financiero de recompensas o incentivos.  
- Fomentar la educación financiera a través del uso de tecnología Web3.  

Además, **Money Digital** busca impulsar el aprendizaje práctico y el trabajo colaborativo entre estudiantes mediante la integración de conocimientos de **programación, diseño, bases de datos, blockchain y metodologías ágiles**, reforzando la vinculación entre la teoría y la práctica.  

En términos generales, el proyecto contribuye al desarrollo de competencias digitales, la innovación tecnológica y el fortalecimiento de la comunidad académica mediante la implementación de una solución moderna, transparente y confiable.  

---

## 2. Objetivo General 

Desarrollar una aplicación descentralizada (**DApp**) denominada **Money Digital**, que permita la **gestión de recompensas y transacciones digitales** en un entorno seguro y transparente utilizando **contratos inteligentes** sobre la red **Stellar**, fortaleciendo las competencias tecnológicas y la educación financiera de los usuarios.  

---

## 3. Objetivos Específicos  

- Diseñar una interfaz gráfica funcional e intuitiva para la interacción del usuario con la DApp.  
- Implementar un **contrato inteligente Soroban** que gestione la emisión, transferencia y registro de tokens digitales.  
- Integrar la capa frontend con el contrato desplegado en la **testnet de Stellar**.  
- Realizar pruebas funcionales que garanticen la seguridad y consistencia del sistema.  
- Documentar los procesos técnicos, flujos y resultados dentro del repositorio GitHub del proyecto.  

---

## 4. Alcance del Proyecto  

El sistema **Money Digital** estará diseñado para funcionar como una **plataforma de administración de tokens digitales** en un entorno de pruebas académico.  
El proyecto contempla:  
- Desarrollo de una interfaz web que permita el registro de usuarios y la visualización de sus balances.  
- Creación de un **contrato inteligente** para la gestión de recompensas digitales.  
- Integración con la **red Stellar (testnet)** para realizar transacciones simuladas.  
- Un panel de administración para controlar y monitorear recompensas emitidas.  
- Documentación técnica completa y un instructivo de uso publicado en el Wiki del repositorio.  

**No se considera** dentro del alcance la implementación de un sistema financiero real con transacciones monetarias, ya que el propósito es educativo y de simulación.  

---

## 5. Cronograma de Alto Nivel   

| **Fase** | **Actividades Principales** | **Responsable(s)** | **Duración Estimada** |
|-----------|-----------------------------|---------------------|------------------------|
| **1. Análisis y Diseño** | Definición de requerimientos, casos de uso, estructura de la DApp y diseño del flujo de usuario. | Jaczibeth y Vanessa | 1 semana |
| **2. Configuración del Entorno y Repositorio** | Creación del repositorio, instalación de dependencias, configuración del entorno Soroban y documentación inicial. | Daniel | 3 días |
| **3. Desarrollo del Frontend** | Implementación del diseño visual, estructura de navegación, formularios de interacción y conexión inicial con el contrato. | Vanessa | 1 semana |
| **4. Desarrollo del Smart Contract y Backend** | Programación del contrato inteligente, funciones de emisión y transferencia de tokens, y conexión con la testnet de Stellar. | Jaczibeth | 1 semana |
| **5. Integración y Pruebas** | Integración total del sistema, verificación de funciones, depuración de errores y optimización de la interfaz. | Todo el equipo | 4 días |
| **6. Documentación y Entrega Final** | Redacción del README, guía de uso, documentación técnica y entrega final en GitHub. | Daniel | 3 días |

**Duración total estimada:** 4 semanas  

---

## 6. Asignación de Roles y Responsabilidades 

| **Integrante** | **Rol Principal** | **Responsabilidades** |
|----------------|-------------------|------------------------|
| **Jaczibeth** | Desarrolladora Blockchain y Gestora Técnica | - Programar y desplegar el contrato inteligente Soroban. <br> - Configurar la conexión con la red Stellar. <br> - Supervisar la integración técnica del proyecto y validar el flujo de datos. |
| **Vanessa** | Diseñadora Frontend y Comunicadora del Proyecto | - Diseñar la interfaz visual con enfoque en experiencia de usuario (UX/UI). <br> - Documentar los avances en GitHub Wiki. <br> - Coordinar la presentación y comunicación con el equipo. |
| **Daniel** | Desarrollador Full Stack y Documentador Técnico | - Integrar frontend con el backend y contrato inteligente. <br> - Realizar pruebas de funcionalidad y rendimiento. <br> - Redactar la documentación técnica y el manual de usuario. |

**Colaboración conjunta:**  
Los tres integrantes participarán en la revisión de código, validación de entregas, pruebas funcionales y reuniones de seguimiento. Se fomentará la toma de decisiones colaborativas basadas en consenso técnico.  

---

## 7. Código de Conducta y Políticas de Comunicación — “El Manifiesto de Comunicación” 🧭  

###  **Tiempo de Respuesta**  
Todos los *issues*, *pull requests* o solicitudes en **GitHub** deberán recibir atención en un plazo máximo de **24 horas hábiles**.  
Esto garantiza una colaboración constante y evita retrasos en las etapas de desarrollo.  

---

###  **Canales Oficiales de Comunicación**  
- **GitHub:** Control de versiones, seguimiento de tareas, documentación de avances y gestión de incidencias.  
- **Discord / Slack:** Comunicación diaria y coordinación de tareas en tiempo real.  
- **Google Docs / Notion:** Espacios colaborativos para elaborar reportes, documentación técnica y planificación de actividades.  

Cada integrante deberá revisar los canales al menos una vez al día y mantener un tono de comunicación formal, claro y respetuoso.  

---

###  **Revisión y Calidad del Código**  
- Todo *commit* debe incluir un **mensaje claro y descriptivo** que explique el cambio realizado.  
- Antes de fusionar cualquier rama a la principal, el código será **revisado por otro miembro del equipo** para asegurar su calidad.  
- Se implementarán **estándares de codificación, formato y nomenclatura** establecidos en el **README técnico**.  
- El código deberá ser legible, modular y bien comentado, priorizando la mantenibilidad.  

---

### **Colaboración y Respeto**  
- Las **decisiones técnicas se tomarán por consenso**, valorando los argumentos de cada integrante.  
- Se fomentará un entorno de **colaboración, respeto y apoyo mutuo**.  
- La retroalimentación será siempre **constructiva** y enfocada en la mejora del proyecto.  
- En caso de conflictos o desacuerdos, se recurrirá al diálogo y la búsqueda de soluciones que beneficien al equipo y al objetivo final del proyecto.  

---

## 8. Entregables Finales 

- Código fuente del proyecto en GitHub.  
- Contrato inteligente Soroban desplegado en red de prueba (testnet).  
- Documentación técnica y guía de uso.  
- Manual de instalación y despliegue.  
- Video de presentación o demo funcional de la DApp.  

---

## 9. Conclusiones 

El desarrollo de **Money Digital** representa una oportunidad valiosa para integrar conocimientos de distintas áreas tecnológicas en un solo proyecto funcional.  
Además, promueve la comprensión práctica del **ecosistema blockchain** y el uso responsable de la tecnología descentralizada.  

El equipo busca, a través de este proyecto, fortalecer sus habilidades en desarrollo colaborativo, comunicación efectiva y aplicación de metodologías ágiles, contribuyendo al avance de la innovación tecnológica dentro del ámbito académico.  

---

**Documento elaborado por:**  
**Jaczibeth, Vanessa y Daniel**  
Proyecto **Money Digital --(Noviembre 2025)**  
