# Analisis de requisitos

## Proyecto Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF01 | La solución permitirá almacenar de forma centralizada los datos corporativos existentes, que actualmente ocupan aproximadamente 2 TB. | Must |
| RF02 | La solución permitirá crear y gestionar cuentas para los 20 empleados, organizados en los tres departamentos de la empresa. | Must |
| RF03 | La solución permitirá asignar permisos por departamento y rol, restringiendo la documentación administrativa y confidencial al personal autorizado. | Must |
| RF04 | La solución realizará copias de seguridad automáticas y diarias de todos los datos críticos. | Must |
| RF05 | La solución permitirá a los empleados autorizados acceder remotamente de forma segura a los recursos internos. | Must |
| RF06 | La solución supervisará el estado de los servicios y generará alertas ante fallos o incidencias. | Should |
| RF07 | La documentación del proyecto incluirá procedimientos y guías para operar la infraestructura propuesta. | Should |


## 2. Requisitos no funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF01 | El almacenamiento deberá disponer de capacidad útil suficiente para los aproximadamente 2 TB de información corporativa actual. El espacio adicional para crecimiento queda pendiente de confirmar. | Must |
| RNF02 | La solución deberá permitir gestionar a los 20 empleados y los tres departamentos existentes. | Must |
| RNF03 | El acceso remoto y el acceso a la información deberán estar protegidos frente a accesos no autorizados. El nivel y los mecanismos concretos de seguridad quedan pendientes de confirmar. | Must |
| RNF04 | La solución deberá poder ampliarse si aumenta el número de empleados o el volumen de información, sin requerir el rediseño completo de la infraestructura. | Should |

## 3. Justificación de prioridades

- **RF01 – Must:** centralizar los datos es uno de los objetivos principales del proyecto.
- **RF04 – Must:** las copias actuales son manuales e irregulares, lo que supone un riesgo de pérdida de información.
- **RF06 – Should:** la monitorización es importante para detectar fallos, pero la prioridad principal es asegurar el almacenamiento, los permisos y las copias.

## 4. Restricciones del proyecto

| ID | Restricción | Implicaciones |
| --- | --- | --- |
| R01 | Presupuesto máximo de 8.000 euros. | Limita la adquisición de equipamiento y licencias; será necesario priorizar los gastos y aprovechar los recursos existentes. |
| R02 | Plazo máximo de seis semanas. | Exige planificar y secuenciar las tareas para completar el proyecto dentro del plazo. |
| R03 | Reutilización de los equipos existentes: un servidor de cinco años y un NAS de 4 TB. | Será necesario evaluar si el hardware actual puede soportar la solución propuesta, lo que puede limitar las opciones de diseño. |
| R04 | Conservación íntegra de los datos y mínima interrupción de la actividad. | La migración deberá planificarse cuidadosamente, posiblemente por fases o fuera del horario laboral, para evitar pérdidas de información y cortes prolongados. |
| R05 | La solución debe permitir el crecimiento futuro de la empresa. | El diseño deberá contemplar la ampliación de usuarios y datos para evitar una infraestructura que quede limitada rápidamente. |
| R06 | La empresa no dispone de un departamento informático propio. | La solución deberá ser fácil de mantener y contar con documentación clara para facilitar su gestión posterior. |

## 5. Criterios de aceptación

| Requisito | Criterio de aceptación |
| --- | --- |
| **RF01** | Comparar un inventario de los datos que se deben migrar con el contenido del almacenamiento centralizado y comprobar que se han transferido los datos acordados sin errores.|
| **RF03** | Probar cuentas de distintos departamentos y roles. Confirmar que cada una puede acceder a los recursos autorizados y que las cuentas sin permiso no pueden abrir la documentación administrativa restringida.|
| **RF04** | Comprobar que se ejecuta una copia automática diaria y realizar una restauración de prueba de un archivo para verificar que se recupera correctamente.|

## 6. Información pendiente de confirmar

1. ¿Cuánto tiempo deben conservarse las copias de seguridad y qué pérdida máxima de datos sería aceptable ante un fallo?
2. ¿Cuánto tiempo máximo puede estar interrumpido el acceso a los servicios antes de afectar al negocio?
3. ¿Qué carpetas y tipos de documentos deben ser accesibles para cada departamento o rol?
4. ¿Cuántos empleados o cuántos terabytes de datos se prevé tener dentro de los próximos años?
5. ¿Qué condiciones de seguridad debe cumplir el acceso remoto y qué empleados necesitarán utilizarlo?