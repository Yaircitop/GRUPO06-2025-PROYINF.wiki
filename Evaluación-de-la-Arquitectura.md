En base a la lectura sobre el artículo _“Toward Agile Architecture Insights from 15 Years of ATAM Data [Bellomo et al. IEEE SW 2015]”_ para revisar **ATAM** (Método de Análisis de Trade-offs de Arquitectura) y atributos de calidad asociados a los mayores **concerns** de los clientes/usuarios.

# Conceptos 
Para el entendimiento general de esta entrada en la wiki es necesario definir los siguiente conceptos:

* Concern: Este concepto hace referencia a aspectos específicos del sistema que son vitales para el sector de los Stakeholders, aspectos considerados tanto para el diseño como para el desarrollo del software, siendo estos tanto como requisitos funcionales y no funcionales. En el caso del artículo, se destacan como ejemplos definiciones como la modificalidad, rendimiento, disponibilidad, interoperabilidad y desplegabilidad, para así tener un sistema eficientes, fiable y fácil de manejar y mantener.

* Trade - Off: Se refiere a la búsqueda de hacer un compromiso entre los atributos de calidad del sistema que no puedan ser optimizados simultáneamente y que pueden estar en conflicto entre si. En el artículo, se mencionan varios atributos de calidad mencionados anteriormente, donde cada uno de estos atributos puede requerir compromisos. Para dar un ejemplo, mejorar la disponibilidad puede requerir redundancia, lo que podría aumentar la complejidad, pero haría reducir la modificabilidad.

# Concerns
Dentro de los concerns específicos y que mas recalca el texto, se destacan, **identifican y explican** los siguientes hablando del contexto del cliente y el presente proyecto:
## Modificabilidad
El sistema contempla distintas funcionalidades según el rol asignado a cada usuario. La necesidad de extender o modificar estas funciones para distintos tipos de usuario en el futuro hace que la modificabilidad sea un atributo clave.

Se ha seleccionado como concern específico asociado a este atributo **Configurability and Composability**, ya que está directamente relacionado con la posibilidad de activar o desactivar módulos en función del tipo de usuario o de los requisitos particulares del sistema.

## Usabilidad
En el estado actual del proyecto, tanto los usuarios lectores como los publicadores utilizarán la interfaz con frecuencia. Una experiencia deficiente puede dificultar la adopción y reducir el interés en el uso continuado del sistema.

El concern específico seleccionado es **Ease of Operation**, ya que pone énfasis en la simplicidad de uso de la plataforma, buscando una interacción ágil, eficiente y una navegación intuitiva entre las distintas vistas y componentes del sistema.

## Seguridad

Dado que el sistema contempla roles con permisos diferenciados (lector, publicador y administrador), resulta fundamental asegurar un acceso controlado y la protección de las fuentes y bases de datos que contienen información sensible de los usuarios.

El concern específico asociado a este atributo es **Authorization**, ya que define los criterios y mecanismos necesarios para evitar que usuarios sin privilegios actúen con permisos superiores o accedan a funcionalidades no autorizadas.

# Diseño sobre los requisitos de cada Concern
* **Configurability and Composability**: Flexibilidad y adaptabilidad del software. La arquitectura debe permitir la fácil configuración y composición de componentes. Esto se logra mediante el uso de módulos y componentes reutilizables que pueden ser fácilmente configurados y adaptados a nuevas necesidades sin requerir cambios significativos en el código base.

* **Ease of Operation**: Tener interfaces de usuario intuitivas y eficientes y que su diseño tenga la arquitectura, que debe soportar un diseño que minimice la complejidad operativa, permitiendo una navegación fácil y rápida. Esto se logra mediante la implementación de interfaces de usuario claras y directas, con accesos rápidos a las funciones más utilizadas.

* **Authorization**: Control riguroso de accesos basado en roles. La arquitectura debe permitir definir y aplicar políticas de autorización que limiten el acceso a funcionalidades y datos según el rol del usuario (lector, publicador, administrador). Esto se logra mediante la implementación de un sistema de control de acceso basado en roles (RBAC), donde cada acción o recurso del sistema esté claramente asociado a permisos específicos, asegurando que los usuarios solo puedan realizar operaciones autorizadas para su nivel de privilegio.

# Trade-offs