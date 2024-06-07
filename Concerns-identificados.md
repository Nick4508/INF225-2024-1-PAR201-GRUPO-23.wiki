## Concern 1 - Capacidad y Programación de Citas

Descripción: La necesidad de programar citas considerando el tiempo de calibración de los equipos 
y el horario de colación limita la cantidad de citas disponibles.

Atributo de Calidad Impactado: Capacidad y Eficiencia.

Decisión de Arquitectura: Desarrollar un sistema de programación de citas que tenga en cuenta 
los tiempos de calibración y colación, así como la capacidad del equipo y la disponibilidad del 
personal.

Como se aborda: Se implementó la disponibilidad de horas según los tiempos de las maquinas con las cuales se trabajan, y los tiempos de colación, en caso que los tiempos cambien a los definido inicialmente, no funcionará correctamente.

### Trade offs Concern 1
Flexibilidad v/s Simplicidad
- Podemos implementar un sistema flexible, para ajustar las citas dinámicamente según una necesidad en particular (tiempos de los equipos, tiempos colación, disponibilidad de personal) pero es posible que aumente la complejidad del sistema. 

- Un sistema más simple puede ser más fácil de implementar y mantener pero no seria capaz de ajustarse a los cambios del día a día.

### Riesgos Concern 1
- El que no sea flexible puede llevar problemas al momento de programar citas, generando insatisfacción en los clientes y problemas de organización.

## Concern 2 - Integridad y Seguridad de los Datos

Descripción: La seguridad de la información médica y de los datos personales de los pacientes es 
crítica.

Atributo de Calidad Impactado: Seguridad.

Decisión de Arquitectura: Implementar robustas medidas de seguridad y cumplimiento normativo, 
tales como, controles de acceso estrictos y auditorías regulares.

Como se aborda: Implementamos el uso de una base de datos la cual encripta las contraseñas, en el caso de ser necesario más seguridad, habría que implementar otros métodos de proteccion de datos.

### Trade offs Concern 2
Costo v/s Seguridad
- Un alto nivel de seguridad puede ser costoso de implementar y necesitaría una gran inversión.

- Reducir costos implica comprometer aspectos con respecto a la seguridad.

### Riesgos Concern 2
- Los problemas de seguridad podrían causar la pérdida de clientes debido a la falta de confianza en los datos o a problemas legales.

## Concern 3 - Escalabilidad para Crecimiento Futuro

Descripción: La capacidad del sistema para manejar un aumento en la cantidad de pacientes y 
servicios en el futuro.

Atributo de Calidad Impactado: Escalabilidad.

Decisión de Arquitectura: Diseñar una arquitectura escalable que permita añadir más recursos 
(servidores, almacenamiento) sin afectar el rendimiento del sistema, utilizando tecnologías de microservicios.

Como se aborda: Se utilizó un framework de gran capacidad y escalable en un futuro.

### Trade offs Concern 3
Escalabilidad v/s Complejidad inicial 
- Un sistema altamente escalable desde el comienzo puede ser complejo y costoso.

- Un diseño más simple y menos escalable puede ser más fácil y rápido de implementar, pero no seria capaz de soportar el crecimiento en un futuro.

### Riesgos Concern 3
- Un sistema que no sea escalable podría tener problemas de rendimiento al momento que la demanda aumente.