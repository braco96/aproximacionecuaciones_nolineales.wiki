# Reporte de Mantenimiento: Refactorización Estructural y Corrección de Visualización

**Autor:** braco96
**Estado:** Completado
**Proyecto:** Aproximación de Ecuaciones No Lineales
**Fecha:** 2025-12-15

He realizado una intervención mayor en el repositorio con el objetivo de profesionalizar la arquitectura del código, resolver bugs de visualización en los reportes de consola y preparar el entorno para una futura integración continua (CI) mediante tests unitarios. 

A continuación, detallo los cambios aplicados:

### 1. Corrección de Bug en `punto_fijo.m`
Detecté que la función `punto_fijo.m` no estaba generando la tabla de iteraciones en el **Ejercicio 0.4** del script principal. El fallo se debía a una inconsistencia en la detección de las dependencias externas (`tablaInicio` y `tablaFila`).

* **Solución implementada:** He reescrito la función `punto_fijo` dotándola de un sistema híbrido/robusto.
    * Ahora detecta automáticamente si existen los módulos de visualización (`utils`). Si existen, los utiliza para mantener la coherencia estética con Newton y Secante.
    * Si no los encuentra, dispone de un sistema *fallback* (respaldo) interno que imprime la tabla directamente en consola usando `fprintf`, asegurando que el usuario nunca se quede sin ver los datos de convergencia.

### 2. Reestructuración de Directorios (Refactorización)
El directorio `codigo/` contenía una mezcla de algoritmos, utilidades y scripts de ejecución. Para mejorar la mantenibilidad y seguir buenas prácticas de ingeniería de software, he reorganizado el proyecto en tres módulos lógicos:

* **`src/` (Source):** Aquí he aislado la lógica matemática pura. Contiene los algoritmos nucleares: `biseccion.m`, `newton.m`, `punto_fijo.m`, `secante.m` y `falsa_posicion.m`.
* **`utils/` (Utilities):** He movido aquí las herramientas auxiliares de formateo y visualización: `tablaInicio.m`, `tablaFila.m` y `tabla_resultados.m`. Esto desacopla la lógica matemática de la presentación.
* **`tests/` (Testing):** He migrado los scripts ejecutables `main_validator.m` y `practica_actividad2.m` a esta carpeta.

### 3. Gestión de Dependencias y Rutas
Debido al movimiento de archivos, he tenido que parchear los scripts de ejecución situados en `tests/`.

* He inyectado dinámicamente las instrucciones `addpath('../src')` y `addpath('../utils')` al inicio de `main_validator.m` y `practica_actividad2.m`.
* Esto garantiza que los scripts puedan localizar las funciones matemáticas y las utilidades de tabla independientemente de desde dónde se ejecute el entorno de MATLAB.

### 4. Hoja de Ruta (Next Steps)
He preparado los archivos base en la carpeta `tests/` para comenzar la implementación de pruebas unitarias. Las tareas específicas han sido registradas como **Issues** independientes en este repositorio para su seguimiento.
