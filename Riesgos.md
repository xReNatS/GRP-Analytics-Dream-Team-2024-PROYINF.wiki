# Riesgos identificados de nuestro proyecto inicial

### **Portabilidad** 

Al ser un programa de escritorio que fue planificado y desarrollado para el sistema operativo especifico de Windows, por lo que, si el cliente utilizará un sistema operativo diferente, el cliente sería incapaz de utilizar el software, por tanto no estariamos cumpliendo con los requisitos mínimos de uso, ni la satisfacción del cliente. El impacto como se menciona sería alto, pues si el software no puede ser usado, la aplicación no tien sentido alguno. Ahora la probabilidad de esto, se podria catalogar como media, puesto que el sistema operativo más usado es Windows (alrededor del 70% de los usuarios que ocupan computadores, utilizan Windows como su sistema operativo principal, fuentes [aquí](https://es.statista.com/estadisticas/634540/sistemas-operativos-para-pc-cuota-de-mercado-mundial/)), por lo tanto, se podría catalogar esta situación como un riesgo activo y no mitigado de media-alta exposición. Es por ello, que como mediación a esta problemática, la totalidad del proyecto se migrara a una página web, permitiendo incluso el uso de la aplicación en dispositivos distintos a un Pc.

***

### **Tecnológico** 

Riesgo: Manipulación insegura de datos en los archivos DICOM para agregar comentarios.

Objetivo afectado: Seguridad de datos.

* Impacto: Alto → Al manipular los datos en archivos DICOM puede verse afectada la integridad del archivo y la confidencialidad de la información médica del paciente.
* Probabilidad: Media → Aunque se ha evitado la implementación insegura hasta ahora, cualquier intento futuro podría llevar a fallos críticos.
* Medida de mitigación: Prevención → Investigar y utilizar bibliotecas especializadas para manipular datos DICOM de manera segura, realizando validaciones estrictas antes de guardar comentarios.
* Estado del riesgo: Activo y no mitigado → Este riesgo es conocido, pero aún no se han implementado medidas efectivas para mitigarlo.

***

### **Tecnológico** 

Riesgo: Desarrollo de un .exe en lugar de una aplicación web.

Objetivo afectado: Compatibilidad, accesibilidad y cumplimiento de requisitos del cliente.

* Impacto: Alto → Tener un .exe en lugar de una aplicación web limita el acceso a usuarios de diferentes sistemas operativos y dispositivos, afectando la usabilidad y cumplimiento de los requisitos del cliente.
* Probabilidad: Alta → El riesgo ya se ha materializado, pues se entregó un .exe en el anterior proyecto y ahora debe ser una aplicación web.
* Medida de mitigación: Corrección del riesgo → Rediseñar el software como una aplicación web para cumplir con los requisitos del cliente y mejorar la accesibilidad.
* Estado del riesgo: Activo y no mitigado → Este riesgo está presente y no se han tomado medidas correctivas para alinearse con los requerimientos originales.
Activo y mitigado → Se es consciente del riesgo y se han diseñado planes para trabajar en la aplicación web.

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

* Tecnológico (Desarrollo de un .exe en lugar de una aplicación web) → Riesgo crítico significativo.
* Tecnológico (Manipulación insegura de datos en los archivos DICOM para agregar comentarios) → Riesgo crítico significativo.
* Calidad (Error al cambiar de archivo DICOM al cerrar la ventana de información) → Riesgo significativo pero manejable.
* Gestión de Proyectos (Falta de tiempo suficiente para el desarrollo completo del software) → Riesgo de menor importancia pero que puede ocurrir.
