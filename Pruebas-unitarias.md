### Casos de prueba

Se realizaron casos de prueba sobre las componentes de Registro y Login de nuestro proyecto , con el fin de demostrar y comprobar el correcto funcionamiento de las respectivas componentes. Con respecto a lo anterior se utilizaron los respectivos endpoints para realizar las pruebas con el framework unittest.

### Endpoint 1: [Registro]() 

#### Casos de prueba
- Registro Correcto
- Registro Incorrecto

#### Dataset
- Correcto = ```python {'username': 'usuario@correo.com', 'password': 'contraseñaCorrecta123'}```
- Incorrecto = ```python {'username': 'usuario@correo.com', 'password': ''}```

#### Resultados
![test_login](https://github.com/user-attachments/assets/bdc8c1dc-2607-4ebc-9b98-2f510119399b)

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
