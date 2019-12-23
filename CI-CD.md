# Estrategia de CI/CD para Grupo Financiero Monex.

## Resumen

El presente documento está enfocado a documentar y establecer el proceso y estrategia de *Integración y Entrega Continua (CI/CD)* para los proyectos de desarrollo de software de MONEX.

En el contexto de desarrollo de aplicaciones de software se define como *Entrega Continua (CD)* a un conjunto de mejores prácticas que proporcionan a la organización la agilidad y organización para la entrega de proyectos exitosos. La estrategia se centra en la creación de pipelines de entrega donde el proceso de liberación está automatizado. Una de las actividades principales del proceso de liberación es la retroalimentación hacia el producto que se está construyendo. Esta retroalimentación es continua e iterativa. El valor de la retroalimentación radica en obtener la experiencia de los usuarios finales, sus comentarios e incluir, de ser necesario, nuevas funcionalidades en la siguiente entrega. Este proceso o iteración se lleva a cabo en un periodo de tiempo normalmente corto.

Previo a la *Entrega Continua (CD)*, la organización debe alcanzar un grado de madurez en la práctica de la *Integración Continua (CI)*. En el mismo contexto, podemos definir la *Integración Continua (CI)* como la práctica de los equipos de desarrollo de integrar su código en un repositorio de manera frecuente, tantas veces como sea posible. Estos cambios de los equipos de desarrollo son validados creando un build de la aplicación y ejecutando pruebas automatizadas sobre esa versión del producto. La práctica de *Integración Continua* pone el foco principal en la automatización de las pruebas para verificar que la aplicación funciona adecuadamente cada vez que un desarrollador integra sus cambios en el repositorio.

Desde este punto de vista, la práctica de *Integración Continua (CI)* es una parte del proceso de *Entrega Continua (CD)*

Uno de los objetivos principales de la *Integración Continua* es detectar de manera anticipada las posibles fallas en las piezas de software desarrolladas. Esto normalmente se logra con ayuda de la automatización. Principalmente las etapas que se automatizan son: compilación, empaquetado, pruebas y despliegue.

Para poder lograr un grado de automatización aceptable y confiable al interior de la organización, es necesario definir roles y responsabilidades. Estos nuevos perfiles serán los responsables de llevar a cabo y asegurar la correcta operación de la estrategia de *Integración Continua.* Al mismo tiempo, es necesario adoptar herramientas tecnológicas que habiliten la automatización de las tareas de compilación, empaquetado, pruebas y despliegue de las piezas de software.

Las actividades descritas en este documento proporcionan a MONEX la agilidad necesaria para ubicar y corregir errores con mayor rapidez, se asegura también que cada componente de las aplicaciones será de mayor calidad debido a la automatización y control de los escenarios de prueba, y el tiempo de publicación de los componentes de software será menor debido a que su validación y despliegue se puede realizar con ayuda de la automatización.

El proceso de *Integración Continua* involucra el uso de uno o más repositorios de código, en donde se almacenará el código fuente de las aplicaciones. A la par de los repositorios de código, es necesario contar con una estrategia de branching para implementar un flujo controlado para la liberación de los componentes.

En las siguientes secciones del documento, se detallan las responsabilidades de los nuevos roles, el proceso y estrategia de automatización, control de versiones, branching, aseguramiento de la calidad y despliegue.

A continuación se muestra un diagrama conceptual de las distintas prácticas mencionadas anteriormente.

<img src="01CICD.png" width=800>

## Roles

Existen distintas combinaciones de roles que se consideran necesarios para el desarrollo de las prácticas de *CI/CD.* En todas estás combinaciones se procura cubrir totalmente un ciclo completo de ejecución tanto de integración como de despliegue.

El nivel de madurez y el enfoque de negocio interno son factores que intervienen en la cantidad y alcance de los roles en un entorno de CI/CD. El objetivo fundamental de la estrategia de integración continua es alcanzar un grado de automatización alto en el proceso de creación de builds, ejecución de pruebas y despliegue de los componentes de software.

A fin de completar el grado de automatización esperado, la propuesta de roles para Grupo Financiero MONEX es la que se describe a continuación.

### Desarrollador

Es uno de los roles principales, se encarga de realizar la codificación del producto de software, pero también se encarga dey también de realizar operaciones que faciliten y asistan a la puesta a punto de la pieza que se está construyendo. Es la persona que se encuentra más familiarizada con el producto de software, dentro de sus tareas están contempladas la configuración y fine tuning de los componentes relacionados al mismo.

Estas operaciones o actividades incluyen el empaquetamiento de código para poder realizar el despliegue, la realización de pruebas locales y el aseguramiento del cumplimiento de las recomendaciones realizadas por el arquitecto de software. El desarrollador siempre deberá seguir estándares y arquitectura definidos al interior de la organización.

En ambientes que impliquen automatización como los propuestos, el desarrollador interactúa de manera frecuente con los roles que estén involucrados con la ambientación o puesta a producción. Esto es en parte el primer paso para la implementación de DevOps.

### Arquitecto

El arquitecto de software es el encargado de dictar los lineamientos de construcción para el o los equipos de desarrolladores que participan en la construcción del producto de software.

Adicionalmente, es encargado de documentar las arquitecturas tradicionales como:

* Arquitectura de Componentes
* Arquitectura de Aplicaciones
* Arquitectura de Integración
* Arquitectura Tecnológica Empresarial

En el caso de un proyecto de orientación a servicios, debe definir las arquitecturas SOA correspondientes:

* Arquitectura de Servicios o Microservicios
* Arquitectura de Composiciones de Servicios
* Arquitectura de Inventarios de Servicios
* Arquitectura Empresarial de Orientación a Servicios

Otra actividad del arquitecto es alinear la estrategia del negocio con los requerimientos formales de construcción y las tecnologías disponibles o factibles para la puesta en producción del producto de software. Parte de sus tareas es realizar pruebas de concepto y analizar nuevas tecnologías que abonen a la agilidad y productividad de la organización.

Adicionalmente en ambientes que promueven la agilidad, el arquitecto puede tomar actividades que propicien la generación de equipos de desarrollo mucho más autosuficientes y desacoplados.

El nivel técnico del arquitecto debe incluir el dominio del problema, es decir, tener conocimientos propios del negocio sobre el cual se está desarrollando el producto de software. Parte de sus funciones es identificar el alcance del proyecto en términos de negocio, evaluar tecnología, construir arquitecturas de referencia y documentar la arquitectura de los productos a desarrollar.

### Asegurador de la Calidad (QA)

Es el encargado de seleccionar, implementar, ejecutar y reportar los niveles de calidad que debe de cumplir el producto de software a construir antes de llegar a un ambiente productivo.

Esto incluye la validación de extremo a extremo del producto de software a entregar y el diseño de los casos de prueba funcionales a ejecutar para validar que la construcción del producto de software ha sido adecuada. Los casos de prueba se deben documentar, clasificar y priorizar, de acuerdo con el impacto de cumplimiento o incumplimiento de la pieza de software.

Como ya se ha mencionado, en ambientes que impliquen automatización, es necesario que exista comunicación con los roles anteriores para poder transmitir recomendaciones que puedan agilizar y mejorar el proceso de aseguramiento de la calidad. Parte de sus tareas es documentar las matrices de pruebas por cada producto a evaluar y distribuirla hacia los demás miembros del equipos. Las pruebas deben incluir tanto escenarios funcionales como no funcionales.

### Gobierno

Esta entidad es la encargada de catalogar, administrar y comunicar las distintas piezas de software que están dentro de alguna fase del ciclo de vida de un producto de software.

En ambientes relacionados con la nube, el gobierno incluye la capacidad de organización para controlar y regular el ciclo de vida completo de productos de software requeridos para cumplir con los objetivos de la empresa, esto incluye su estrategia de acción actual y futura.

En las arquitecturas orientadas a servicios, es un rol que toma vital importancia. El gobierno de los servicios deberá asegurar la reutilización de los servicios agnósticos para así evitar el traslape de las funcionalidades y retrabajo de los equipos de desarrollo. Esto ayuda también a minimizar el gasto y esfuerzo ocasionados por implementaciones redundantes.

La organización de los servicios empresariales en los inventarios de servicios definidos por los arquitectos abona al modelo de gobierno centralizado.

Parte de sus funciones incluyen la documentación del estado de cada pieza de software y su descripción de uso general. Todos los miembros del equipo que tengan este rol, deberán conocer todos los proyectos de software en ejecución y que son candidatos a incluirse en la estrategia de CI/CD. En cualquier momento, algún otro rol dentro del proceso podrá consultar la etapa del ciclo de vida en que se encuentra el producto.

### Administrador

Se encarga de administración los distintos ambientes por los cuales pasará un producto de software hasta llegar a producción.

Se encarga también de definir los planes para agregar configuraciones a los distintos ambientes de la plataforma seleccionada para el despliegue.

En entornos donde se utilizan distintas nubes, este rol es fundamental, ya que es encargado de monitorear el desempeño y uso de la plataforma. En su momento también debe tomar decisiones de escalamiento de los entornos.

En el caso de las nubes el escalamiento representa la habilidad de que se pueda demandar más o menos uso de un recurso. En este tipo de entornos existen dos tipos de escalamiento principalmente:

* Escalamiento Horizontal
    * Hacia adentro (in)
    * Hacia afuera (out)
    
* Escalamiento Vertical
    * Hacia arriba (up)
    * Hacia abajo (down)

### Operador

El operador es el encargado de supervisar, dar mantenimiento y desplegar el producto de software en los distintos ambientes con que se cuenten. Esto incluye mantener los ambientes actualizados, la comunicación con los centros de datos y la preparación de planes de contingencia, instalación de parches y cualquier otro tema relacionado con el correcto funcionamiento tanto de la infraestructura como de las piezas de software desplegadas en ella.

Otra actividad importante es la implementación de monitoreo en distintos niveles, con el fin de realizar actividades que permitan mantener y mejorar el nivel de servicio esperado para los productos de software desplegados.

Interactúan directamente con los desarrolladores para poder mejorar las actividades de despliegue y de puesta a punto de cada producto de software.

De estas actividades puedes iniciarse el camino a una implementación más formal de DevOps.

## Responsabilidades

El entorno de CI/CD de Grupo Financiero Monex tiene las siguientes capacidades para la implementación de estas prácticas:

* Creación de proyectos de software
* Creación y administración de código a través de repositorios
* Revisiones de código
* Seguimiento de cambios e issues
* Administración de equipo de trabajo
* Documentación (Wiki)

Para poder implementar la estrategia de integración continua de acuerdo a los roles definidos con anterioridad y a la tecnología disponible, es necesario detallar las responsabilidades de cada rol. A continuación se mencionan esas responsabilidades.

### Desarrollador

Cada desarrollador tiene la responsabilidad de clonar el repositorio y escribir el código fuente en la copia local. Una vez que haya finalizado la pieza de código que está bajo su responsabilidad, deberá asegurarse que el código compila y funciona de manera adecuada en su ambiente local, para posteriormente subir los artefactos al repositorio.

El desarrollador deberá seguir los estándares de desarrollo de la organización para realizar las siguientes tareas:

1. Instalación y configuración de herramientas de gestión y automatización como: Maven, Gradle.
2. Clonado de repositorios y creación de branches de tipo feature.
3. Codificación de la pieza de software asignada. 
4. Interactuar con el repositorio para integrar el código.
5. Creación de scripts de automatización para la creación de los builds y ejecución de pruebas unitarias.
6. El desarrollador deberá seguir de manera estricta la estrategia de branching y control de versiones definida en este documento más adelante.

### Arquitecto

El arquitecto del proyecto tiene la responsabilidad principal de definir e implementar las estrategias de construcción de proyectos de software alineados a los intereses comerciales de la organización.

El arquitecto debe estar familiarizado con el stack tecnológico que actualmente se está utilizando en el los proyectos de software. Adicionalmente, debe conocer el inventario de vendors, productos y servicios tecnologicos con los que cuenta la organización para poder proponer las mejoras o los ajustes según sea conveniente.

Es responsable de establecer y documentar arquitecturas de referencia para los distintos productos, crear pruebas de concepto para evaluar tecnología, establecer lineamientos de arquitectura, asegurar el cumplimiento de la definición de arquitectura de cada aplicación y definir requerimientos no funcionales en conjunto con el área de usuarios.

Entre los entregables se deben incluir:

1. Documentación de arquitectura de referencia.
2. Documentación de requerimientos no funcionales.
3. Entrega de resultados de pruebas de concepto.
4. Documentación de estándares de arquitectura.
5. Documentación del proceso de validación de la arquitectura de los productos de software.
6. Documentación de herramientas de pruebas.
7. Documentación de herramientas de validación de código.

### Asegurador de la Calidad (QA)

El encargado de asegurar la calidad de los productos deberá documentar los escenarios de pruebas contemplados para cada aplicación de acuerdo a lo definido con el área usuaria. Además deberá distribuir esas matrices entre los distintos equipos, incluido el equipo de desarrollo.

Adicional, debe asegurar la calidad del producto evaluando cada funcionalidad expuesta haciendo uso de la tecnología definida para cada proyecto. Debe documentar el resultado de las pruebas y distribuirlo al equipo de desarrollo de manera ágil.

Algunas tareas contempladas para este rol son las siguientes:

1. Documentación de matrices de pruebas.
2. Validación de los productos de software
3. Dcocumentación de resultados de pruebas.
4. Evaluación tanto de resultados funcionales como no funcionales.
5. Seguimiento de issues detectados y fixes implementados.
6. Investigación y evaluación de tecnología de pruebas y automatización.

### Gobierno

Una de las funciones principales del rol de gobierno es tener visibilidad del estado del ciclo de vida de los productos de software. A continuación se describen las actividades que debe ejecutar este rol:

1. Creación y documentación del inventario de productos.
2. Actualización del estado del ciclo de vida del producto.
3. Documentación del versionamiento de producto.
4. Asegurar que los equipos no construyan funcionalidades repetidas.
5. Asegurar la reutilización de servicios.
6. Comunicar y documentar la liberación de un nuevo producto.
7. Comunicar y documentar el retiro de un producto existente.

### Administrador

El administrador, tiene la responsabilidad de gestionar y usar adecuadamente los recursos tecnológicos a disposicion de los proyectos. Es el encargado de administrar los recursos hacia los usuarios de las plataformas. Debe colaborar en conjunto con el operador para la realización de las tareas que tengan que ver con la asignación o creación de recursos tecnológicos para los proyectos de software.

Algunas tareas que debe ejecutar este rol son las siguientes:

1. Aprovisionamiento y monitoreo de los recursos tecnológicos.
2. Aseguramiento de la disponibilidad de los entornos.
3. Escalamiento y monitoreo de los recursos.
4. Creación y ejecución de planes de configuración.
5. Administración y gestión de los usuarios de la plataforma.

### Operador

El operador trabaja en conjunto con el administrador y realiza tareas específicas sobre la plataforma, estas tareas son siempre supervisadas y validadas por el administrador.

Algunas tareas que ejecuta el operador son las siguientes:

1. Instalación de parches y actualizaciones en la plataforma.
2. Aprovisionamiento de los entornos de desarrollo, pruebas y producción.
3. Implementación de mecanismos de monitoreo de la plataforma.
4. Habilitación de la comunicación entre los distintos componentes tecnológicos.
5. Análisis, disgnóstico y resolución de problemas en la plataforma.
6. Puesta a punto de los componentes y productos de software.
7. Planeación y ejecución de procesos de contingencia.

## Actores

De acuerdo a los roles y responsabilidades definidos con anterioridad, es necesario asignar actores o grupos de actores a esos roles.

La definición de actores de la organización a los roles definidos es como se detalla a continuación.

### Desarrollador

Colocar nombre(s) aquí.

### Arquitecto

Colocar nombre(s) aquí..

### Asegurador de la Calidad (QA)

Colocar nombre(s) aquí.

### Gobierno

Colocar nombre(s) aquí.

### Administrador

Colocar nombre(s) aquí.

### Operador

Colocar nombre(s) aquí.

## Gestión de los proyectos de Software

La forma de administrar los proyectos de software de manera ágil es una de las mejores alternativas para la implementación de una estrategia de CI/CD. Dado el grado de automatización que alcanzan las organizaciones al implementar estas prácticas, es posible hacer uso de metodologías ágiles como Scrum para la administración de los proyectos de software. Esto implica el uso de tecnología y metolodogía para la administración.

A continuación se muestran algunas de las características de Scrum y el método de administración de este tipo de proyectos.

### Scrum

Scrum es un marco de trabajo de desarrollo ágil caracterizado por un adoptar una estrategia de desarrollo incremental y con la premisa de _fallar rápido para fallar barato_.

Scrum basa su funcionamiento en la designación de ciertos roles que tienen perfectamente definidos sus alcances y limitaciones: product owner, scrum master y equipo de trabajo.

El marco de trabajo proporciona ciertas prácticas periódicas que son conocidas como _ceremonias_: la estimación inicial, la creación de tareas, la reunión diaria, la retrospectiva son algunas de ellas.

La siguiente imagen resume este ciclo:
 
<img src="02CICD.png" width="1000"> 

Kanban es otro de estos marcos de trabajo ágil
 _Imagen tomada de [agiletrick](https://agiletrick.com/free-resources/download-scrum-poster/)_

Scrum como cualquier otro marco de trabajo ágil requiere de un apoyo o soporte para llevar el registro de las tareas que se están realizando, las que ya están finalizadas y las que aún no se inician.

Este soporte es conocido como tablero (_board_), si bien el tablero por sí mismo no forma parte del marco de trabajo, es un gran apoyo para el marco en general.

Es deseable una versión digital del tablero que cuente con una serie de características que permitan enriquecerlo, con ello, generar reportes e información valiosa para la gestión del proyecto.

Se puede ver un ejemplo del tablero en la siguiente imagen:

Todas las actividades relacionadas con un proyecto de software podrán ser administradas a traves de la creación, seguimiento y gestión de estos tableros.

<img src="03CICD.png" width="400">

## Sistema de control de versiones

Formalmente conocidos como VCS (Versión control System), el control de versiones de un proyecto está soportado por herramientas especializadas que permiten una gestión mucho más amigable para este tipo de tareas.

Existen sistemas de control de versiones centralizados y distribuidos, estos últimos son los que tienen más auge actualmente. 

GIT es un control de versiones distribuido y de código abierto, es de momento el estándar de-facto para llevar el control de versiones de un proyecto de software. Dada sus características de branching y merge, es recomendado para equipos de trabajo grandes.

GIT no es el único sistema de control de versiones distribuidos, mercurial es otro similar, pero, la difusión de GIT y la existencia de todo un ecosistema que lo soporte son las principales razones por las cuales GIT ha tomado más alcance.

El planteamiento de la estrategia de CI/CD incluye el uso de repositorios basados en GIT. Por lo que cada proyecto de software tendrá relacionado uno o más repositorios de este tipo para la gestión del código fuente. La estrategia de CI/CD contempla la migración del código actual de la organización hacia repositorios de código de GIT, independientemente de la tecnología utilizada actualmente en Grupo Financiero Monex. Algunas de las plataformas de integración continua ya no cuentan con soporte para otro tipo de repositorios (CVS o SVN).

## Estrategia de branching

Una característica básica de un control de versiones distribuido es la capacidad de establecer ramas (branch) que pueden irse unificando (merge) logrando al final de cada mezcla una versión estable de cada rama.

Como se mencionó anteriormente, un flujo de trabajo dentro de un desarrollo de un producto de software implica, la creación de ramas. Cada rama se encuentra aislada de otra por lo que, es la primera estrategia para mantenerlas estables, así, equiparando las versiones con los ambientes de despliegue más conocidos, se tienen por lo general 2 principales ramas:

*  Principal (master)
*  Developer (develop)

La rama principal o master es la que debe de estar siempre estable, por ello a partir de ella se crea la rama de desarrollo para después realizar una unificación controlada y con ello mantenerse actualizada. Esto se va repitiendo conforme el proyecto avanza y como se puede observar eta estrategia de contención tiene como objetivo mantener estables dos de las ramas mencionadas anteriormente. Si por algún motivo se realiza un merge inadecuado, solo se requiere deshacer el merge y la rama queda exactamente restaurada a su estado anterior.

<img src="04CICD.png" width=415>

¿Qué ocurre cuando un proyecto crece en cuanto al tamaño de participantes?

Conforme esto ocurre, se va haciendo necesario adoptar ciertas prácticas que permitan garantizar lo siguiente:

* Tener una estrategia que no se ve afectada por el tamaño del equipo ni por el ritmo de crecimiento.
* Poder deshacer operaciones realizadas en alguna rama del proyecto.
* No propiciar una carga de trabajo extra al equipo de trabajo, ya sea por una carga administrativa o cognitiva.

Esto ha propiciado la creación de distintas estrategias las cuales ha sido llamadas “workflows”. Cada workflow busca resolver este problema proporcionan ciertas prácticas que se convierten en herramientas o en estrategias de trabajo.

Gitflow de Git es uno de estos flujos de trabajo propuestos, y es el que ha sido elegido para este proyecto. Gitflow es una propuesta presentada en 2010 por Vincent Driessen y que ha sido implementada por GIT.

Para este workflow se utilizan 3 tipos adicionales de branches:

* Feature
* Release
* Hotfix

A continuación se detalla cada uno de ellos.
 
### Feature branch

Un branch de tipo *feature* representa como su nombre lo indica el desarrollo de una característica o funcionalidad concreta del desarrollo, se genera a partir de *develop* y una vez concluido se unifica con un merge de nuevo hacia *develop*.

<img src="05CICD.png" width=310>

En la imagen se puede apreciar cómo a partir de *develop* se generan varias ramas de tipo features, este es el escenario que representa la interacción de un equipo de trabajo que trabaja en distintas funcionalidades al mismo tiempo durante la codificación de un proyecto.

### Release branch

Un branch de este tipo representa una liberación del producto que se está construyendo, se genera a partir de *develop* y se unifica con *master* al mismo tiempo que sirve como punto de inicio para iniciar la siguiente liberación.

Los branches de tipo *release* se crean cuando se acerca la fecha de liberación; o bien, cuando hay suficiento código en el entorno de desarrollo que se pueda probar. Cualquier *issue* encontrado durante la etapa de pruebas deberá resolverse (*fix*) en el branch de *release* e integrarse de vuelta hacia el branch *develop* y *master*, una vez sea aprobado el producto.

### HotFix branch

Este es un tipo especial de branch, representa una modificación urgente que debe aplicarse al código en Producción (*master*) ya sea por alguna vulnerabilidad detectada o alguna otra razón y por ello impacta directamente al branch *master*, y a *develop* para mantener la consistencia. Al finalizar la corrección (*fix*) se deberán integrar los cambios nuevamente hacia *develop* y *master*. En caso de que exista un *release* abierto, el código también se debe integrar a esos branches para mantener la consistencia de los cambios.

<img src="06CICD.png" width=325>


Podemos observar que se parece mucho a un branch de *release*, salvo que representa una acción no planeada, requiere atención inmediata y se origina desde *master* y no de *develop*.

Es posible ver más detalle de este workflow en el post original de [Vincent Driessen](https://nvie.com/posts/a-successful-git-branching-model/). En la mayor parte de los productos de software de Grupo Financiero Monex se estará utilizando esta estrategia, ampliamente probada y documentada.

Los escenarios descritos anteriormente son descritos de una manera más extendida en la siguiente imagen:

<img src="07CICD.png" width=243>

## Automatización

Colocar aquí detalle de automatización.
