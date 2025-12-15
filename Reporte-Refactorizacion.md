# Reporte de Mantenimiento: Refactorización Estructural y Corrección de Visualización

**Autor:** braco96
**Estado:** Completado
**Proyecto:** Aproximación de Ecuaciones No Lineales
**Fecha:** 2025-12-15

He realizado una intervención mayor en el repositorio con el objetivo de profesionalizar la arquitectura del código, resolver bugs de visualización en los reportes de consola y preparar el entorno para una futura integración continua (CI).

### 1. Corrección de Bug en `punto_fijo.m`
Detecté que la función `punto_fijo.m` no generaba la tabla de iteraciones en el **Ejercicio 0.4**.
* **Solución:** Reescribí la función con un sistema híbrido que detecta si existen los módulos de visualización (`utils`) o usa un fallback interno.

### 2. Reestructuración de Directorios
He reorganizado el proyecto en tres módulos lógicos:
* **`src/`:** Algoritmos nucleares (`biseccion.m`, `newton.m`, etc.).
* **`utils/`:** Herramientas de formateo (`tablaInicio.m`, etc.).
* **`tests/`:** Scripts ejecutables (`main_validator.m`, etc.).

### 3. Gestión de Dependencias
He inyectado `addpath('../src')` y `addpath('../utils')` en los scripts de prueba para garantizar su funcionamiento desde la carpeta `tests/`.

### 4. Roadmap (QA)
He creado esqueletos para tests unitarios y el archivo `TODO_TESTS.md`.

---
### Tareas Pendientes (Checklist)
- [ ] Implementar tests para Bisección
- [ ] Implementar tests para Newton
- [ ] Implementar tests para Punto Fijo
- [ ] Implementar tests para Secante
