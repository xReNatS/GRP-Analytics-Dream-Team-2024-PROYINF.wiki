## Concern 1

1.- Identificación de 3 concerns importantes del cliente que impacten atributos de calidad y decisiones de arquitectura:
Desempeño (Performance): El cliente necesita que la aplicación web visualice rápidamente los datos de los archivos DICOM, especialmente cuando se manejan archivos grandes. El procesamiento de la cabecera DICOM y la carga de los datos debe ser eficiente.

Seguridad (Security): Dado que los archivos DICOM contienen datos médicos confidenciales, el cliente prioriza la protección de la información y el cumplimiento de normativas como HIPAA (en caso de estar en un contexto regulado). Debe asegurarse la autenticidad, integridad y privacidad de los datos.

Escalabilidad (Scalability): El cliente anticipa un crecimiento en el número de usuarios y en la cantidad de archivos DICOM que serán manejados por la aplicación, por lo que necesita una solución que pueda escalar sin afectar el rendimiento.

2.- Explicación de los concerns y cómo impactan las decisiones arquitectónicas:
Desempeño: La naturaleza pesada de los archivos DICOM puede afectar la rapidez con la que se procesan y se muestran los datos en la web. Este concern influye en la elección de tecnologías de backend para la lectura de archivos, la capacidad de procesamiento en el servidor, y la manera en que los datos se cargan (carga diferida, fragmentada, etc.). También podría implicar el uso de tecnologías como caching en el servidor o en el navegador para optimizar tiempos de respuesta.

Seguridad: La exposición de datos sensibles en la web introduce riesgos. Se deben tomar decisiones de arquitectura que incluyan encriptación de datos en tránsito y en reposo, autenticación robusta, control de acceso basado en roles, y posiblemente mecanismos de auditoría. Las tecnologías de seguridad como HTTPS, OAuth, y cifrado de archivos serán clave en esta decisión.

Escalabilidad: La arquitectura debe ser diseñada para manejar un aumento en el tráfico y el número de archivos DICOM. Esto podría requerir una arquitectura distribuida con balanceo de carga, utilización de microservicios, y escalabilidad horizontal para garantizar que la aplicación pueda manejar picos de usuarios sin degradación del servicio.

3.- Análisis del diseño y cambios necesarios para abordar los concerns:
Desempeño: Si el diseño actual no incluye técnicas para manejar grandes volúmenes de datos DICOM de manera eficiente (por ejemplo, procesamiento asíncrono, uso de Web Workers en frontend), se podrían observar problemas de lentitud. Para mejorar el desempeño, se podría implementar carga diferida de los archivos DICOM (solo cargar la cabecera al inicio y el contenido bajo demanda) y utilizar caching en el navegador para archivos accedidos con frecuencia.

Seguridad: Si la aplicación no está utilizando una conexión HTTPS o no implementa autenticación robusta, sería vulnerable a ataques. Para mejorar, sería necesario encriptar los archivos DICOM tanto en tránsito como en reposo, implementar autenticación multifactorial y asegurar que se cumpla con normativas de privacidad de datos (HIPAA o GDPR, dependiendo de la jurisdicción).

Escalabilidad: Si el diseño actual no contempla la capacidad de escalar horizontalmente, la aplicación podría fallar bajo una alta carga de usuarios. Sería recomendable utilizar un servicio en la nube con balanceo de carga y escalabilidad automática para ajustarse dinámicamente a los niveles de demanda, así como emplear bases de datos que soporten replicación y sharding para manejar grandes volúmenes de archivos.

4.- Identificación de trade-offs y riesgos asociados:
Desempeño vs. Seguridad: Hay un claro trade-off entre mantener un alto nivel de seguridad y asegurar un buen desempeño. El uso de encriptación fuerte en los datos puede ralentizar el proceso de lectura de los archivos DICOM. Un riesgo asociado es que, si no se maneja correctamente, la seguridad podría afectar la experiencia de usuario, haciéndola lenta, lo que podría frustrar a los usuarios. Sin embargo, descuidar la seguridad para mejorar el desempeño puede traer graves consecuencias legales y de privacidad.

Escalabilidad vs. Complejidad de Arquitectura: El diseño para escalabilidad puede aumentar la complejidad del sistema, lo que requerirá más esfuerzo de mantenimiento y monitoreo. Decisiones como implementar microservicios o desplegar la aplicación en una infraestructura distribuida pueden ser costosas en términos de tiempo y recursos. El riesgo es que una solución demasiado compleja puede ser difícil de manejar para el equipo de desarrollo, lo que puede afectar la agilidad de futuras implementaciones o actualizaciones.

Usabilidad vs. Robustez de Seguridad: Implementar controles de acceso y autenticación fuertes puede complicar la experiencia del usuario, requiriendo múltiples autenticaciones o haciendo el proceso de acceso más engorroso. El riesgo es que, si los usuarios consideran el proceso demasiado complicado, podrían buscar maneras de evadir los controles o abandonar la aplicación.
