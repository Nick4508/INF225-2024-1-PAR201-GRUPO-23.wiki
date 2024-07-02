![WhatsApp Image 2024-06-30 at 17 48 38](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/5d4bb847-a1bb-43f6-b628-d5e66e843370)
![WhatsApp Image 2024-06-30 at 17 48 15](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/3f1cfeb6-a166-4c16-9e79-83374286d6e8)
![WhatsApp Image 2024-06-30 at 17 48 25](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/6f981af2-88c0-431a-abfa-b3030273a9d6)


1. **Número de Muestras**: 210
   - Esto indica que se han registrado 210 muestras en la prueba actual.

2. **Desviación**: 1322 ms
   - La desviación estándar es de 1322 ms, lo que sugiere una variabilidad considerable en los tiempos de respuesta. Esto implica que hay fluctuaciones notables en la latencia.

3. **Rendimiento**: 137.999 peticiones por minuto
   - Este valor muestra la capacidad del sistema para manejar peticiones por minuto. El rendimiento parece adecuado, pero depende del contexto y los objetivos específicos de la prueba.

4. **Media**: 602 ms
   - La media de los tiempos de respuesta es de 602 ms, indicando el tiempo promedio que toma el sistema para responder a las peticiones.

5. **Mediana**: 49 ms
   - La mediana de los tiempos de respuesta es de 49 ms, lo que significa que la mitad de las peticiones fueron respondidas en menos de 49 ms. La diferencia significativa entre la mediana y la media sugiere la presencia de algunos tiempos de respuesta muy altos que elevan la media.

### Observaciones Visuales

- **Puntos Amarillos**: Representan los datos crudos de las muestras de tiempo de respuesta.
- **Línea Verde**: Posiblemente representa el rendimiento, mostrando cómo varía a lo largo del tiempo.
- **Línea Púrpura**: Probablemente muestra la mediana de los tiempos de respuesta.
- **Línea Roja**: Representa la desviación estándar, indicando la variabilidad de los tiempos de respuesta.

### Conclusión

El gráfico muestra que el sistema tiene una variabilidad considerable en los tiempos de respuesta, con una desviación estándar de 1322 ms. La media de 602 ms sugiere que, aunque la mayoría de las respuestas son rápidas (mediana de 49 ms), hay algunas respuestas significativamente más lentas que elevan el tiempo promedio. El rendimiento de 137.999 peticiones por minuto indica que el sistema puede manejar una cantidad moderada de carga, pero la variabilidad en los tiempos de respuesta podría ser un área de mejora, aun así tenemos un rendimiento de 2.3/sec.

**Medidas para contrarrestar los problemas**:

1. **Mitigar la Variabilidad**: Identificar y resolver las causas de los tiempos de respuesta más lentos para reducir la desviación estándar y hacer que los tiempos de respuesta sean más consistentes.
2. **Optimizar el Rendimiento**: Analizar el sistema para encontrar posibles cuellos de botella y optimizar la capacidad de manejo de peticiones por minuto.
3. **Realizar Pruebas Adicionales**: Ejecutar pruebas adicionales bajo diferentes condiciones de carga para obtener una visión más completa del rendimiento del sistema y su consistencia.


![WhatsApp Image 2024-06-30 at 17 52 45](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/1c7b0328-8fec-405d-919b-46e5cb34c578)
![WhatsApp Image 2024-06-30 at 17 52 45 (1)](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/7f7fc872-3e35-430b-acf1-23442a665687)
![WhatsApp Image 2024-06-30 at 17 52 45 (2)](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/83096192/31caa9fb-a5a5-4303-ab1f-068b1cdd552a)


1. **Desviación Alta**: La desviación estándar es de 18324 ms, lo cual indica una alta variabilidad en los tiempos de respuesta. Esto sugiere que hay una inconsistencia significativa en la latencia de las peticiones.

2. **Rendimiento**: El rendimiento registrado es de 104.443 peticiones por minuto. Esto proporciona una idea de la capacidad de manejo de peticiones del sistema bajo prueba.

3. **Tiempo Promedio y Mediano**: 
   - La media (promedio) de los tiempos de respuesta es de 627 ms.
   - La mediana es de 21 ms. La diferencia significativa entre la media y la mediana indica que hay algunos valores extremadamente altos que están influyendo en la media, elevándola considerablemente.

4. **Número de Muestras**: Se registraron 654 muestras. Esto proporciona una base de datos bastante amplia para realizar un análisis significativo de los tiempos de respuesta.

**Conclusión General**:
El sistema bajo prueba muestra una alta variabilidad en los tiempos de respuesta, con algunos tiempos de respuesta muy altos que están afectando la media. Sin embargo, el rendimiento general en términos de peticiones por minuto es bastante alto además de un rendimiento del 1.1/sec. Esto podría indicar que aunque el sistema puede manejar una gran cantidad de peticiones, la consistencia de los tiempos de respuesta necesita ser mejorada para asegurar una experiencia de usuario más uniforme.

**Medidas para contrarrestar los problemas**:
- Investigar y mitigar las causas de los tiempos de respuesta extremadamente altos.
- Realizar más pruebas para identificar posibles cuellos de botella o problemas de rendimiento bajo diferentes condiciones de carga.
- Optimizar el sistema para reducir la variabilidad en los tiempos de respuesta y mejorar la consistencia.


![8](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/88949843/6b582f12-b44d-4645-b5a6-51791aef5fd4)


El gráfico muestra que la mayoría de las pruebas fueron exitosas, con alrededor de 160 resultados exitosos frente a unos 70-80 fallidos. Esto sugiere que el sistema bajo prueba está funcionando correctamente en la mayoría de los casos, pero hay una cantidad notable de fallos que debe ser investigada.


![9](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/88949843/ddf7ae3d-2928-43a8-b806-397c52ffa8d2)
Esto nos respalda lo anteriormente dicho.



![10](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/88949843/02abfb57-9bc3-4505-b37c-14154eb815ec)


Este gráfico nos muestra lo siguiente:


HTTP 200
Descripción: Este es el código de estado más común y significa que la solicitud del cliente fue exitosa y el servidor ha devuelto el contenido solicitado en el cuerpo de la respuesta.

HTTP 302
Descripción: Este código de estado indica que el recurso solicitado se ha movido temporalmente a una nueva URL, y el cliente debe realizar una nueva solicitud a la URL proporcionada en el encabezado Location.

Non-HTTP Responses
Descripción: En el contexto de herramientas de prueba como Apache JMeter, las "Non-HTTP Responses" se refieren a respuestas que no cumplen con el protocolo HTTP esperado.


![11](https://github.com/Nick4508/INF225-2024-1-PAR201-GRUPO-23/assets/88949843/22b8efa5-b3f3-4060-8245-47f5bebd2b24)

Podría mejorarse el rendimiento de esto, sin embargo podemos observar una buena tasa de respuestas a las solicitudes.



