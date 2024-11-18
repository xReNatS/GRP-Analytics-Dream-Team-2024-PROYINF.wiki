## Diseño del plan de pruebas
Para evaluar el rendimiento de la aplicación bajo distintos niveles de carga, se diseñaron tres escenarios de pruebas, las cuales se centraron en el endpoint de login, ubicado en la página principal de la app web, con el fin de simular múltiples usuarios concurrentes iniciando sesión correctamente. Dada la simplicidad del endpoint, el tiempo de respuesta aceptable se definió en 1 segundo (1000 ms).

### Escenarios de prueba:
#### Prueba 1: Carga moderada
* Usuarios concurrentes: 100
* Ramp-up (duración total): 30 segundos
* Loops: 1

#### Prueba 2: Carga alta
* Usuarios concurrentes: 400
* Ramp-up (duración total): 60 segundos
* Loops: 1

#### Prueba 1: Sobrecarga alta y sostenida
* Usuarios concurrentes: 600
* Ramp-up (duración total): 90 segundos
* Loops: 1

## Resultados y análisis
Se presentan los resultados obtenidos para cada prueba, junto a un análisis de los patrones que se lograron observar durante su ejecución.

_**El request del login a estudiar corresponde a "HTTP Request", el resto son dependencias que se requerían para evitar errores de Cookies en el POST del endpoint a estudiar.**_

### Resultados:
#### Prueba 1: 
![100 - 30 AV](https://github.com/user-attachments/assets/9aa2a264-4ec4-4ced-a91e-91cc15507a3b)
#### [Gráfico prueba 1 (100 users - 30 s)](https://github.com/xReNatS/GRP-Analytics-Dream-Team-2024-PROYINF/blob/main/loadtests/Response-Time-Graph-100-30.png)
La prueba comenzó con tiempos de respuesta bajos (360 ms aprox.) y rápidamente alcanzó un pico cercano a los 660 ms. Posteriormente, se estabilizó en torno a los 480 ms, con picos ocasionales que llegaron a los 540-600 ms.  
El sistema manejó la carga moderada con tiempos de respuesta consistentes y debajo del umbral de 1 segundo.

#### Prueba 2:
![400 - 60 AV](https://github.com/user-attachments/assets/cf1c091e-f16f-4e93-95c8-609988ae329b)
#### [Gráfico prueba 2 (400 users - 60 s)](https://github.com/xReNatS/GRP-Analytics-Dream-Team-2024-PROYINF/blob/main/loadtests/Response%20Time%20Graph%20400%20-%2060.png)
Los tiempos iniciales (500 ms aprox.) se estabilizaron entre 400 y 600 ms tras el pico inicial (900 ms). Sin embargo, a la mitad de la prueba, los picos comenzaron a superar los 800 ms y en algunos casos sobrepasaron el umbral de 1 segundo, alcanzando hasta 1033 ms.  
Bajo una carga alta el sistema mostró signos de estrés, aunque mantuvo el rendimiento aceptable en la mayoría de las solicitudes. Los picos ocasionales indican posibles áreas de mejora.

#### Prueba 3:
![600 - 90 AV](https://github.com/user-attachments/assets/cea7f1b0-f858-4421-b24c-2f688bab9b07)
#### [Gráfico prueba 3 (600 users - 90 s)](https://github.com/xReNatS/GRP-Analytics-Dream-Team-2024-PROYINF/blob/main/loadtests/Response%20Time%20Graph%20600%20-%2090.png)
Al inicio, los tiempos fueron bajos (200 ms aprox.) pero rápidamente alcanzaron un rango de 400-600 ms. A la mitad de la prueba, los tiempos comenzaron a superar consistentemente los 1000 ms con picos máximos de hasta 1200 ms. En los últimos segundos de ejecución, los tiempos fluctuaron entre 600 y 1000 ms, con picos puntuales.  
El sistema alcanzó su punto de saturación durante esta prueba, mostrando tiempos de respuesta superiores a 1 segundo en múltiples ocasiones, marcando el límite actual del sistema.

### Razones sobre los resultados esperados/obtenidos

#### Prueba 1 (100 users - 30 s):
El sistema mantuvo los tiempos de respuesta promedio por debajo de los 500 ms, con un máximo de 694 ms, cumpliendo con el umbral de 1 segundo.

Una carga de 100 usuarios concurrentes es manejable para el sistema actual, dado que el endpoint login es ligero y no requiere operaciones complejas en el backend. Además, la arquitectura actual del servidor es adecuada para manejar este nivel de concurrencia sin afectar al rendimiento.

#### Prueba 2 (400 users - 60 s):
Aunque la mayoría de las solicitudes mantuvieron tiempos de respuesta entre 400 y 600 ms, algunos picos superaron los 1000 ms hacia la mitad de la prueba.  
Inicialmente, el sistema manejó bien la carga, indicando que el backend y los recursos del servidor pueden manejar solicitudes concurrentes hasta cierto punto. Sin embargo, a medida que aumentó la carga y se estabilizó en 400 usuarios concurrentes, el servidor comenzó a experimentar retrasos ocasionales, probablemente debido a conexiones máximas alcanzadas o limitaciones de hardware/base de datos.

#### Prueba 3 (600 users - 90 s):
Durante esta prueba, los tiempos de respuesta superaron consistentemente 1 segundo en la segunda mitad de la ejecución, con picos de hasta 1200 ms.

El sistema alcanzó su punto de saturación bajo esta carga extrema debido a sobrecarga en la base de datos, uso sobrecargado de los recursos del servidor y manejo de la concurrencia