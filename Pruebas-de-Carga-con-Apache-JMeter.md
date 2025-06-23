Para las pruebas de carga con Apache JMeter, se utilizó una de las APIs que fueron testeadas en el hito anterior, específicamente la API de registro (signup). El flujo de trabajo o mesa de pruebas consideró cuatro escenarios distintos, teniendo en cuenta que los sujetos de prueba envían una petición por registro y que un mismo usuario no se registra más de una vez. Siguiendo esta lógica, los cuatro casos de prueba evaluados fueron:

| Cantidad de Usuarios | Tiempo de Prueba (segundos) |
|----------------------|-----------------------------|
| 50                   | 30                          |
| 150                  | 5                           |
| 200                  | 1                           |
| 300                  | 120                         |

Los resultados se muestran a continuación, junto con su respectivo análisis.

# Prueba con 50 usuarios en 30s
