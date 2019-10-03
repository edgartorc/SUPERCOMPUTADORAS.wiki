Muchachos buenas tardes teniendo en cuenta el archivo Supercomputadoras_basadas_en_clusters_de_PCs y el punto 1.4 dentro del mismo documento, pienso que nos podemos guiar para realizar el proyecto y de paso guiarnos para realizar la actividad 2, suponiendo que no se va a realizar virtual.


1.4 La construcción del cluster
En esta sección se presentan brevemente las tareas que se realizaron para la
construcción del cluster. En las secciones siguientes de este informe se tratará estos puntos
con mayor detalle. Las tareas realizadas fueron de diferente tipo y complejidad y pueden
resumirse en las siguientes:
1. Revisión bibliográfica y estudio de las bases de funcionamiento de los clusters.
2. Selección del tipo adecuado para las necesidades del grupo (MOSIX).
3. Selección del equipo mínimo necesario para implementar el cluster elegido.
4. Adquisición y prueba del hardware seleccionado.
5. Instalación de placa de Red adicional en el nodo maestro.
6. Cableado general y puesta a punto de la conexión del servidor a la red local de la FIUNER.
7. Instalación y conexión de los nodos mediante un Switch.
8. Instalación del sistema operativo Linux en ambas PCs
9. Instalación del núcleo del sistema MOSIX en ambas PCs
10. Configuración de todos los servicios y protocolos de red necesarios.
11. Configuración y puesta a punto del MOSIX
12. Instalación y puesta a punto del MPI
13. Instalación y puesta a punto del PVM
14. Instalación y puesta a punto del sistema de colas de procesos (PBS).
15. Instalación y puesta a punto del sistema de administración remota (Webmin).
16. Instalación de paquetes, lenguajes y herramientas específicas para cálculo numérico.
17. Prueba del sistema con diferentes aplicaciones (software de redes neuronales, programas
de cálculo pesado, etc.)
18. Instalación de clientes X (entorno gráfico) y SSH para acceso desde las terminales
Windows.
19. Instalación de los servicios para el acceso a través de Internet, desde fuera de la FIUNER.
20. Documentación del proceso (versiones preliminares de este informe)



Términos
** Lenguajes de programación paralela  **
Existen varios lenguajes de programación paralela, sobresaliendo de estos MPI(Message Passing Interface) y PVM(Parallel Virtual Machine), por ser uno de los estándares más aceptados.

* MPI (Message Passing Interface) consiste de una biblioteca estándar para programación paralela en el modelo de intercambio de mensajes. En este estándar se han incluido los aspectos más relevantes de otras bibliotecas de programación paralela.
* PVM (Parallel Virtual Machine) Maneja transparentemente el ruteo de todos los mensajes, conversión de datos y calendarización de tareas a través de una red de arquitecturas incompatibles. Está diseñado para conjuntar recursos de cómputo y proveer a los usuarios de una plataforma paralela para correr sus aplicaciones, independientemente del número de computadoras distintas que utilicen y donde éstas se encuentren localizadas.
* OpenMosix es un parche (patch) al kernel de Linux que proporciona compatibilidad con el estándar de Linux versión 2.4

* Características de OpenMosix
--Pros de OpenMosix:
*No se requieren paquetes extra.
*No son necesarias modificaciones en el código.

--Contras de OpenMosix:
*Es dependiente del kernel.
*No migra todos los procesos siempre, tiene limitaciones de funcionamiento.
Problemas con memoria compartida.

Además los procesos con múltiples threads (hilos) no ganan demasiada eficiencia. Tampoco se obtiene mucha mejora cuando se ejecuta un solo proceso, como por ejemplo un navegador web.

* Administración de máquinas Linux con Webmin
Webmin (webmin.com, paquete webmin), es una herramienta con interfaz web para la administración de sistemas Linux. Consiste en un conjunto de programas CGI escritos en Perl e incluye un servidor web que funciona con SSL (protocolo HTTPS), por lo que permite la administración remota segura de un servidor.

Tiene estructura modular, disponiendo de módulos que permiten administrar gran cantidad de aspectos del sistema: red, servidores, hardware, archivos, etc., siendo su manejo muy intuitivo. Por todo ello, es una herramienta muy utilizada y recomendable para la administración remota segura de máquinas Linux. 

Yeimy Carolina Jimenez.