## Evaluación desarrollo de pruebas diseñadas en hito 3
____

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