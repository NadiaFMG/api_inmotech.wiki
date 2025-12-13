# Migración de Datos

## Plan de Migración – Inmotech

- **Sistema origen:** MySQL 8.0  
- **Sistema destino:** MongoDB Atlas (NoSQL)  
- **Versión:** 1.0  
- **Go-Live:** 30/10/2025 (08:00 a.m. – 04:00 p.m.)

---

## Resumen

Migración tipo **Big Bang** desde un modelo relacional a uno **NoSQL orientado a documentos**, con el objetivo de mejorar escalabilidad, rendimiento y evolución del sistema.

- **Datos migrados:** usuarios, inmuebles, municipios, catálogos y multimedia  
- **Datos excluidos:** registros inactivos (>3 años)  
- **Herramientas:** ETL en Node.js + JSON  
- **Validación:** equipo QA  

📁 **Documentación:**  
https://drive.google.com/drive/folders/13Zj5EhwUnh6FIsRWw9wWScEwFCG20Yfp?usp=drive_link

---

## Relación con ISO/IEC 25010

### Portabilidad
- Uso de MongoDB Atlas (multi-cloud)
- Formato estándar JSON
- Menor dependencia del esquema relacional

### Fiabilidad
- Ventana de mantenimiento planificada
- Logs y validación post-migración
- Exclusión de datos obsoletos

### Mantenibilidad
- Modelo desnormalizado
- Scripts ETL reutilizables
- Menor acoplamiento entre datos

---

## Conclusión

La migración fortalece **Portabilidad, Fiabilidad y Mantenibilidad**, conforme a **ISO/IEC 25010**.

