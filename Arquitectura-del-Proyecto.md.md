# 🌍 Arquitectura de CarbonXpert

CarbonXpert está diseñado con una arquitectura moderna y escalable que asegura una experiencia de usuario eficiente y un mantenimiento sencillo. A continuación, se describen los componentes principales y su interacción.

---

## 🛠️ **Componentes de la Arquitectura**

### 1. **Frontend (React.js)**
El **Frontend** es la interfaz de usuario de CarbonXpert y tiene las siguientes funciones:
- Capturar datos proporcionados por los usuarios.
- Visualizar información mediante gráficos interactivos y paneles de control.
- Enviar solicitudes HTTP al backend para procesar o recuperar datos.
  
**Características:**
- Desarrollado con **React.js** para asegurar una experiencia rápida y fluida.
- Compatible con dispositivos móviles y navegadores modernos.
- Maneja notificaciones en tiempo real para alertar a los usuarios sobre consumo excesivo.

---

### 2. **Backend (Node.js)**
El **Backend** actúa como el núcleo lógico del sistema y realiza las siguientes tareas:
- Procesar y validar las solicitudes del frontend.
- Gestionar la lógica del negocio, como cálculos de huella de carbono y generación de recomendaciones.
- Conectar y consultar la base de datos PostgreSQL para almacenar o recuperar información.

**Características:**
- Desarrollado con **Node.js** para manejar grandes volúmenes de solicitudes concurrentes.
- Implementa un sistema de API REST para comunicación con el frontend.
- Incluye medidas de seguridad, como autenticación y autorización.

---

### 3. **Base de Datos (PostgreSQL)**
La base de datos almacena toda la información estructurada relacionada con los usuarios y su consumo de recursos. Esto incluye:
- Datos de consumo diario de electricidad, agua y gas.
- Configuraciones personalizadas de usuario.
- Alertas generadas y métricas históricas.

**Características:**
- Base de datos relacional optimizada para consultas rápidas.
- Almacena datos de forma segura y con backups regulares.
- Escalable para manejar grandes volúmenes de datos.

---

### 4. **Infraestructura (Docker y AWS)**
La infraestructura de CarbonXpert está diseñada para garantizar escalabilidad, disponibilidad y rendimiento óptimo.

**Docker:**
- Permite la contenedorización de todos los componentes del sistema (frontend, backend, base de datos).
- Facilita la replicación y el despliegue en diferentes entornos.

**AWS (Amazon Web Services):**
- Proporciona servidores virtuales para alojar los contenedores Docker.
- Asegura alta disponibilidad mediante balanceadores de carga y copias redundantes.
- Escala automáticamente según la demanda de usuarios.

---

## 🔄 **Flujo de Datos**

1. **Interacción del Usuario:**
   - El usuario ingresa datos o consulta información a través de la interfaz de React.js.
   
2. **Comunicación con el Backend:**
   - El frontend envía solicitudes al backend a través de API REST.
   - El backend valida los datos, procesa la solicitud y ejecuta cálculos necesarios.

3. **Consulta o Almacenamiento en la Base de Datos:**
   - El backend interactúa con PostgreSQL para recuperar datos o almacenar información nueva.

4. **Devolución de Datos al Usuario:**
   - El backend envía la respuesta al frontend, que la presenta al usuario en forma de gráficos o notificaciones.

---

## 📈 **Diagrama Simplificado**

```plaintext
+------------------------+
|        Usuario         |
+------------------------+
            |
            v
+------------------------+
|       Frontend         |
|   (React.js: UI/UX)    |
+------------------------+
            |
            v
+------------------------+
|       Backend          |
| (Node.js: Lógica/API)  |
+------------------------+
            |
            v
+------------------------+
|    Base de Datos       |
|   (PostgreSQL)         |
+------------------------+
            |
            v
+------------------------+
|   Infraestructura      |
| (Docker / AWS)         |
+------------------------+
