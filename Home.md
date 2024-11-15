# 🌍 Bienvenido al Wiki de CarbonXpert

CarbonXpert es una plataforma diseñada para medir y reducir la huella de carbono en comunidades residenciales mediante el monitoreo en tiempo real del consumo de recursos, alertas personalizadas y recomendaciones prácticas.

## 📚 Índice del Wiki
1. [Introducción](./Introducción.md)
2. [Objetivos del Proyecto](./Objetivos-del-Proyecto.md)
3. [Guía de Usuario](./Guía-de-Usuario.md)
   - [Registro y Configuración](./Guía-de-Usuario.md#registro-y-configuración)
   - [Visualización de Consumo](./Guía-de-Usuario.md#visualización-de-consumo)
   - [Alertas y Recomendaciones](./Guía-de-Usuario.md#alertas-y-recomendaciones)
4. [Arquitectura del Proyecto](./Arquitectura-del-Proyecto.md)
   - [Tecnologías Usadas](./Arquitectura-del-Proyecto.md#tecnologías-usadas)
   - [Diagrama de Arquitectura](./Arquitectura-del-Proyecto.md#diagrama-de-arquitectura)
5. [Guía para Contribuidores](./Guía-para-Contribuidores.md)
6. [Preguntas Frecuentes](./Preguntas-Frecuentes.md)
7. [Licencia](./Licencia.md)

---

## 📖 Introducción
CarbonXpert es una solución tecnológica avanzada que tiene como objetivo ayudar a comunidades residenciales a reducir su huella de carbono. Proporciona herramientas como monitoreo en tiempo real, alertas de consumo y recomendaciones personalizadas para fomentar prácticas sostenibles.

Para más detalles, visita la página dedicada: [Introducción](./Introducción.md).

---

## 🎯 Objetivos del Proyecto
- Facilitar el monitoreo en tiempo real del consumo de recursos.
- Reducir la huella de carbono mediante recomendaciones personalizadas.
- Incentivar el consumo responsable con recompensas sostenibles.
- Promover comunidades conscientes del impacto ambiental.

---

## 🛠️ Guía de Usuario

### **Registro y Configuración**
1. Crea tu cuenta en el sitio web.
2. Completa el formulario con tus datos personales.
3. Configura tu perfil añadiendo información sobre tu vivienda y hábitos de consumo.

### **Visualización de Consumo**
1. Consulta gráficos diarios, semanales y mensuales.
2. Filtra los datos por tipo de recurso (electricidad, agua, gas).

### **Alertas y Recomendaciones**
- Recibe notificaciones sobre consumo excesivo.
- Implementa recomendaciones personalizadas para reducir tu impacto ambiental.

Para más detalles, consulta: [Guía de Usuario](./Guía-de-Usuario.md).

---
## 🏗️ Arquitectura del Proyecto

### **Tecnologías Usadas**
CarbonXpert utiliza una arquitectura moderna y escalable basada en las siguientes tecnologías:
- **Frontend:** React.js  
- **Backend:** Node.js  
- **Base de datos:** PostgreSQL  
- **Infraestructura:** Docker y AWS  

### **Diagrama de Arquitectura**
El sistema está diseñado para ser eficiente y modular. A continuación se describe su estructura:

### **Diagrama de Arquitectura**
El diseño modular de CarbonXpert se organiza en los siguientes componentes principales:

```plaintext
+------------------------------------------------+
|                   Usuario                      |
+------------------------------------------------+
                |                       |
                v                       v
+---------------------------+    +---------------------------+
|       Frontend            |    |  Infraestructura          |
| (React.js: UI/UX, Gráficos)|    |   (Docker, AWS)           |
+---------------------------+    +---------------------------+
                |
                v
+------------------------------------------------+
|       API y Lógica de Negocio (Node.js)        |
+------------------------------------------------+
                |
                v
+------------------------------------------------+
|          Base de Datos (PostgreSQL)            |
| (Consumo, Configuración, Métricas)             |
+------------------------------------------------+
```

### **Descripción del Flujo de la Arquitectura**

1. **Usuario:**  
   Los usuarios interactúan con CarbonXpert a través de una interfaz intuitiva desarrollada en **React.js**, donde pueden visualizar métricas, recibir alertas y personalizar configuraciones de consumo.

2. **Frontend (React.js):**  
   El frontend captura los datos ingresados por el usuario y los presenta de manera visual mediante gráficos interactivos. Estos datos se envían al backend a través de solicitudes HTTP.

3. **API Backend (Node.js):**  
   El backend maneja la lógica del negocio, valida los datos provenientes del frontend y gestiona la comunicación con la base de datos. Además, procesa cálculos para generar métricas y recomendaciones personalizadas.

4. **Base de Datos (PostgreSQL):**  
   La base de datos almacena información estructurada, como los registros de consumo diario, configuraciones de usuario, alertas generadas y métricas históricas. También permite consultas rápidas para mantener una experiencia de usuario fluida.

5. **Infraestructura (Docker y AWS):**  
   La infraestructura está diseñada para ser escalable y de alto rendimiento. **Docker** se utiliza para empaquetar y desplegar los componentes del sistema en contenedores, mientras que **AWS** garantiza la disponibilidad, seguridad y capacidad de manejar cargas variables.

Este flujo asegura una interacción eficiente entre los componentes, optimizando el rendimiento y brindando una experiencia de usuario robusta y escalable.

## 🤝 Guía para Contribuidores

¡Gracias por tu interés en contribuir a CarbonXpert! Tu ayuda es fundamental para mejorar este proyecto. Aquí tienes una guía paso a paso para contribuir:

---

### **Cómo Contribuir**
1. **Haz un fork del repositorio:**
   - Ve al repositorio principal en GitHub y haz clic en el botón `Fork`. Esto creará una copia del proyecto en tu cuenta.

2. **Clona el repositorio a tu máquina local:**
   - Usa el siguiente comando para clonar tu fork:
     ```bash
     git clone https://github.com/tu-usuario/tu-repositorio.git
     ```

3. **Crea una rama para tu contribución:**
   - Antes de realizar cualquier cambio, crea una nueva rama para mantener organizados los cambios.
     ```bash
     git checkout -b feature/nueva-funcionalidad
     ```

4. **Realiza los cambios:**
   - Haz las modificaciones necesarias en el código.
   - Sigue las buenas prácticas de codificación y asegúrate de documentar las nuevas funcionalidades.

5. **Haz commit de los cambios:**
   - Después de completar los cambios, guarda tus actualizaciones con un mensaje descriptivo.
     ```bash
     git add .
     git commit -m "Añade nueva funcionalidad de alertas de consumo"
     ```

6. **Haz push de tu rama al repositorio remoto:**
   - Sube tu rama con los cambios a tu fork:
     ```bash
     git push origin feature/nueva-funcionalidad
     ```

7. **Abre un Pull Request:**
   - Ve a la página de tu fork en GitHub.
   - Haz clic en el botón `Compare & Pull Request`.
   - Escribe un resumen claro y detallado de tus cambios.
   - Envíalo para revisión.

---

### **Normas para Contribuir**
- **Código limpio:** Asegúrate de que el código sea legible, modular y siga las mejores prácticas de programación.
- **Pruebas:** Si añades una nueva funcionalidad, incluye pruebas que validen su correcto funcionamiento.
- **Documentación:** Documenta claramente los cambios realizados y añade instrucciones si es necesario.
- **Respeto:** Sé amable y respetuoso al colaborar con otros contribuidores y al recibir retroalimentación.

---

### **Áreas en las que puedes contribuir**
- **Desarrollo:** Mejorar funcionalidades existentes o agregar nuevas características.
- **Corrección de errores:** Ayuda a identificar y resolver problemas en el código.
- **Documentación:** Actualiza y mejora la documentación del proyecto.
- **Pruebas:** Crea casos de prueba adicionales para garantizar la calidad del código.

---

### **Contacto**
Si tienes dudas o necesitas ayuda durante el proceso, no dudes en contactar con el equipo del proyecto.  
Correo electrónico: [mrobern@mit.edu](mailto:mrodriguez.angel@fuac.edu.co)

---

## ❓ Preguntas Frecuentes (FAQ)

Aquí encontrarás respuestas a las preguntas más comunes sobre CarbonXpert.

---

### **1. ¿Qué es CarbonXpert?**
CarbonXpert es una plataforma web diseñada para ayudar a las comunidades residenciales a monitorear y reducir su huella de carbono mediante herramientas avanzadas como el monitoreo en tiempo real, alertas de consumo y recomendaciones personalizadas.

---

### **2. ¿Es CarbonXpert gratuito?**
Sí, CarbonXpert es gratuito para todos los usuarios básicos. En el futuro, planeamos ofrecer funciones premium con características avanzadas.

---

### **3. ¿Cómo calcula CarbonXpert la huella de carbono?**
CarbonXpert utiliza factores de conversión basados en estándares internacionales para transformar el consumo de electricidad, agua y gas en emisiones equivalentes de dióxido de carbono (CO₂e).

---

### **4. ¿Dónde se puede usar CarbonXpert?**
Actualmente, CarbonXpert está diseñado para comunidades residenciales en Colombia. Sin embargo, planeamos expandirnos a nivel internacional en el futuro.

---

### **5. ¿Qué tipo de datos recopila CarbonXpert?**
CarbonXpert recopila información sobre:
- Consumo de electricidad, agua y gas.
- Configuraciones de usuario como tipo de vivienda y hábitos de consumo.

Toda la información es tratada con estrictas políticas de privacidad y seguridad.

---

### **6. ¿Cómo puedo personalizar mis alertas de consumo?**
Puedes personalizar tus alertas desde la configuración de tu perfil en la plataforma. Allí puedes establecer límites de consumo para recibir notificaciones cuando los excedas.

---

### **7. ¿Qué sucede si no entiendo una recomendación?**
Cada recomendación incluye una breve explicación sobre cómo implementarla. Si tienes dudas, puedes contactar al soporte técnico para recibir ayuda personalizada.

---

### **8. ¿Cómo puedo empezar a usar CarbonXpert?**
1. Regístrate en la plataforma con tu correo electrónico.
2. Configura tu perfil indicando el tipo de vivienda, electrodomésticos y hábitos de consumo.
3. Monitorea tu consumo y sigue las recomendaciones para reducir tu impacto ambiental.

---

### **9. ¿Puedo integrar CarbonXpert con dispositivos inteligentes?**
Por ahora, CarbonXpert no ofrece integración directa con dispositivos inteligentes, pero estamos trabajando para incluir esta funcionalidad en futuras actualizaciones.

---

### **10. ¿Cómo puedo contribuir al proyecto?**
Puedes contribuir al proyecto siguiendo las instrucciones de nuestra [Guía para Contribuidores](./Guía-para-Contribuidores.md). Estamos abiertos a desarrolladores, diseñadores y expertos en sostenibilidad.

---

## 🛡️ Licencia de CarbonXpert

Copyright (c) [Año] [Miguel Ángel Rodríguez & Natalia Ramirez]

CarbonXpert es un proyecto de código abierto, pero su uso está regulado bajo los siguientes términos:

---

### **Permisos**
- ✅ Puedes estudiar, usar y modificar este software siempre que:
  - **No distribuyas el código fuente o el software modificado sin autorización explícita del autor.**
  - **No uses este software para fines comerciales sin un acuerdo por escrito.**

---

### **Condiciones**
1. **Reconocimiento:**  
   Debes atribuir claramente la autoría del proyecto a **Miguel Ángel Rodríguez & Natalia Ramirez** en cualquier uso del software, ya sea modificado o en su forma original.

2. **Distribución de Código Modificado:**  
   Si decides modificar el código, solo puedes distribuirlo si:
   - Mantienes esta misma licencia.
   - Obtienes autorización explícita por escrito del autor.

3. **Uso Comercial:**  
   Queda estrictamente prohibido el uso comercial de este software sin un acuerdo explícito con el autor.

4. **Sin Garantías:**  
   Este software se proporciona "tal cual", sin garantías de ningún tipo. El autor no se hace responsable de cualquier daño, pérdida o problema que pueda surgir de su uso.

---

### **Texto Legal Completo**

```text
Copyright (c) [2024] [Miguel Ángel Rodríguez & Natalia Ramirez]

Este programa es software libre: puedes redistribuirlo y/o modificarlo bajo los términos de la Licencia Pública General de GNU publicada por la Free Software Foundation, ya sea la versión 3 de la Licencia o (a tu elección) cualquier versión posterior.

Este programa se distribuye con la esperanza de que sea útil, pero SIN NINGUNA GARANTÍA; ni siquiera la garantía implícita de COMERCIABILIDAD o ADECUACIÓN PARA UN PROPÓSITO PARTICULAR. Consulta la Licencia Pública General de GNU para obtener más detalles.

Deberías haber recibido una copia de la Licencia Pública General de GNU junto con este programa. Si no, visita <https://www.gnu.org/licenses/>.

---

### **Explicación:**
1. **GPL o AGPL:** Asegura que cualquiera que use tu software mantenga la misma licencia y proteja tus derechos de autor.
2. **Restricción comercial:** Puedes incluir una cláusula que limite el uso comercial, obligando a obtener autorización explícita.
3. **Atribución:** Siempre se debe reconocer tu trabajo.

Este enfoque protege tu propiedad intelectual mientras mantienes el espíritu de un proyecto open-source. ¿Te gustaría adaptarlo aún más? 😊


