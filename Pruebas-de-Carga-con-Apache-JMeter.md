Para las pruebas de carga con Apache JMeter, se utilizó una de las APIs que fueron testeadas en el hito anterior, específicamente la API de registro (signup). El flujo de trabajo o mesa de pruebas consideró cuatro escenarios distintos, teniendo en cuenta que los sujetos de prueba envían una petición por registro y que un mismo usuario no se registra más de una vez. Siguiendo esta lógica, los cuatro casos de prueba evaluados fueron:

| Cantidad de Usuarios | Tiempo de Prueba (segundos) |
|----------------------|-----------------------------|
| 50                   | 30                          |
| 150                  | 5                           |
| 200                  | 1                           |
| 300                  | 120                         |

Los resultados se muestran a continuación, junto con su respectivo análisis.

# Prueba con 50 usuarios en 30s

## Observaciones
El gráfico muestra un tiempo de respuesta estable, comenzando alrededor de 560 ms y luego descendiendo a un rango entre 210 y 140 ms.
El pico inicial de 560 ms puede deberse al arranque en frío de la base de datos y a la inicialización de la caché del sistema, lo que genera un tiempo de respuesta mayor al inicio. Posteriormente, el sistema se estabiliza y mantiene tiempos de respuesta dentro de rangos normales.

## Conclusión
La aplicación maneja correctamente la carga de 50 usuarios concurrentes, presentando un inicio ligeramente lento, pero manteniéndose estable y con tiempos de respuesta bajos después de la fase inicial.

## Grafico
![50_Usuarios_Recurrentes](https://github.com/user-attachments/assets/b466d3ac-a18b-443e-a97d-b23474170e44)

# Prueba con 150 usuarios en 5s (Bombardeo de usuarios a la api)

## Observaciones
El gráfico muestra un tiempo de respuesta elevado para los 150 usuarios, alcanzando una cantidad crítica que se mantiene entre 32 000 ms y 28 000 ms. Este comportamiento no representa un correcto funcionamiento de la API ni un manejo adecuado ante situaciones de crisis. Si bien la API testeada no está orientada al uso masivo, este resultado evidencia que podría verse afectada por problemas de rendimiento en escenarios de alta concurrencia.

## Conclusiones
La aplicación no maneja correctamente la carga de 150 usuarios concurrentes, presentando tiempos de respuesta críticos y sostenidos entre 28 000 ms y 32 000 ms.

## Grafico
![150_Usuarios_Bombardeo](https://github.com/user-attachments/assets/571ab59f-feb3-4659-b4dd-4f8290a49bd0)

# Prueba con 200 usuarios en 1s (DDoS)

## Observaciones
El gráfico muestra un tiempo de respuesta elevado y constante para los 200 usuarios, manteniéndose durante toda la prueba en un valor de 45 000 ms, lo que es extremadamente crítico. Esto refleja nuevamente un mal funcionamiento de la API ante pruebas de estrés, evidenciando su vulnerabilidad a ataques que ralentizan el sistema. Se entiende que una respuesta eficiente debería ser inferior a 500 ms por petición.

## Conclusion
La aplicación no es capaz de manejar un ataque de saturación  manteniendo un tiempo de respuesta extremadamente alto degradando la calidad del servicio

## Grafico
![200_Usuarios_DDoS](https://github.com/user-attachments/assets/d0add20b-e864-4ad9-8706-bf948363ca3a)

# Prueba con 300 usuarios en 120s

## Observaciones
El gráfico muestra tiempos de respuesta muy dispares, con valores que oscilan entre 800 ms y picos de hasta 3 600 ms. Si bien estos tiempos no son completamente inaceptables considerando la cantidad de usuarios y la duración de la prueba, sí evidencian la necesidad de mejorar la gestión y el rendimiento de la API.

## Conclusion
La aplicación requiere optimización para mejorar la estabilidad de los tiempos de respuesta, ya que presenta variaciones significativas que podrían afectar la experiencia del usuario en escenarios de carga media.

## Grafico
![300_Usuarios_Recurrentes](https://github.com/user-attachments/assets/537949bd-0862-444f-82d8-748b892cc4d1)

Estado de la API:
La API de registro fue sometida a diferentes escenarios de carga que incluyeron uso normal, bombardeo rápido, ataque de saturación (DDoS) y carga extendida. Los resultados permiten concluir que la API tiene un rendimiento aceptable en escenarios controlados, pero presenta fallas críticas bajo alta concurrencia o condiciones extremas.

