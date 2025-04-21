

![Modelo_de_dominio](https://github.com/user-attachments/assets/93f8d5cc-3386-4cad-b006-daf4c59c0bc9)


Usuario:

- nombre: nombre usuario
- email: Email del usuario
- Rol: Identifica si el usuario es administrador o un usuario cualquiera.


Boletin:

- titulo_boletin: titulo del boletín
- fecha_creacion: Fecha en que se creo el boletín
- fuentes_usadas: Lista de fuentes usadas
- contenido: Aquí va todo el contenido en texto del boletín.


Grupo_editores:

- estado_revision: Estado de revisión del boletín preliminar (pendiente/revisado)
- fecha_revision: Fecha en que se realiza la revisión
- comentarios: Comentarios de la revisión (en caso que necesite corrección)
- calificacion_boletin: Calificación otorgada para la retroalimentación de la IA


IA_generativa_boletines:

- fecha_generacion_boletin: Fecha en que la IA genera el boletin requerido
- criterios_seleccion: Criterios establecidos para la generacion del boletin requerido


Unidad_de_informacion:

- requisitos_boletin: Requisitos establecidos para la generación del boletín
- fecha_recepcion_solicitud: Fecha en que se recepciona la solicitud del ministerio.
- fecha_envio_requerimientos: fecha en que se envían los requerimientos para el boletín a la IA
- estado_proceso: Estado del proceso de creación del boletín (Pendiente/En corrección/Enviado)


Ministerio_agricultura:

- solicitud_tematica_boletin: Temática de la cual se solicita el boletín
- fecha_solicitud: Fecha en la que solicitan el boletín
- estado_solicitud: Estado del la orden del boletín (Pendiente/Terminado)


Fuentes:

- tipo_fuente: Categoría a la que pertenece la fuente
- titulo: Titulo de la fuente
- fecha_publicacion: Fecha de publicación de la fuente
- autor: Autor de la fuente
- relevancia: Porcentaje de Consistencia respecto a la temática en requerimiento del boletín.
- estado_validacion: Confirmación de que la fuente es confiable y verídica.


*Pueden haber bibliotecas para distintos tipos de fuentes

Biblioteca_digital_FIA:

- nombre_biblioteca: Nombre de la biblioteca (esto según el tipo de información que albergue)
- tipo_contenido: Tipo de información que se encuentra dentro de una biblioteca.
- cantidad_fuentes_disp: Cantidad de fuentes disponibles en la biblioteca.

.

Fuentes - Biblioteca_digital_FIA

muchas fuentes puede estar en  una biblioteca

una biblioteca puede contener muchas fuentes.

.

IA_generativa_boletines  — Fuentes

una IA puede utilizar muchas fuentes 

muchas fuentes pueden ser utilizadas por una IA

.


Unidad_de_informacion — IA_generativa_boletines

La U. de informacion puede pedir solicitar la creacion de varios boletines

varios boletines pueden ser solicitados 

.

Unidad_de_informacion — Ministerio_agricultura

El ministerio solicita un boletin a la unidad de informacion

La unidad de informacion recepciona la solicitud del ministerio de agricultura

.

IA_generativa_boletines — Grupo_editores

Una IA envia boletines a el grupo de editores

El grupo de editores recibe boletines de una ia

.

Grupo_editores —> se aprueba el boletin / si —> Boletin (se crea el boletin)

sino, se manda a recorregir a la Unidad_de_informacion

.

Boletin — Usuarios

1 o mas usuarios pueden leer uno o mas boletines

uno o mas boletines pueden ser leidos por uno o mas usuarios


