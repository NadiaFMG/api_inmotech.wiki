# Modelo de Calidad  
## ISO/IEC 25010 – Evaluación de la Calidad del Software

**Documento de soporte – Análisis del Modelo de Calidad:**  
[Ver documento](https://drive.google.com/file/d/1Aj1n1rbl8Tyeq9VmLmk4G3hSHDgqKBW_/view)

---

**Modelo de calidad del software** adoptado para el proyecto **InmoTech**, basado en la norma **ISO/IEC 25010**, la cual establece un marco de referencia para evaluar la calidad de productos de software desde una perspectiva técnica y de uso.

Este modelo permite identificar, medir y asegurar que el sistema cumpla con los atributos de calidad esperados durante su ciclo de vida.

## Relación con el Modelo de Calidad ISO/IEC 25010

El proceso de pruebas de **InmoTech** se encuentra alineado con el **Modelo de Calidad ISO/IEC 25010**, asegurando que las principales características de calidad del software sean evaluadas de manera sistemática:

- **Adecuación Funcional:** Validada mediante pruebas funcionales, de regresión y end-to-end.
- **Usabilidad:** Evaluada a través de pruebas de usabilidad y compatibilidad en distintos dispositivos.
- **Fiabilidad:** Verificada mediante pruebas continuas y validación de errores recurrentes.
- **Eficiencia de Rendimiento:** Evaluada mediante pruebas de carga y rendimiento con Apache JMeter.
- **Seguridad:** Validada mediante pruebas de autenticación, control de accesos y pruebas de API con Postman.

Esta relación garantiza que los resultados del proceso de pruebas contribuyan directamente al cumplimiento de los criterios de calidad definidos en el modelo ISO/IEC 25010.


---
# Modelo de Calidad – ISO/IEC 25010

## 3. Priorización de Características Clave para InmoTech

Dado que **InmoTech** gestiona **datos personales**, **comunicación sensible** y soporta **transacciones de alto valor**, se realizó una priorización de las características del modelo **ISO/IEC 25010**.  
La priorización se fundamenta en los **resultados de las pruebas de validación** y en el impacto directo sobre la confianza del usuario y la operación del sistema.

| Prioridad | Característica ISO 25010 | Justificación |
|----------|--------------------------|---------------|
| **1 (Crítica)** | **Seguridad** | Maneja credenciales, perfiles y comunicaciones sensibles. Una falla de seguridad implicaría pérdida total de confianza. Se requiere alta **confidencialidad** y **autenticidad** (ej. uso de 2FA). |
| **2 (Alta)** | **Adecuación Funcional** | La misión principal del sistema (publicación y búsqueda de inmuebles) debe operar sin errores. Fallos en la lógica del backend, evidenciados por errores **404 y 500** en pruebas con **Jest/Supertest**, confirman su prioridad inmediata. |
| **3 (Alta)** | **Usabilidad** | La interfaz debe ser intuitiva, rápida y agradable para compradores y vendedores. La facilidad de publicación y navegación es clave para la retención de usuarios. |
| **4 (Media-Alta)** | **Fiabilidad** | El sistema debe mantenerse disponible de forma continua. Errores recurrentes (**403 en módulos protegidos y 500**) detectados en pruebas automatizadas indican vulnerabilidades que requieren atención prioritaria. |
| **5 (Media)** | **Eficiencia de Rendimiento** | Impacta directamente la experiencia del usuario. Las pruebas con **Apache JMeter** evidencian la necesidad de medir y optimizar tiempos de respuesta y escalabilidad bajo carga. |
| **6 (Baja)** | **Mantenibilidad** | Necesaria para la evolución del sistema. Aunque menos urgente que seguridad y funcionalidad, una arquitectura adecuada facilita la corrección de errores detectados. |

---

## 4. Análisis de la Característica Crítica: Seguridad

La **seguridad** es el principal factor de confianza para InmoTech y se evalúa a través de las siguientes subcaracterísticas:

| Subcaracterística | Importancia | Criterio de Medición (Métrica) |
|------------------|-------------|-------------------------------|
| **Confidencialidad** | Alta | Uso obligatorio de **HTTPS**. Almacenamiento de contraseñas mediante **hashing robusto** (ej. Argon2). |
| **Integridad** | Alta | Solo usuarios con rol **Vendedor** autenticado pueden modificar sus propios listados. Registro de **logs de auditoría** ante cambios en datos sensibles. |
| **Trazabilidad (No repudio)** | Media | Registro inmutable de **IP**, **ID de usuario** y **fecha/hora** de la publicación inicial de cada inmueble. |
| **Autenticidad** | Alta | Implementación de **doble factor de autenticación (2FA)** para vendedores. Verificación obligatoria mediante pruebas con **Postman** y **Jest** sobre los endpoints de acceso. |


