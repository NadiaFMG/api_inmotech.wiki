# Despliegue e Implantación – InmoTech

## 1. Descripción General
Esta sección documenta el proceso de **despliegue e implantación** del sistema InmoTech, incluyendo la instalación del entorno de pruebas (piloto) y el plan maestro de despliegue modular por fases.

El objetivo es garantizar una implementación controlada, verificable y alineada con las buenas prácticas de calidad de software.

---

## 2. Guía Resumida de Instalación y Configuración (Actividad 2)

### Objetivo
Realizar la instalación y configuración del **backend y frontend** de InmoTech en un entorno de pruebas, preparando el sistema para un piloto en un área pequeña.

### Requisitos Previos
- Node.js v14 o superior  
- MySQL v5.7 o superior  
- Git instalado  
- npm o yarn  
- Editor de código (VS Code recomendado)

### Pasos Generales
1. Clonar el repositorio del proyecto.
2. Crear la base de datos `inmotech_piloto`.
3. Configurar variables de entorno del backend y frontend.
4. Ejecutar scripts de inicialización (roles, permisos y datos de prueba).
5. Levantar backend (puerto 3000) y frontend (puerto 3001).
6. Verificar login, navegación y funcionalidades básicas.

### Resultado Esperado
- Backend y frontend funcionando correctamente.
- Usuarios de prueba creados.
- Integración frontend-backend validada.
- Entorno listo para el piloto.

---

## 3. Plan Maestro de Despliegue Modular

### Enfoque
El sistema InmoTech se despliega mediante una **estrategia modular y progresiva**, compuesta por 18 módulos, con una duración estimada de 3 a 4 meses.

### Características Clave
- Implementación por fases.
- Validación técnica y funcional en cada módulo.
- Control de calidad continuo.
- Capacitación progresiva de usuarios.

### Fases Principales
- **Enero 2026:** Base, autenticación, usuarios y roles (25% del sistema).
- **Febrero 2026:** Módulos core del negocio (50% del sistema).
- **Marzo 2026:** Funcionalidades avanzadas (75% del sistema).
- **Abril 2026:** QA, documentación, despliegue y monitoreo (100%).

---

## 4. Criterios de Avance Entre Fases
Para continuar a la siguiente fase se requiere:
- Despliegue exitoso del módulo.
- Pruebas funcionales y técnicas sin errores críticos.
- Integración validada con módulos anteriores.
- Documentación actualizada.
- Aprobación formal del Líder de Proyecto.

---

## 5. Seguimiento y Control
- Gestión del proyecto mediante Jira.
- Control de código con Git.
- Documentación centralizada en Wiki GitHub.
- Monitoreo y métricas de calidad por fase.

---

## 6. Enlace a Documentación Técnica

📁 **Repositorio con la guía completa de instalación y estructura del proyecto:**  
[Componentes – Backend y Frontend](https://github.com/jonathan0145/componentes)

📁 **Ruta dentro del repositorio académico:**  
`trimestre-9 / Clase / 19102025 / fase 2 / modulo 3 estrategia de implantacion`

---

## 7. Conclusión
Este despliegue garantiza una implantación controlada, escalable y alineada con estándares de calidad, permitiendo validar el sistema InmoTech antes de su paso a producción completa.
