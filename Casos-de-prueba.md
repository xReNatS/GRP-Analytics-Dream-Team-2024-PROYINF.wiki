## Enpoints seleccionados y operativos
- Autenticación de usuario
- Manejo de intento fallido

En ambos endpoints se prefiere el uso del método POST sobre el GET debido a la sensibilidad de los datos enviados, asegurando una mayor seguridad al no hacerlo mediante URL, además que es el método más adecuado para manejar solicitudes que cambien el estado del servidor, como viene siendo el inicio de sesión en este caso.

## Autenticación de usuario
**Función:** Verificar si el sistema permite la autenticación correcta ante un usuario válido y el rechazo ante uno inválido.

**Escenario 1: Autenticación exitosa**
- Input: Usuario y contraseña válidos
- Salida esperada: Acceso permitido (código HTTP 200 o 302)
- Contexto de ejecución: Usuario médico con los permisos correspondientes

**Escenario 2: Autenticación fallida**
- Input: Usuario o contraseña inválidos
- Salida esperada: Acceso denegado (código HTTP 401 o 403)
- Contexto de ejecución: Usuario aún no registrado o contraseña erronea.

***

## Control de intentos fallidos
**Función:** Verificar si el sistema bloquea un usuario ante 5 intentos fallidos.

**Escenario 1: Intentos fallidos excedidos**
- Input: Usuario realiza 5 intentos fallidos de inicio de sesión
- Salida esperada: Acceso denegado y mensaje de bloqueo por 5 minutos (código HTTP 403)
- Contexto de ejecución: Usuario aún no registrado o contraseña errónea intentando ingresar varias veces

**Escenario 2: Inicio de sesión después del bloqueo**
- Input: Usuario intenta iniciar sesión después de esperar los 5 minutos de bloqueo
- Salida esperada: Acceso válido (código HTTP 200 o 302) o denegado (código HTTP 401 o 403)
- Contexto de ejecución: Usuario desbloqueado tras el tiempo de espera dado.

***

## Validación de archivos DICOM
**Función:** Verificar si el sistema recibe y muestra un archivo DICOM de forma correcta, y rechaza el archivo en caso de no serlo.

**Escenario 1: Lectura correcta del archivo DICOM**
- Input: Usuario selecciona un archivo DICOM y oprime la opción subir.
- Salida esperada: Muestra la información de la cabecera del archivo, incluyendo a la imagen.
- Contexto de ejecución: Usuario médico queriendo visualizar el archivo.

**Escenario 2: Lectura de otro archivo**
- Input: Usuario selecciona un archivo distinto al DICOM y oprime la opción subir.
- Salida esperada: Muestra un mensaje que indica que la lectura del archivo ha sido fallida.
- Contexto de ejecución: Usuario médico queriendo visualizar un archivo distinto al DICOM.

***