## Resumen
En este resumen vamos a describir como se ha llevado a cabo el proyecto de la asignatura de Evolución y Gestión de la Configuración (EGC).
El proyecto  general consiste en integrar varios subsistemas para ofrecer una herramienta de voto online.
Al inicio del curso se propusieron todos los subsistemas que son necesario para llevar acabo la aplicación online de votos. Dando a elegir a cada grupo un subsistema.
Cada subsistema engloba un proyecto ya definido del año anterior, dando a elegir a cada grupo, coger dicho proyecto o realizar uno nuevo desde el principio.
Nuestro grupo a elegido hacerlo desde el principio, ofreciendo al sistema de votación una login para el acceso al sistema y un registro de usuarios. El objetivo principal es integrarnos con los demás subsistemas y hacer funcionar el sistema de votación en su totalidad.
Para lograr dicho objetivo cada grupo con su subsistema deberá comunicarse y coordinarse con otros subsistemas que sean necesarios.
Nuestro grupo de trabajo ha valorado y tomado decisiones tanto internamente cómo con los demás grupos de los demás subsistemas teniendo que establecer procesos y herramientas ya constituidas para crear políticas de trabajo y seguir unas pautas para el desarrollo de nuestro subsistema y para la integración con los demás subsistemas.
Para ello hemos seguido las clases de teoría y las prácticas de la asignatura y además se han aportado herramientas de gestión de código, gestión de incidencias y depuración para desarrollar nuestro subsistema y poder realizar la integración continua con los demás subsistemas.


## Introducción y contexto
Trabajaremos para hacer un portal de las jornadas de EGC a partir de un portal de un congreso que permita tener un sistema de participación para poder votar.
Ref: https://1984.lsi.us.es/wiki-egc/index.php/Lista_de_proyectos_a_realizar_17-18
Para el desarrollo del proyecto hemos llegado a un acuerdo para especificar cada punto importante, basándonos en la documentación proporcionada por los profesores. 
-	Elementos de control: se enumeran los elementos de gestión de la configuración y cómo se va a gestionar la configuración de cada uno de ellos.

-	Entorno de desarrollo: describimos el entorno de desarrollo utilizado, la versión usada y el procedimiento para instalar el sistema para que tenga funcionabilidad con el resto de subsistemas. Hemos usado:

-       Lenguaje/Herramienta: 
** Plugin para Eclipse Neon.3 (4.6.3) de Python 2.7
** Django 1.11, 
** Django REST API
** Sistema de gestión de bibliotecas: pip
** Bibliotecas: MySQL, Django REST API
** Necesita Base de datos: Sí (MySQL)


 
-	Gestión del código fuente: describe cómo gestionamos el código fuente durante el desarrollo del proyecto. Se creó un repositorio  común con subgrupos, uno por cada subsistema para facilitar la integración o el trabajo de cada grupo en común con los demás subsistemas.

-	Gestión de la construcción y de la integración: describe las técnicas de integración continua, principalmente usamos Travis CI para automatizar el trabajo de las tareas.

-	Gestión del cambio, incidencias y depuración: se describen las herramientas y los procesos que se usan y como se usan.

-	Gestión de liberaciones, despliegue y entrega: se describe el procedimiento usado para desplegar en una máquina los subsistemas de forma que estén integrados.

-	Gestión de la variabilidad: se describen los mecanismos usados y los niveles en los que se gestiona la variabilidad.

-	Mapa de herramientas: se describe las herramientas usadas en el nuestro proyecto.


El sistema a desarrollar consta de varios subsistemas que se dividen por cada grupo de clase formado en el aula, éstos son los subsistemas y enlaces a la wiki de la asignatura:
* Equipo de integración general - 17_18 - G2
* Gestión del programa - 17_18 - G2
* Gestión del registro - 17_18 - G2
* Gestión de visualización del programa - 17_18 - G2
* Gestión de integración con redes sociales - 17_18 - G2
* Autenticación - 17_18 - G2
* Administración de votaciones - 17_18 - G2
* Administración de censos - 17_18 - G2
* Cabina de votaciones - 17_18 - G2
* Cabina de telegram - 17_18 - G2
* Almacenamiento de votos - 17_18 - G2
* Recuento de votos - 17_18 - G2
* Visualización de resultados - 17_18 - G2

Nosotros nos encargaremos del subsistema de AUTENTICACIÓN, que consiste en la autenticación de los usuarios para acceder al sistema y poder realizar varias operaciones. 
También somos los encargados de realizar el registro de usuarios para los que no estén registrados en el sistema.


## Descripción del sistema
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto descriptiva como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## Planificación del proyecto
se presentará la planificación del trabajo y qué tareas se han hecho. Haciendo hincapié en el reparto de tareas. Es importante que estén explícitas las iteraciones funcionales que se han realizado por parte de los miembro del equipo. Tenga muy en cuenta lo expresado en la sección 2.2.2 del enunciado del proyecto en cuánto a división de tareas. Recuerde que también entregará el diario del grupo por lo que no es necesario que aquí detalle lo que va en ese entregable.

## Entorno de desarrollo
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo.

# Gestión del cambio, incidencias y depuración
se describirá el proceso de gestión de incidencias, cambio y depuración que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas.

Cuando una incidencia esté relacionada con un commit, señalar el commit dentro de la propia incidencia y viceversa.

## Gestión del código fuente
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo hacer commits: de enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Usage model del repositorio: ¿cómo se gestiona el repositorio?
## Gestión de la construcción e integración continua
se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso de integración continua que usa
* Herramientas está usando para dar soporte a ese proceso
## Gestión de liberaciones, despliegue y entregas
se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso definido para las liberaciones
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables.
## Mapa de herramientas
se dará un esquema de cómo se conectan las herramientas que se usan en el proyecto, qué relaciones tienen o qué relaciones propondría añadir. No olvide explicar bien el mapa de herramientas. Se trata del mapa de herramientas de gestión de la configuración. El mapa de herramientas que se usen para el desarrollo (como bases de datos u otros) no es necesario que aparezca aquí.

## Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega