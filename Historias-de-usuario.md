## Planning Poker:

Para la estimación del "tamaño" de las siguientes historias de usuario se utilizó una es escala del 1 al 10, siendo 1 una historia de usuario que es simple y que no requiere de mucho tiempo para ser implementada (alrededor de 1 hora o menos), y 10 correspondiendo a una historia de usuario que requiere de mayor planificación dado su grado de complejidad y con ello más tiempo para ser aplicada.

## Historia de Usuario 1 (Traspaso a aplicación web):

Como médico usuario del software, quiero que este pueda ser accedido través de una aplicación web.
Una aplicación web permitirá a los usuarios tener un mejor acceso al software, para que 
los usuarios, como médicos y personal, pueda acceder al software desde cualquier dispositivo
con conexión a internet, sin la necesidad de instalaciones locales

### Criterios de aceptación: 

* Dado un médico, este debe poder acceder a través de un navegador web desde un computador.

* Los usuarios deben poder acceder a través de aplicaciones móviles.

### Nivel de Planning Poker:

*  **Nivel 9**: Al tener que pasar de una aplicación de escritorio a una aplicación web, esto implica aprender frameworks, y en caso de requerirlo, lenguajes de programación, los que requieren de tiempo para ser aprendidos y comprendidos a fin de empezar a adaptar la aplicación. Además al traspasar el código fuente a la aplicación web, ocurren errores y problemas que deben ser resueltos para poder adaptar el software.

***
## Historia de usuario 2 (Autentificación):

Como radiólogo , quiero que el acceso a la web requiera autentificación segura mediante usuario y contraseña, para
que solo los médicos y personal autorizado puedan acceder a la aplicación, y que cada 
grupo (médicos, técnicos, cardiólogos) tenga los permisos adecuados para visualizar o procesar imágenes médicas.

### Criterios de aceptación: 

* Dado un medico que ingrese a la app, este debe poder acceder con un usuario y contraseña en una interfaz simple.

* Dado un medico que ingrese a la app, si no logra ingresar después de 5 intentos, la aplicación le mostrara un mensaje
diciendo que espere 5 min, a modo de seguridad.

### Nivel de Planning Poker:

* **Nivel 5**: El proceso de creación de login es algo con lo que al menos ya hemos trabajado anteriormente, por lo que, no es tan complejo de aplicar, pero requiere de tiempo para el diseño en el frontend e implementación de esta en el backend.

***
## Historia de usuario 3 (Visualización en tres planos):

Como radiólogo o técnico de imagen, quiero visualizar las imágenes médicas en las tres direcciones ortogonales (axial, sagital y coronal),
para que pueda analizar de manera más precisa y detallada la estructura anatómica del paciente desde diferentes ángulos y profundidades.

### Criterios de aceptación: 

* Dado un usuario de la web, este debe poder seleccionar y alternar entre las vistas individuales de los tres planos.

* Dado un usuario de la web, este debe poder navegar de manera fluida por las diferentes secciones de cada plano.

### Nivel de Planning Poker:

* **Nivel 9**: Nuestra aplicación hasta ahora habia soportado visualizar solo una imagen a la vez, por lo que, generar una representación en 3d es un gran salto de complejidad, que de primeras nos va a tomar tiempo de entender y aplicar, lo que conlleva un largo tiempo de aprendizaje y de corrección de errores.

***
## Historia de usuario 4 (Herramientas de medición anatómica):

Como profesional médico, quiero herramientas para medir dimensiones anatómicas (líneas, polígonos, ángulos) en las imágenes, para que pueda obtener estadísticas básicas como área, perímetro, y ángulos de las regiones de interés, ayudándome a evaluar estructuras anatómicas.

### Criterios de aceptación:

* Dado un usuario que analiza la imagen, la aplicación debe permitir el uso de herramientas de medición, como líneas para hacer mediciones.

* Si el usuario modifica una medición, el sistema recalcule en tiempo real las estadísticas básicas sin atrasos.

### Nivel de Planning Poker:

* **Nivel 8**: Al igual que la historia anterior se requiere de un tiempo considerable para poder entender como funciona y se aplica la matemática para las radiografias para posteriormente códificar los distintos requerimientos. 

***
## Historia de usuario 5 (Filtros de imagen):

Como radiólogo, quiero herramientas para ajustar el contraste, aplicar un filtro de imagen en negativo y utilizar diferentes mapas de colores,
para que pueda mejorar la visibilidad de las estructuras anatómicas y resaltar áreas específicas que me ayuden en el diagnóstico.

### Criterios de aceptación:

* Dado que el usuario esta viendo una imagen médica, al ajustar los contrastes y brillos, entonces la imagen se debe actualizar en tiempo real.

* Dado un usuario, este pueda seleccionar un filtro de imagen en negativo o cambiar colores.

### Nivel de Planning Poker:

* **Nivel 9**: Sumandose a las historias anteriores la dificultad radica en la complejidad de aplicar las distintas funciones, buscando que estas sean precisas, útilies y fáciles de usar para el usuario, de modo que la codificación se vuelve más extensa y complicada.
