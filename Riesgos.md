# Riesgos identificados de nuestro proyecto inicial

### **Portabilidad** 

Al ser un programa de escritorio que fue planificado y desarrollado para el sistema operativo especifico de Windows, por lo que, si el cliente utilizará un sistema operativo diferente, el cliente sería incapaz de utilizar el software, por tanto no estariamos cumpliendo con los requisitos mínimos de uso, ni la satisfacción del cliente. El impacto como se menciona sería alto, pues si el software no puede ser usado, la aplicación no tien sentido alguno. Ahora la probabilidad de esto, se podria catalogar como media, puesto que el sistema operativo más usado es Windows (alrededor del 70% de los usuarios que ocupan computadores, utilizan Windows como su sistema operativo principal, fuentes [aquí](https://es.statista.com/estadisticas/634540/sistemas-operativos-para-pc-cuota-de-mercado-mundial/)), por lo tanto, se podría catalogar esta situación como un riesgo activo y no mitigado de media-alta exposición. Es por ello, que como mediación a esta problemática, la totalidad del proyecto se migrara a una página web, permitiendo incluso el uso de la aplicación en dispositivos distintos a un Pc.

***

### **Portabilidad** 

Riesgo: Al ser un programa de escritorio desarrollado exclusivamente para Windows, si el cliente utiliza un sistema operativo diferente, no podrá utilizar el software. Esto implica que no se cumplirían los requisitos mínimos de uso ni se alcanzaría la satisfacción del cliente.

Objetivo afectado: Compatibilidad y satisfacción del cliente.

* Impacto: Alto → Si el software no puede ser utilizado en sistemas operativos diferentes a Windows, la aplicación no tiene sentido y no cumpliría con los requisitos del cliente.
* Probabilidad: Media → Aunque Windows es el sistema operativo más usado (alrededor del 70% de los usuarios de PCs), hay una probabilidad de que el cliente pueda usar un sistema operativo diferente.
* Medida de mitigación: Corrección del riesgo → Migrar el proyecto a una aplicación web, lo que permitirá el uso de la aplicación en diversos dispositivos y sistemas operativos, mejorando así la accesibilidad y cumplimiento de requisitos.
* Estado del riesgo: Activo y no mitigado → El riesgo es conocido, y aunque se planea migrar a una solución web, aún no se ha implementado la corrección.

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

* Tecnológico (Desarrollo de un .exe en lugar de una aplicación web) → Riesgo crítico significativo.
* Tecnológico (Manipulación insegura de datos en los archivos DICOM para agregar comentarios) → Riesgo crítico significativo.
* Calidad (Error al cambiar de archivo DICOM al cerrar la ventana de información) → Riesgo significativo pero manejable.
* Gestión de Proyectos (Falta de tiempo suficiente para el desarrollo completo del software) → Riesgo de menor importancia pero que puede ocurrir.
