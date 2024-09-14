## Historia de Usuario 1 (Traspaso a aplicación web):

Como médico usuario del software, quiero que este pueda ser accedido través de una aplicacion web.
Una aplicación web permitira a los usuarios tener un mejor acceso al software, para que 
los usuarios, como médicos y personal, pueda acceder al software desde cualquier dispositivo
con conexión a internet, sin la necesidad de instalaciones locales

* Criterios de aceptación: 

-Dado un médico, este debe poder acceder a través de un navegador web desde un computador.

-Los usuarios deben poder acceder a través de aplicaciones móviles.
***
## Historia de usuario 2 (Autentificación):

Como radiólogo , quiero que el acceso a la web requiera autentificación segura mediante usuario y contraseña, para
que solo los médicos y personal autorizado puedan acceder a la aplicación, y que cada 
grupo (médicos, técnicos, cardiólogos) tenga los permisos adecuados para visualizar o procesar imágenes médicas.

* Criterios de aceptación: 

-Dado un medico que ingrese a la app, este debe poder acceder con un usuario y contraseña en una interfaz simple.

-Dado un medico que ingrese a la app, si no logra ingresar después de 5 intentos, la aplicación le mostrara un mensaje
diciendo que espere 5 min, a modo de seguridad.
***
## Historia de usuario 3 (Visualización en tres planos):

Como radiólogo o técnico de imagen, quiero visualizar las imágenes médicas en las tres direcciones ortogonales (axial, sagital y coronal),
para que pueda analizar de manera más precisa y detallada la estructura anatómica del paciente desde diferentes ángulos y profundidades.

* Criterios de aceptación: 

-Dado un usuario de la web, este debe poder seleccionar y alternar entre las vistas individuales de los tres planos.

-Dado un usuario de la web, este debe poder navegar de manera fluida por las diferentes secciones de cada plano.
***
## Historia de usuario 4 (Herramientas de medición anatómica):

Como profesional médico, quiero herramientas para medir dimensiones anatómicas (líneas, polígonos, ángulos) en las imágenes, para que pueda obtener estadísticas básicas como área, perímetro, y ángulos de las regiones de interés, ayudándome a evaluar estructuras anatómicas.

* Criterios de aceptación:

-Dado un usuario que analiza la imagen, la aplicacion debe permitir el uso de herramientas de medición, como lineas para hacer mediciones.

-Si el usuario modifica una medición, el sistema recalcule en tiempo real las estadísticas básicas sin atrasos.
***
## Historia de usuario 5 (Filtros de imagen):

Como radiólogo, quiero herramientas para ajustar el contraste, aplicar un filtro de imagen en negativo y utilizar diferentes mapas de colores,
para que pueda mejorar la visibilidad de las estructuras anatómicas y resaltar áreas específicas que me ayuden en el diagnóstico.

* Criterios de aceptación:

-Dado que el usuario esta viendo una imagen médica, al ajustar los contrastes y brillos, entonces la imagen se debe actualizar en tiempo real.

-Dado un usuario, este pueda seleccionar un filtro de imagen en negativo o cambiar colores.
