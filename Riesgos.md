# Riesgos identificados de nuestro proyecto inicial

### **Portabilidad y Accesibilidad** 

Riesgo: El software se desarrolló como un archivo .exe exclusivo para Windows. Esto limita su uso a sistemas operativos Windows y no cumple con los requisitos de una aplicación web que debería ser accesible desde diversos sistemas operativos y dispositivos. Esto afecta la compatibilidad y la satisfacción del cliente, ya que no se puede usar en plataformas diferentes a Windows.

Objetivo afectado: Compatibilidad, accesibilidad y satisfacción del cliente.

* Impacto: Alto → La entrega de un .exe en lugar de una aplicación web significa que el software no es accesible para usuarios de otros sistemas operativos y dispositivos, lo que compromete la funcionalidad y el valor de la aplicación.
* Probabilidad: Alta → Dado que el software fue desarrollado específicamente para Windows, la probabilidad de que los usuarios en otros sistemas operativos enfrenten problemas es alta.
* Medida de mitigación: Corrección del riesgo → Migrar el proyecto a una aplicación web para asegurar que sea accesible desde diversos sistemas operativos y dispositivos, mejorando así la compatibilidad y cumpliendo con los requisitos del cliente.
* Estado del riesgo: Activo y no mitigado → Este riesgo es conocido, pero aún no se han tomado medidas correctivas para migrar el software a una plataforma web.

***

### **Tecnológico** 

Riesgo: Manipulación insegura de datos en los archivos DICOM para agregar comentarios.

Objetivo afectado: Seguridad de datos.

* Impacto: Alto → Al manipular los datos en archivos DICOM puede verse afectada la integridad del archivo y la confidencialidad de la información médica del paciente.
* Probabilidad: Media → Aunque se ha evitado la implementación insegura hasta ahora, cualquier intento futuro podría llevar a fallos críticos.
* Medida de mitigación: Prevención → Investigar y utilizar bibliotecas especializadas para manipular datos DICOM de manera segura, realizando validaciones estrictas antes de guardar comentarios.
* Estado del riesgo: Activo y no mitigado → Este riesgo es conocido, pero aún no se han implementado medidas efectivas para mitigarlo.

***

### **Calidad**

Riesgo: Error al cambiar de archivo DICOM al cerrar la ventana de información.

Objetivo afectado: Funcionalidad del software.

* Impacto: Medio → Este error afecta la experiencia del usuario al cambiar de archivo, lo que puede resultar molesto.
* Probabilidad: Alta → Dado que este problema ocurre cada vez que se cierra la ventana de información y se intenta cambiar de archivo, es altamente probable que suceda.
* Medida de mitigación: Prevención → Realizar pruebas adicionales para identificar y corregir el error, asegurando controles adicionales para el cambio de archivo.
* Estado del riesgo: Activo y no mitigado → Aunque se reconoce el problema, aún no se ha corregido.

***

### **Gestión de Proyecto**

Riesgo: Falta de tiempo suficiente para el desarrollo completo del software.

Objetivo afectado: Cronograma y calidad del proyecto.

* Impacto: Medio → La falta de tiempo puede impedir la implementación completa de todas las funcionalidades deseadas y la realización de pruebas exhaustivas.
* Probabilidad: Alta → La limitación de tiempo ha sido un desafío constante durante el desarrollo del proyecto.
* Medida de mitigación: Reducción de la Probabilidad → Priorizar las funcionalidades clave y ajustar el cronograma para asegurar que el equipo tenga suficiente tiempo para trabajar en el proyecto.
* Estado del riesgo: Activo y mitigado → Se ha reconocido el riesgo y se han tomado medidas para mitigar su impacto.

Los riesgos se encuentran ordenados de la siguiente forma:

* Portabilidad y Accesibilidad (Desarrollo de un .exe en lugar de una aplicación web y problemas de portabilidad) → Riesgo crítico significativo.
* Tecnológico (Manipulación insegura de datos en los archivos DICOM para agregar comentarios) → Riesgo crítico significativo.
* Calidad (Error al cambiar de archivo DICOM al cerrar la ventana de información) → Riesgo significativo pero manejable.
* Gestión de Proyectos (Falta de tiempo suficiente para el desarrollo completo del software) → Riesgo de menor importancia pero que puede ocurrir.
