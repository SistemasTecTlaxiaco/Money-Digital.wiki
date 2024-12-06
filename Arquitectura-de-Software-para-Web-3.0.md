
## 1. Introducción

El presente documento describe el diseño y desarrollo de un sistema de incentivos basado en tecnologías Web 3.0, destinado a los estudiantes del grupo 5BS de Ingeniería en Sistemas Computacionales del Instituto Tecnológico de Tlaxiaco. Este sistema tiene como objetivo principal motivar el rendimiento académico y fomentar la participación activa en actividades extracurriculares, promoviendo al mismo tiempo la interacción con la comunidad local.

### 1.1 Propósito

El propósito de este sistema es proporcionar una plataforma que premie a los estudiantes por su desempeño académico y su involucramiento en actividades, utilizando conectores digitales que puedan canjearse por beneficios tangibles. Además, se busca integrar nuevas tecnologías que optimicen la administración y distribución de incentivos, ofreciendo una solución innovadora y eficiente.

### 1.2 Alcance

El sistema abarca las siguientes funcionalidades principales:
- Autenticación segura de usuarios para garantizar el acceso autorizado.
- Emisión y validación de conectores como recompensas por cumplir actividades específicas.
- Asignación de premios a través de canales previamente configurados.
- Gestión de fuentes de ingreso para asegurar la sostenibilidad del sistema.
- Integración con la comunidad local mediante la participación estudiantil.

Este proyecto se centrará inicialmente en el grupo 5BS, con miras a escalarlo a otros grupos del instituto y a instituciones similares.

### 1.3 Audiencia

El documento está dirigido a:
- Docentes y administradores interesados en implementar el sistema en sus grupos.
- Estudiantes del grupo 5BS que serán los usuarios principales del sistema.
- Potenciales inversionistas y desarrolladores interesados en apoyar o expandir la plataforma.

### 1.4 Usuarios de la Plataforma

Los usuarios se dividen en las siguientes categorías:
- **Estudiantes**: Usuarios finales que participarán en actividades y recibirán recompensas.
- **Administradores del sistema**: Responsables de configurar y supervisar el sistema, emitiendo conectores y validando actividades.
- **Comunidad local**: Beneficiarios indirectos que interactúan con los estudiantes mediante actividades organizadas.

---

## 2. Vista General

El sistema combina los principios de diseño centrado en el usuario con tecnologías emergentes de Web 3.0 para ofrecer una experiencia dinámica y segura. Utilizando un enfoque modular, cada componente del sistema se integra para facilitar la administración y participación en actividades educativas y recreativas.

### 2.1 Descripción General y Principales Características

El sistema se compone de los siguientes módulos clave:
- **Autenticación de usuarios**: Un proceso que asegura que solo personas autorizadas tengan acceso al sistema.
- **Gestión de conectores**: Incluye la emisión, validación y seguimiento de recompensas digitales.
- **Asignación de premios**: Proporciona herramientas para que los estudiantes seleccionen y reciban beneficios basados en sus logros.
- **Gestión de fuentes de ingreso**: Un mecanismo para administrar las opciones de monetización y financiamiento del sistema.

### 2.2 Objetivos del Diseño

El diseño del sistema persigue los siguientes objetivos:
1. **Facilitar la motivación estudiantil** mediante un esquema de recompensas atractivo y justo.
2. **Optimizar la administración** de actividades y recompensas, permitiendo una fácil implementación y escalabilidad.
3. **Fortalecer la interacción con la comunidad** al promover la participación activa en actividades extracurriculares.
4. **Proveer una experiencia intuitiva** y segura para los usuarios, mediante tecnologías de última generación.

## 3. Diagrama de clases

![Diagrama de Clase](https://github.com/user-attachments/assets/f89f5fb7-f44b-4851-98bb-0390dee6fd81)

## 4. Diagrama de Secuencia

**Diagrama de secuencia: Registro de usuario**

![Diagrama de Secuencia Registro de Usuario drawio](https://github.com/user-attachments/assets/0ae2bbb5-be91-4d14-80c1-45ddbd12153a)

**Diagrama de Secuencia: Baja de Usuario**

![Diagrama de Secuencia Baja de Usuario drawio](https://github.com/user-attachments/assets/ee696175-2053-4ea6-9ca3-232ce8db3cf1)

**Diagrama de Secuencia: Modificación de Datos del Usuario**

![Diagrama de Secuencia Modificación de Datos del Usuario drawio](https://github.com/user-attachments/assets/3a37fd69-f5c6-4362-b36c-e570534b6cc4)


**Diagrama de Secuencia: Asignación de Actividades**

![Diagrama de Secuencia Asignación de actividades drawio](https://github.com/user-attachments/assets/6f57f3f8-63cb-4a86-82b0-d61747eaa55a)

**Diagrama de Secuencia: Alta de Actividades por Parte del Usuario**

![Diagrama de secuencia Alta de Actividades por Parte del Usuario drawio](https://github.com/user-attachments/assets/6efb9304-44da-46c8-bf2b-a5416598d644)


## 5. Diagrama de Componentes

![Diagrama de Componentes](https://github.com/user-attachments/assets/28b83b4f-e8f1-490c-855c-51a0bfba60d4)

---

### **6. Consideraciones Técnicas**

#### **6.1 Tecnologías:**

El sistema de recompensas para estudiantes hará uso de las siguientes tecnologías:

- **Blockchain**: Se utilizará **Ethereum** como red principal para garantizar un sistema seguro, transparente y descentralizado. Los puntos acumulados por los estudiantes y las transacciones de recompensas estarán registrados en la blockchain, asegurando su integridad y verificabilidad.

- **Contratos inteligentes**: Los contratos serán desarrollados en **Solidity**, el lenguaje nativo de Ethereum. Estos contratos manejarán la lógica principal del sistema, como la asignación de puntos, el registro de actividades y la verificación de transacciones.

- **Lenguajes de desarrollo**:
  - **Node.js**: Se empleará para construir el backend del sistema, aprovechando su capacidad de manejar operaciones asíncronas y su alto rendimiento para procesar solicitudes como el registro de usuarios, asignación de puntos y generación de actividades.
  - **Rust**: Utilizado para componentes críticos que requieran alta eficiencia, como la implementación de soluciones de escalabilidad (ej. rollups o validación de grandes volúmenes de transacciones).

- **Base de Datos**: Una base de datos relacional como **PostgreSQL** o **MySQL** para almacenar información de usuarios, actividades, recompensas y sus relaciones con los contratos inteligentes.

#### **6.2 Restricciones:**

- **Limitaciones de gas en Ethereum**: Dado que cada transacción en Ethereum tiene un costo asociado al gas, se optimizarán los contratos inteligentes para minimizar costos y se evaluará la migración parcial a soluciones de capa 2 como **Polygon**.

- **Tiempo de confirmación**: La experiencia del usuario podría verse afectada por los tiempos de validación de la blockchain. Se implementarán mecanismos de retroalimentación en tiempo real (notificaciones de confirmación) para mitigar esta limitación.

- **Escalabilidad**: Si el sistema crece a un volumen considerable de usuarios, se considerará la integración de soluciones de escalabilidad como **Polygon** o **Arbitrum**, que reducen costos y mejoran el rendimiento.

- **Cumplimiento normativo**: La gestión de datos personales de los estudiantes deberá cumplir con normativas como la **Ley Federal de Protección de Datos Personales en Posesión de los Particulares (México)** o regulaciones internacionales como el **GDPR**. Esto incluye asegurar la confidencialidad y uso adecuado de los datos almacenados.

---

### **7. Interfaces Públicas**

#### **Interfaz Web:**
Se desarrollará una aplicación web accesible desde navegadores modernos que permita a los usuarios:
- **Alumnos**:
  - Consultar sus puntos acumulados.
  - Participar en actividades registradas por docentes.
  - Canjear recompensas disponibles.
- **Docentes**:
  - Registrar actividades académicas que otorguen puntos a los alumnos.
  - Asignar puntos a los estudiantes por su participación.
- **Negocios**:
  - Registrar su catálogo de recompensas.
  - Validar las transacciones de canje realizadas por los alumnos.
  
El diseño será **intuitivo y responsive**, optimizado para dispositivos móviles y de escritorio.

#### **API Pública:**
El sistema incluirá una API que permita la integración de aplicaciones de terceros. Las funcionalidades incluirán:
- **Autenticación de usuarios**: Basada en tokens seguros para garantizar que solo los usuarios registrados puedan acceder al sistema.
- **Registro de transacciones**: Permite registrar actividades, asignar puntos y gestionar el canje de recompensas.
- **Validación de recompensas**: Proporciona a los negocios la capacidad de confirmar la autenticidad de los canjes mediante un hash único o ID de transacción registrado en la blockchain.

---

