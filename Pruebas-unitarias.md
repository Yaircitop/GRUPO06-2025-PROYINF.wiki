### Casos de prueba

Se realizaron casos de prueba sobre las componentes de Registro y Login de nuestro proyecto , con el fin de demostrar y comprobar el correcto funcionamiento de las respectivas componentes. Con respecto a lo anterior se utilizaron los respectivos endpoints para realizar las pruebas con el framework unittest.

Debido a la forma de trabajar tanto el Registro como el Login (que en casos correcto se redirige a la pagina principal) el codigo valido es el 302 puesto que redirige a otra pagina y para casos incorrecto el codigo valido es el 200 puesto que no cambia nada dentro de la API mas alla de una confirmacion de  estado

### Endpoint 1: [Registro](https://github.com/Yaircitop/GRUPO06-2025-PROYINF/blob/MongoDB-Reversion/test/register_test.py) 
**** Notar que debido a problemas con el desarollo de la rama principal , estas pruebas fueron hechas en una rama alternativa donde se migro desde postgres a MongoDB para un manejo correcto de creacion y comprobacion de nuevos usuarios ****
#### Casos de prueba
- Registro Correcto (Usuario Nuevo)
- Registro Incorrecto (Run ya existente)

#### Dataset
- Correcto = ```python {'email': 'testvalido@test.cl','password': 'test','run': "6.666.666-6"'}```
- Incorrecto = ```python {'email': 'test@test.cl','password': 'test','run': '1.111.111-1'}```

| Caso de prueba 1: Registro Correcto |
|----------------------------------|
| **Input**                        |
| `{'email': 'testvalido@test.cl','password': 'test','run': '6.666.666-6'}` |
| **Salida esperada**              |
| - Redirección a home             |
| - Usuario agregado correctamente a la Base de datos |
| **Contexto de ejecución**        |
| - Se registra un nuevo usuario en el sistema|

| Caso de prueba 2: Login Incorrecto |
|------------------------------------|
| **Input**                          |
| `{'email': 'test@test.cl','password': 'test','run': '1.111.111-1'}` |
| **Salida esperada**                |
| - Error de registro                |
| **Contexto de ejecución**          |
| - Usuario intenta registrar un RUN ya existente en la base de datos |

#### Resultados
![Resultados_Test_Registro](https://github.com/user-attachments/assets/abb67ca5-3826-4ed1-8204-c1421468814c)


### Enpoint 2: [Login](https://github.com/Yaircitop/GRUPO06-2025-PROYINF/blob/main/pagina/backend/test/test_login.py)
#### Casos de prueba
- Login Correcto (Contraseña Correcta)
- Login Incorrecto (Contraseña Vacia)

#### Dataset
- Correcto = ```python {'username': 'usuario@correo.com', 'password': 'contraseñaCorrecta123'}```
- Incorrecto = ```python {'username': 'usuario@correo.com', 'password': ''}```

![Tabla test_login](https://github.com/user-attachments/assets/6cf18d23-8621-455a-a8a4-b2f472ff8290)

#### Resultados
![test_login](https://github.com/user-attachments/assets/bdc8c1dc-2607-4ebc-9b98-2f510119399b)
