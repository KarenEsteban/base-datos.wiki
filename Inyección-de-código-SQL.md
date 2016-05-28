
###  **Inyección de código SQL**

La inyección de código SQL es un ataque en el cual se inserta código malicioso en las cadenas que posteriormente se pasan a una instancia de SQL Server para su análisis y ejecución. Todos los procedimientos que generan instrucciones SQL deben revisarse en busca de vulnerabilidades de inyección de código, ya que SQL Server ejecutará todas las consultas recibidas que sean válidas desde el punto de vista sintáctico. Un atacante cualificado y con determinación puede manipular incluso os datos con parámetros.

La forma principal de inyección de código SQL consiste en la inserción directa de código en variables especificadas por el usuario que se concatenan con comandos SQL y se ejecutan. Existe un ataque menos directo que inyecta código dañino en cadenas que están destinadas a almacenarse en una tabla o como metadatos. Cuando las cadenas almacenadas se concatenan posteriormente en un comando SQL dinámico, se ejecuta el código dañino.

El proceso de inyección consiste en finalizar prematuramente una cadena de texto y anexar un nuevo comando. Como el comando insertado puede contener cadenas adicionales que se hayan anexado al mismo antes de su ejecución, el atacante pone fin a la cadena inyectada con una marca de comentario "--". El texto situado a continuación se omite en tiempo de ejecución.


**ANÁLISIS DE INYECCIÓN SQL CRÍTICA EN JOOMLA < 3.2.2**

Una grave vulnerabilidad de inyección SQL que afectaba al gestor de contenidos Joomla!, reportada por killall-9. En esta ocasión, y a diferencia de lo que suele siempre ocurrir, la vulnerabilidad residía en el núcleo de la aplicación y no en módulos o plugins. Por lo que cualquier instalación de Joomla anterior a 3.2.2 es vulnerable por defecto.

Pues bien, ya tenemos más información acerca de la explotación y la causa de la vulnerabilidad, que por tratarse de una inyección SQL, ya se asumía que se trataba de un problema de validación de parámetros.

**INYECCIÓN SQL EN SONY**

Los ataques asociados con Sony son parte de una historia que se remonta a más de tres años atrás. En abril de 2011 alertábamos sobre una intrusión a la plataforma de PlayStation Network en donde se vieron afectados 77 millones de usuarios de este servicio. En este caso que sin duda es uno de los mayores robos de información de la historia, y llegó a afectar más de 1.5 millones de usuarios en Latinoamérica que vieron comprometida la información de sus tarjetas de crédito.

En este caso no se pudo esclarecer quiénes estuvieron detrás del ataque, aunque sí hubo reportes de usuarios que registraron el uso indebido de su información.

Un par de meses después, Sony volvió a estar en el ojo de la polémica cuando el grupo Lulzsec se atribuyó un ataque de inyección SQL que tuvo como objetivo la página de la productora de televisión y cine, Sony Pictures, y tuvo como resultado la filtración de la base de datos completa de más de 1.000.000 de usuarios.

Antes de finalizar el fatídico 2011, se anunció una vulnerabilidad en el firmware 3.73 de la PS3 que permitiría a los usuarios utilizar en la consola aplicaciones de terceros o que no estuvieran debidamente firmadas. Si bien no fue un caso de ataque como los que habían ocurrido meses atrás, volvía a poner a Sony en medio de incidentes de seguridad.
