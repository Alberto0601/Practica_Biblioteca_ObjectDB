ESTE README TAMBIÉN LO PUEDES ENCONTRAR EN EL PROPIO PROYECTO DE LA APP

Utilicé ObjectDB como sistema gestor de BBDD.

Para utilizar ObjectDB que es una BBDD pura de objetos tuve que añadir al pom.xml las
dependencias de objectDB, hay otra forma alternativa que es añadir la librería mano 
desde la estructura del proyecto.

Algún fallo a tener en cuenta para alguien que no haya tocado nunca una BBDD con ObjectDB:

- En el main tuve que cerrar los recursos del EntityManagerFactory y EntityManager con 
try-catch-finally porque ObjectDB no permite usar el try with resources. Lo intenté pero 
no iba.


La estructura que seguí para hacer el proyecto fue:

- Una clase Libro que sería el equivalente a una tabla en una BBDD relacional.

PD: para que la clase la reconozca como BBDD tienes que usar los decoradores de JPA como
@Entity o @Id

- Un main que tiene todos los métodos necesarios para las transacciones y además un menú 
que llama a dichos métodos

- Modificar el pom.xml con las dependencias de ObjectDB. Es la forma más cómoda y sencilla

- Crear la carpeta META-INF y dentro suya el persistence.xml 

PD3: OJO, crear esto es importante porque el nombre que pongas dentro del campo
persistence-unit name del persistence.xml es el que vas a tener que llamar luego cuando crees
el EntityManagerFactory en el main

-----------------------------------------------------------------------------------------------

WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::allocateMemory has been called by com.objectdb.o.OSH (file:/C:/Users/aniet/.m2/repository/com/objectdb/objectdb/2.9.6/objectdb-2.9.6.jar)
WARNING: Please consider reporting this to the maintainers of class com.objectdb.o.OSH
WARNING: sun.misc.Unsafe::allocateMemory will be removed in a future release

Estos avisos en rojo aparecen cuando ejecutas la aplicación pero vienen del propio ObjectDB
y no influyen en nada de la ejecución. Lo investigué

POR ÚLTIMO PERO NO MENOS IMPORTANTE los datos en ObjectDB se guardan en la carpeta db del proyecto
más concretamente en el archivo .odb que tiene dentro la carpeta. Igualmente con el método listar se puede ver
perfectamente que hay persistencia a la hora de insertar, modificar y eliminar.
