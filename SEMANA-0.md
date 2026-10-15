MINUTA 15/10


### **1. Estado actual del proyecto y equipo**

* **Participantes:** Dos integrantes principales coordinando el desarrollo (Backend/Scraping y Frontend/UX).
* **Falta de roles:** No cuentan con diseñadores UX/UI asignados en el grupo, por lo que deberán resolver la interfaz por cuenta propia (apoyándose en IA o plantillas).
* **Dinámica del equipo:** Es común la alta tasa de abandono en estas simulaciones; por ello, avanzarán de manera práctica dividiéndose las tareas principales para asegurar un **MVP (Producto Mínimo Viable)** funcional.

---

### **2. Definición del Stack Tecnológico**

* **Backend & Scraping:**
* Java con **Spring Boot**.
* **Python** para el desarrollo del script de Web Scraping.


* **Base de Datos:**
* **PostgreSQL**.


* **Frontend:**
* **React** / **Next.js** o Vite (interfaz de tipo dashboard / tabla de filtrado).


* **Despliegue (Deploy):**
* **Render** (conectado directamente con el repositorio de **GitHub** mediante ramas y control de versiones).



---

### **3. Arquitectura y Funcionalidades del MVP**

* **Módulo de Scraping (Python):**
* Extracción de comercios por ciudad y rubro (ej. Google Places / fuentes de datos).
* Aplicación de reglas de negocio: filtrado por calificación (rating menor a 3.5) y volumen de reseñas (más de 10).
* Consideraciones técnicas evaluadas: manejo de límites de peticiones (*rate limiting*), posibles bloqueos por CAPTCHAs y uso de IP/proxies o Playwright si fuese necesario.


* **Módulo de Análisis e IA:**
* Clasificación de problemas detectados en las reseñas mediante IA para calcular un *scoring* de riesgo de los clientes potenciales.
* Generación automatizada de borradores de correos en frío personalizados basados en las quejas detectadas.


* **Dashboard (Frontend):**
* Una pantalla principal tipo tabla (estilo Excel) con filtros avanzados por calificación y problemas detectados.
* Opción para visualizar el detalle del comercio y un panel lateral/emergente para disparar el correo generado por la IA.



---

### **4. Próximos Pasos y Acuerdos**

* **Backend:** Estructurar la base de datos PostgreSQL, configurar el proyecto en Spring Boot y avanzar con la lógica inicial del scraper en Python.
* **Frontend / Diseño:** Diseñar una interfaz limpia y directa (enfocada en el dashboard y la tabla de leads) utilizando herramientas de IA para acelerar el proceso.
* **Organización:**
* Continuarán trabajando de forma independiente durante los próximos días y se reencontrarán formalmente para la **Sprint Planning** del lunes.
* El uso de tableros (tipo Kanban: *To Do, In Progress, Review, Done*) se mantendrá liviano o según lo requiera la plataforma.