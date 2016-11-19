## SOCKELETOM

### ¿Qué es el Sockeletom?
Sockeletom es una aplicación escrita en lenguaje PHP, devenido framework por su capacidad de asimilar scripts, clases herramientas, aplicaciones, además de una estructura y grupo de clases que brinda como herramientas para el desarrollo de aplicaciones php.Su nombre se compone de las palabras Socket, Esqueleto y Modular (Socket, Skeleton, Modular ), siendo descriptivo de su estructura y forma de gestión, esta aplicación se creó pensando en todo momento en como hacer más fácil la interacción entre scripts, aplicaciones etc sin que estas cumplieran estrictamente con un modelo, estructura u otra forma de diseño; pueden ser escritas en momentos diferentes, por grupos de desarrollo diferentes, con estilos diferentes y con un simple ajuste al Sockeletom pueden interactuar entre ellas.

Su gestión es en forma de ejecución de los scripts, aplicaciones php etc antes mencionados, a los que se les denomina procesos en el ámbito del  Sockeletom; estos procesos tiene una cola de ejecución y ellos mismos pueden lanzar la ejecución de otro proceso, sucediendose estas ejecuciones hasta que se finalice la cola o algún proceso finalice el interprete php. Estos procesos pueden dejar datos en forma segura después de morir el proceso y ser leídos, modificados o eliminados, estos datos, por procesos que se ejecutan posteriormente en la cola de procesos, esto sucede de forma dinámica en objetos contenedores que brinda el Sockeletom para este tipo de intercambio como parte de las herramientas que pone el Sockeletom al servicio de las aplicaciones que hagan uso del framework.

### Inicios 
Sockeletom nace en los años 2006-2007, su nombre inicial fue Esquelemod (Esqueleto Modular),en sus inicios Sockeletom nació como aplicación para gestionar páginas que pudieran conformarse por partes o secciones tan simples como se quisiera, y tantas partes como fuera necesario, la página se ensamblaba con todas estas partes antes mencionadas en el servidor, pero después podían ser accedidas desde el cliente también a nivel de sección sin tener que pedir, refrescar la página en su totalidad. En su desarrollo esta aplicación inicial se convirtió también en una especie de framework pero que de cierta forma restringía las aplicaciones a una estructura de gestión, hasta que fue necesario evolucionar, teniéndose que escribir todo el código desde cero convirtiéndose en el Sockeletom, pasando a ser el Esquelemod un proceso del Sockeletom, con un nuevo nombre "Fundator", y en vías de desarrollo.

### Compatibilidad
Sockeletom está escrito para ejecutarse en php 5.4 o superior; Respecto a scripts, aplicaciones, clases que se quieran utilizar en el ámbito de sus servicios y herramientas, no hay incompatibilidad alguna mientras se ejecuten en php 5.4 o superior.
En cuanto a utilización de scripts, clases etc que no son propios del Sockeletom, este sistema fue escrito pensando también en la reutilización de cuanto código se halla escrito fuera de su ámbito de desarrollo:
- existen los procesos para correr cualquier script o aplicación.
- existen objetos como contenedores y gestionadores de clases y objetos clientes, facilitando la inyección de dependencias entre otras gestiones.
- existen otros objetos como herramientas para la gestión de errores y de datos, utilizando estructuras de datos  y parsers personalizables.        

### Desarrollo      
**Testeo**

El proyecto está necesitado de testeo con herramientas de reputación para este fin, en su desarrollo Sockeletom ha sido testeado pero con herramientas escritas para este fin por su creador.

**Desacoplabilidad**
 
Sockeletom es muy desacoplable, fue creado para gestiones muy modulares y él mismo en su estructura es altamente modular.

**Sobre el Lenguaje**

El tema lenguaje, no el de programación sino el utilizado para nombrar cada clase, propiedad, procedimiento , variable, en el sistema, lo dejo a debate futuro, cuando exista una comunidad de desarrolladores y/o usuarios se decidirá que hacer al respecto; En estos momentos es el español el lenguaje utilizado, ya que es con el que mayor velocidad desarrollan los autores actuales.

**Desarrolladores**
* Nombre: Alain Borrell Castellanos 
  
  email: bcalain@gmail.com 
  
  web: [LinkedIn](https://es.linkedin.com/in/alain-abc) 
* Nombre: Oscar Luis Inguanzo 
  
  email: oscarlim@nauta.cu 
  
            