## Evaluación desarrollo de pruebas diseñadas en hito 3

* En el proceso de pruebas que se desarrollo en el hito anterior para el login de la página, se diseñaron casos de prueba para una validación tanto exitosa como errónea. Se realizaron pruebas de usuario con credenciales correctas, verificando que pudieran acceder exitosamente al sistema, y pruebas de usuario con credenciales incorrectas, evitando que este pueda acceder si sus credenciales no son válidas.

* Los resultados de las pruebas fueron exitosos, ya que todas las validaciones funcionaron según lo esperado. El sistema manejó de buena manera los casos de error y éxito.

* Se demostró que la estructura del sistema es correcta para la gestión del flujo de autenticación, teniendo en cuenta los casos de prueba implementados, ya que para mejorar y optimizar la gestión del login se necesitan medidas de seguridad adicionales, como lo es el bloqueo de cuenta luego de 5 intentos y el evitar los usuarios repetidos.

---

## Modificaciones y _rationale_
### Modificaciones realizadas
* **Cambio 1:** Menú de funciones
  * Se cambió la página principal (index) de forma que esta solo permita subir el archivo .dcm y visualizar solo la imagen junto a un menú de opciones a su derecha con la cual se puede seleccionar cuales funciones se quieren aplicar sobre el archivo adjuntado.

* **Cambio 2:** Creación de pestaña específica para la función de ver y buscar datos
  * Se separó la lógica e interfaz para visualizar y buscar los datos contenidos en el archivo DICOM en otra pestaña que contiene únicamente esta función.

### Rationale
* **Cambio 1:** 
  * Este cambio se realizó para poder darle un mayor orden a las funciones creadas y por crear en un futuro, así, teniendo mayor comodidad al evitar poner todo en una misma pestaña y hacerlo más intuitivo para el cliente. Se consideró crear barra superior de navegación pero por simpleza se optó por un menú flotante al lado de la imagen y archivo seleccionado.

* **Cambio 2:**
  * Se creó una pestaña únicamente con la lógica de buscar información en la cabecera DICOM, cuyo objetivo fue dedicar esta función y sus características en un solo sector, así poder modificar y mejorar eventualmente sin estropear o confundir otras secciones del menú.