# Reporte de Defectos y Resultados de Rendimiento

## Introducción

Esta página consolida la información relacionada con la **gestión de defectos** y la **evaluación del rendimiento** del sistema **InmoTech**, utilizando como herramientas principales **Jira Software** y **Apache JMeter**.  
Ambos elementos permiten dar trazabilidad a la calidad del software desde la detección de errores hasta el análisis de desempeño.

---

## 1. Reporte de Defectos – Jira Software

La gestión de defectos del proyecto se realiza mediante **Jira Software**, donde se registran, asignan y hacen seguimiento a las incidencias detectadas durante las pruebas.

### Funciones principales
- Registro de defectos funcionales y no funcionales.
- Asignación de responsables.
- Seguimiento del estado del defecto.
- Trazabilidad con historias de usuario y pruebas.

### Flujo básico del defecto
- Pendiente
- En curso
- Cerrado
- Reabierto

### Acceso al tablero del proyecto
[Jira Software – Proyecto InmoTech](https://inmotech-2025.atlassian.net/jira/software/projects/INM2/boards/1/backlog?selectedIssue=INM2-13)

---

## 2. Resultados de Pruebas de Rendimiento – Apache JMeter

Apache **JMeter** se utiliza para ejecutar pruebas de carga, estrés y rendimiento sobre la aplicación, con el fin de evaluar su comportamiento bajo diferentes condiciones.

### Aspectos evaluados
- Tiempo de respuesta del sistema.
- Tasa de errores.
- Concurrencia de usuarios.
- Estabilidad bajo carga.

### Evidencia de resultados
Los resultados de las pruebas se generan en formato **HTML**, permitiendo visualizar métricas y gráficos de rendimiento.

**Reporte HTML de JMeter (ejecución local):**  
`login_html/index.html`

*(Archivo generado automáticamente por JMeter tras la ejecución de las pruebas)*
<img width="1088" height="587" alt="image" src="https://github.com/user-attachments/assets/74af9211-81a2-401a-8e0c-34a9698e4960" />


---

## 3. Relación entre Jira y JMeter

- Los **errores detectados en JMeter** (timeouts, fallos de respuesta, errores 500, degradación del rendimiento) se registran como **defectos en Jira**.
- Cada defecto puede incluir:
  - Evidencia del reporte HTML de JMeter.
  - Métricas de rendimiento asociadas.
  - Impacto en la calidad del sistema.
- Esta integración permite:
  - Trazabilidad entre pruebas de rendimiento y defectos.
  - Soporte para decisiones de optimización y certificación.

---

## 4. Uso dentro del Proceso de Calidad

La información registrada en **Jira Software** y los resultados obtenidos con **JMeter** forman parte de:

- El proceso de pruebas del proyecto.
- La evaluación de la **Eficiencia de Rendimiento** y **Fiabilidad** según **ISO/IEC 25010**.
- Los informes de pruebas y certificación de funcionalidades.
