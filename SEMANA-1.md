MINUTA 20/10

## Minuta de Reunión: Seguimiento del Proyecto



### 📌 Información General

* **Participantes:** Integrantes del equipo de desarrollo.


* **Objetivo:** Sincronizar el estado actual del backend, el diseño del frontend, la integración de bases de datos y la organización de tareas en el tablero.



---

### 🚀 Estado de Avance por Área

* **Backend:**
* Se encuentra estructurada la base del backend, incluyendo los servicios, la autorización con Gemini y los modelos de datos iniciales (`business` y `lead`).


* Los avances se están probando localmente y se suben de manera continua a la rama `dev`.


* **Pendientes de backend:** Finalizar la implementación del *scraper*, el manejo de errores, la lógica de diagnóstico y la generación de correos.




* **Frontend y Diseño:**
* Se desarrolló una maqueta preliminar en HTML (mockup del dashboard) que incluye flujos visuales, panel de conexión y opciones de exportación y filtrado.


* Las capturas y lineamientos del diseño fueron subidos al tablero bajo la tarea *"diseño UX Dashboard"*.


* Se reconoció la necesidad de migrar la estructura hacia un framework del stack sugerido (como React, Next.js o Vue) para la versión final.





---

### 🛠️ Decisiones y Acuerdos Técnicos

* **Base de Datos y Despliegue:** Se discutieron alternativas de alojamiento para la base de datos en la nube (como Oracle, TiDB Cloud, Supabase, Neon, etc.), determinando que el responsable del backend se encargará de configurarlo y desplegarlo utilizando Render para simplificar el proceso.


* **Gestión de Ramas (Git):** Se utilizará la rama `dev` como base principal para sincronizar tanto los avances del backend como los del frontend antes de pasar a producción o la rama principal (*main*).


* **Registro de Asistencia y Actividad:** Se detectó que las reuniones anteriores no se reflejaban en las estadísticas de la plataforma (figuraban en cero) debido a que no se estaban realizando a través de la herramienta correspondiente (*Spring Meet* / canales oficiales). Se acordó utilizarla correctamente a partir de este encuentro para asegurar el registro de horas y métricas del equipo.



---

### 🎯 Próximos Pasos y Tareas

* **Frontend:** Crear una nueva tarea en el tablero asignada al desarrollo del frontend, abrir una rama específica para trabajar los componentes e iniciar la adaptación con los datos del backend.


* **Backend:** Continuar con la integración de la base de datos, las pruebas de las APIs y la finalización del script del *scraper*.


* **Comunicación:** Mantener la sincronización mediante el tablero del proyecto y programar una nueva revisión para el día siguiente.