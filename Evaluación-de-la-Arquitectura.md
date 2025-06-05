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

## Trade-off entre Seguridad y Facilidad de Uso

* Descripción: En sistemas con múltiples roles y funciones sensibles, como la creación y gestión de boletines, la seguridad es esencial para proteger la información, garantizar la integridad de los datos y limitar el acceso según el perfil del usuario. Esto suele implicar mecanismos como autenticación reforzada, validación de permisos y restricciones de acceso.

* Trade-off: Sin embargo, aumentar la seguridad puede comprometer la facilidad de uso. Múltiples capas de autenticación, restricciones estrictas en las acciones y validaciones constantes pueden ralentizar el flujo de trabajo del usuario, dificultando la realización de tareas simples, especialmente para usuarios con menos experiencia técnica.

* Riesgos asociados: 

1. Complicación de la experiencia de usuario: Si la seguridad añade demasiados pasos al flujo de trabajo del usuario, podría hacer que el sistema sea menos atractivo y más difícil de usar.

2. Resistencia de los usuarios: Los usuarios podrían buscar formas de evitar las medidas de seguridad si consideran que estas interfieren con su productividad.

## Trade-off entre Velocidad de Desarrollo y Calidad del Código
* Descripción: En el desarrollo de la plataforma web para creación y visualización de boletines, el equipo podría verse presionado por los plazos de entrega o demostraciones parciales. Para cumplir con estas fechas, es tentador priorizar la entrega rápida de funcionalidades visibles como la barra de filtrado por categoría o la lógica de control de acceso por tipo de usuario, dejando de lado prácticas de desarrollo estructurado.

* Trade-off: Priorizar la velocidad puede comprometer la calidad interna del código. Esto se traduce en menos tiempo para implementar pruebas automatizadas, modularizar correctamente los componentes del frontend/backend, documentar el sistema o usar patrones de diseño adecuados para gestionar la lógica de roles o categorías de boletines.

* Riesgos asociados:

1. Implementaciones rápidas o poco estructuradas (por ejemplo, lógica de roles dispersa o duplicada) pueden funcionar inicialmente, pero con el tiempo se vuelven difíciles de modificar o escalar, especialmente si se desean agregar nuevos tipos de usuarios o criterios de filtrado.

2. La ausencia de una arquitectura bien definida puede complicar futuras tareas como corregir errores, agregar validaciones específicas por rol, o ajustar filtros avanzados sin romper otras partes del sistema.

## Trade-off entre Configurabilidad y Mantenibilidad

* Descripción: La plataforma de boletines incorpora funcionalidades configurables como filtros por categoría, parámetros en base de datos para diferenciar usuarios, y posiblemente permisos ajustables o vistas personalizadas según el rol. Estas opciones mejoran la flexibilidad y experiencia del usuario al permitir una interacción más segmentada y relevante con el contenido.

* Trade-off: A medida que se incrementan las opciones de configuración (por ejemplo, nuevos tipos de filtros, roles personalizables, o reglas dinámicas de publicación), también aumenta la complejidad del sistema. Cada nueva opción requiere pruebas específicas, mantenimiento continuo.

* Riesgos asociados:

1. Mantener un sistema con demasiadas configuraciones puede aumentar los errores y problemas de compatibilidad a lo largo del tiempo, haciendo que el sistema sea más difícil de actualizar o modificar en el futuro.

2. La flexibilidad en la configuración puede llevar a problemas de consistencia en la experiencia del usuario si no se manejan adecuadamente las distintas combinaciones de configuraciones posibles (por ejemplo , ver boletines no deseados o no poder acceder a contenido relevante).

## Trade-off entre Interfaz Personalizada por Rol y Complejidad de desarrollo

* Descripción: El sistema cuenta  con múltiples perfiles de usuario, como lector, publicador y administrador, personalizar la interfaz y las funcionalidades según el rol puede contribuir a una experiencia más clara y enfocada para cada tipo de usuario, facilitando el uso del sistema conforme a sus responsabilidades.

* Trade-off: Sin embargo, a medida que se incrementa el grado de personalización por rol, también aumenta la complejidad del desarrollo y mantenimiento. Esto implica gestionar múltiples flujos de navegación, condiciones en la lógica de presentación y pruebas específicas para cada perfil, lo cual puede impactar la velocidad de entrega y la estabilidad del sistema.

* Riesgos asociados:
1. La necesidad de contemplar diferentes vistas dependiendo del rol puede generar una base de código mucho mas extensa y mayores dependencias implicando una mayor dificultad de mantenimiento y mejora a futuro

2. Las funcionalidad incorporadas deberán ser probadas para cada rol existente en el sistema , lo que aumenta los tiempos , tipos y costos de pruebas.

# Iteración de HU's
En correspondencia a lo desarrollado en base a la experiencia de pruebas diseñadas e implementadas en el Hito 3, así como de la evaluación de la arquitectura aplicada a las HU's desarrolladas en el Hito 2 y 3: Se procede con la explicación, justificación e implementación de los siguientes _rationales_.

## Concern y Trade-off aplicados a nuestro contexto
### Concern:
* Como grupo adoptamos la práctica de trabajar cada módulo de manera independiente, se puede observar en el código fuente de nuestro proyecto la existencia de diferentes carpetas con sus respectivos archivos .py correspondientes. Esto nos ha permitido mantener organización y sobre todo una alta capacidad de modificación, las HU's trabajadas y las pruebas unitarias realizadas no comprometían riesgo al resto de funciones dentro de la página.

* Priorizamos mantener una interfaz lo más simple y semejante a la de la propia FIA, todo esto con el fin de no comprometer la experiencia de usuario lograda por la organización pre asociación con la universidad. Respecto a las HU's: para la clasificación de información optamos por una interfaz intuitiva y con instrucciones de uso sobre la barra de búsqueda, para el sistema de roles y permisos modificamos cada interfaz dependiendo del respectivo rol que tenga la persona identificada, el mayor contra que observamos al momento de este análisis son las bajas opciones de accesibilidad presentes por el momento.

* Los mecanismo de autorización implementados se dividen en dos: identificación dentro de la página e identificación por la propia organización. Esto lo realizamos considerando que el personal con mayor control y poder sobre la página será el ÚNICO encargado de modificar los roles y permisos a través de la base de datos de los usuarios registrados, para posteriormente que estos puedan identificarse accediendo al login dentro de la página y tengan habilitadas las funcionalidades correspondientes. Se considera pertinente actualizar la HU correspondiente, haciendo explícito lo anteriormente nombrado.

### Trade-off:
* Si bien se cuenta con sólo una capa de identificación e autenticación, se considera como suficiente por parte de la organización FIA, dentro de los requerimientos solicitados no se hace hincapié en otro nivel de autenticación, por ejemplo, evaluar si son personas reales o bots. Por esta misma razón y priorizando la sencillez para el usuario lector común nuestras HU's ni pruebas consideran la opción de ataques por parte de bots. Este es un punto clave que debería ser tratado con los stakeholders si buscan en un futuro aumentar su público objetivo.

* La alta demanda en poco margen de tiempo ha comprometido que muchas funcionalidades del proyecto sean vagamente probadas, además de que sólo localmente, aún no se confirmado el rendimiento del proyecto desplegado en un servidor real. La priorización de límites de entrega ha producido segmentos de código fuente con alto riesgo de errores humanos que pueden desembocar en una falla de software a largo plazo.

* Los requerimientos iniciales solicitados en este proyecto contemplaban una gran gama de funcionalidades, es decir, se barajaban muchas utilidades que si bien funcionaban como módulos independientes, la capacidad de escalabilidad en su conjunto se veía comprometida. A mayor cantidad de aplicaciones dentro de la página, menor era el porcentaje de pulimiento que se le podía entregar a cada una. Se prioriza la efectiva mantención antes que la cantidad de opciones.

* La importancia de tener una base sólida en la cual comenzar el desarrollo de este proyecto se ve directamente reflejado en este punto. La definición de roles, funcionalidades y público objetivo en una etapa inicial permite la construcción de una arquitectura un tanto compleja pero con opciones de evolución. La adopción de separar funcionalidades en módulos conlleva a que el código sea manipulado por un desarrollador con habilidades/conocimientos intermedios, y que entienda la arquitectura. Como equipo se espera que el equipo informático de FIA sepa cómo llevar a cabo nuevos requerimientos o por el contrario, sepa como llevar a cabo la mantención de las funcionalidades disponibles.

