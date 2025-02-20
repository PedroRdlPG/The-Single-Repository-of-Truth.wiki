# Wiki de la Oficina de Planeación y Desarrollo de Proyectos

Este documento reúne la información esencial para describir la **Misión**, **Visión** y **Valores** de la oficina, la **estructura del equipo**, la **descripción y alcance** del proyecto en curso para nuestro socio (AutoZone), la **necesidad a resolver** y los **objetivos SMART**. De igual forma, se presenta de manera organizada la comprensión del problema y la justificación del proyecto.

---

## 1. Análisis y Descripción del Problema

Actualmente, el equipo de AutoZone emplea **procedimientos manuales** y dispersos para ejecutar tareas repetitivas (borrar cachés, obtener datos de productos/servicios, generar facturas, etc.). Esto se traduce en:

- **Pérdida de tiempo y eficiencia**, debido a la necesidad de acceder a distintos sistemas y hacer validaciones manuales.  
- **Mayor probabilidad de error**, dado que parte del trabajo se realiza de forma repetitiva o con métodos propensos a fallos.  
- **Sobrecarga en el equipo de desarrollo y Project Manager**, quienes atienden constantemente solicitudes operativas de bajo valor agregado.

La necesidad principal es **optimizar y automatizar** estos procesos rutinarios para que el personal pueda enfocarse en tareas estratégicas.

---

## 2. Misión, Visión y Valores

### Misión
En la **Oficina de Planeación y Desarrollo**, diseñamos y ejecutamos **soluciones tecnológicas y planes de proyecto** de vanguardia que optimizan procesos, impulsan la transformación digital y fortalecen la competitividad de nuestros clientes. Nuestro enfoque combina **metodologías ágiles**, **calidad** y **seguridad**, aprovechando la innovación y el talento multidisciplinario para **crear productos escalables y sostenibles**. Todo ello, con el compromiso de brindar transparencia, ética profesional y un alto valor agregado en cada iniciativa.

### Visión (Visión 2035)
Para el año 2035, nos consolidamos como el **referente global** en la **creación e implementación de soluciones tecnológicas** que **resuelven problemas complejos** y potencian el crecimiento de empresas en diversos sectores. Somos reconocidos por nuestro **compromiso con la innovación, la excelencia técnica y la sostenibilidad**, siendo socios estratégicos que **anticipan las necesidades** del mercado y ofrecen un entorno colaborativo, ético y en constante evolución.

### Valores

1. **Innovación Colaborativa**  
   Fomentamos la creatividad, la experimentación y la co-creación con nuestros equipos y clientes. Cada proyecto representa una oportunidad de aprender y encontrar **soluciones disruptivas** que aporten un valor real.

2. **Excelencia y Calidad**  
   Buscamos la **precisión** y la mejora continua en cada etapa del desarrollo y la planeación. Aplicamos **estándares rigurosos** para garantizar **soluciones confiables**, robustas y de alto rendimiento.

3. **Responsabilidad y Transparencia**  
   Actuamos con integridad, claridad y **ética profesional**. Mantenemos comunicación abierta con todas las partes interesadas, asumiendo con compromiso cada uno de nuestros roles y decisiones.

4. **Agilidad y Adaptabilidad**  
   Adoptamos metodologías ágiles para **responder a un mercado en constante cambio**. Valoramos la flexibilidad y la rápida asimilación de nuevas tecnologías, siempre orientados a **generar valor** de forma continua.

5. **Seguridad y Sostenibilidad**  
   Protegemos la información y los recursos de nuestros clientes, cumpliendo con **normativas internacionales**. A la vez, concebimos proyectos con una visión de **impacto sostenible**, considerando el entorno social, ambiental y económico.

---

## 3. Estructura de la Oficina (Roles y Responsabilidades)

Nuestra Oficina de Planeación y Desarrollo está conformada por los siguientes roles:

- **Director/a de Proyectos**  
  - Define la estrategia global de proyectos, establece prioridades y asegura la alineación con la visión y objetivos de la oficina.

- **Project Manager (PM)**  
  - Gestiona los recursos, tiempos y costos del proyecto.  
  - Coordina las actividades diarias y facilita la comunicación entre el equipo y el cliente.

- **Team Lead de Desarrollo**  
  - Encargado/a de la arquitectura técnica y las decisiones de implementación.  
  - Lidera al equipo de desarrolladores, asigna tareas y revisa la calidad del código.

- **Desarrolladores (Frontend / Backend / Full Stack)**  
  - Implementan las funcionalidades del sistema, integraciones con GCP y trabajan de cerca con el Team Lead y el PM para cumplir los requerimientos.

- **Ingeniero/a de Calidad (QA)**  
  - Diseña, planifica y ejecuta pruebas para garantizar el cumplimiento de los requerimientos y la calidad final.  
  - Gestiona la estrategia de pruebas automatizadas y manuales.

- **Analista de Negocio / Requerimientos**  
  - Elicita y documenta las necesidades del cliente.  
  - Ayuda a traducir necesidades de negocio en requerimientos funcionales y no funcionales.

- **Especialista en Infraestructura / DevOps**  
  - Asegura la integración con los servicios de GCP, monitoreo y despliegues eficientes.  
  - Gestiona la configuración de entornos y la seguridad de la infraestructura (VPN, dominios, etc.).

Cada rol trabaja de manera **colaborativa y ágil**, siguiendo los lineamientos metodológicos y las buenas prácticas definidas por la oficina.

---

## 4. Descripción y Alcance del Proyecto

### 4.1. Socio Propietario y Necesidad a Resolver
El **socio propietario** del proyecto es **AutoZone**, una empresa enfocada en la venta y distribución de refacciones y servicios automotrices. Requiere **automatizar y centralizar** diversas tareas repetitivas (borrado de cachés, obtención de datos, generación de facturas y cotizaciones) para reducir la carga operativa y los tiempos de respuesta.

### 4.2. Alcance
El proyecto busca:

1. **Automatizar** la ejecución de tareas sencillas y recurrentes para disminuir tiempos de espera y errores manuales.  
2. **Brindar** una herramienta escalable que permita **unificar** procesos futuros adicionales (más allá de los contemplados en la primera fase).  
3. **Disminuir** la carga de trabajo innecesaria para desarrolladores y el project manager, liberando tiempo para actividades más estratégicas.  
4. **Integrar** la aplicación con Google Cloud Platform (GCP) para gestión de datos, borrado de cachés y monitoreo de servicios.  
5. **Implementar** un nivel de seguridad robusto a través de **VPN** y **dominio específico**.

---

## 5. Objetivos SMART

1. **Reducir el Tiempo de Tareas Repetitivas**  
   - **Específico:** Disminuir la ejecución de tareas CRUD y borrado de caché.  
   - **Medible:** Pasar de un promedio de 15 minutos a 5 minutos por tarea.  
   - **Alcanzable:** Centralizando las operaciones en un solo sistema con flujos automatizados.  
   - **Relevante:** Ahorra costos y tiempo, permitiendo a los equipos enfocarse en tareas de alto valor.  
   - **Tiempo:** Lograr la reducción en un plazo de 3 meses desde el primer despliegue.

2. **Mejorar la Eficiencia Operativa del Equipo**  
   - **Específico:** Unificar procesos en un panel único para generación de cotizaciones, facturas e informes.  
   - **Medible:** Alcanzar una adopción del 80% de los empleados de AutoZone durante el primer semestre de 2025.  
   - **Alcanzable:** Capacitación interna, diseño UX/UI intuitivo y asegurando que la aplicación cumpla los requisitos de negocio.  
   - **Relevante:** Impacta directamente en la satisfacción y la productividad del equipo, reduciendo la dependencia de otros sistemas.  
   - **Tiempo:** 6 meses después de la puesta en marcha oficial.

3. **Incrementar la Confiabilidad del Sistema**  
   - **Específico:** Implementar logs, auditorías y seguridad (VPN, dominio) para reducir al mínimo accesos no autorizados.  
   - **Medible:** Alcanzar menos de un 1% de intentos fallidos de acceso al mes, según los registros de auditoría.  
   - **Alcanzable:** A través de roles definidos, monitoreo constante y herramientas de GCP.  
   - **Relevante:** Asegura la protección de la información sensible y la continuidad del negocio.  
   - **Tiempo:** 4 meses tras el despliegue en producción.

---

## 6. Organización del Documento

Esta Wiki se estructura en secciones que abordan el **problema**, la **estrategia**, el **alcance** y la **responsabilidad** de cada área dentro de la oficina. La organización por apartados facilita la **comprensión** y **trazabilidad** del proyecto, además de ser un punto de referencia vivo para futuras actualizaciones y cambios.

