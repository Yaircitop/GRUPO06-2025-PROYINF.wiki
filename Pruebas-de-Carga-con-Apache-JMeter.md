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

