___
Tags: #challengue #cwes #Lecturadecodigo
___

# Armaxis

## Información General

**- Dificultad:** Armaxis <br>
**- Fecha de resolución:** 21/10/2026 <br>
**- Enlace:** [Armaxis](https://app.hackthebox.com/challenges/Armaxis?tab=play_challenge) <br>

## Listado de Vulnerabilidades Identificadas

- **Fallo de Lógica en el Restablecimiento de Contraseña (Insecure Password Reset):** El sistema valida que el token de recuperación exista de manera aislada, pero **no comprueba si dicho token pertenece realmente al correo electrónico** al que se le desea cambiar la contraseña. Esto permite que un atacante genere un token válido para una cuenta propia y lo reutilice para sobrescribir la contraseña de cualquier otro usuario, como el administrador.

- **Ejecución Remota de Comandos (RCE) / Procesamiento Inseguro en Markdown:** La función encargada de interpretar notas en Markdown utiliza de forma insegura `execSync('curl -s ${url}')` para procesar URLs de imágenes. Esto permite introducir esquemas de archivos locales (como `file:///etc/passwd`) o comandos arbitrarios que el servidor ejecuta directamente a nivel de sistema operativo, logrando la lectura de ficheros confidenciales.
## Enumeración

A continación tendremos dos urls: 

- `http://154.57.164.69:36756/` (Login)

<p align="center">
<img src="images/Armaxisarmaxis users.png" width="600" alt="Resultado de Nmap">
</p>

Antes se tiene que registrar el correo `test@email.htb`. Si llevamos acabo **Forgot password** nos pedirá el email, usaremos `test@email.htb` nos saldrá lo siguiente.

<p align="center">
<img src="images/Armaxis rest pass.png" width="600" alt="Resultado de Nmap">
</p>

- http://154.57.164.69:40593/ (Mail box)

Se puede observar que esta conectado a un correo que es **test@email.htb**

<p align="center">
<img src="images/Armaxis mailbox.png" width="600" alt="Resultado de Nmap">
</p>

Una vez solicitado el cambio de contraseña, nos llegara un correo: 

`Use this token to reset your password: c9ab010c69ec21835f5a87e60d35f979`

<p align="center">
<img src="images/Armaxis token.png" width="600" alt="Resultado de Nmap">
</p>

Este mismo token nos servirá para cambiar la pass del email. (Me lo guardo)

```
c9ab010c69ec21835f5a87e60d35f979
```

A continuación, para llevar acabo este reto tenemos que mirar las siguientes funciones, para comprender la lógica del programa:

File: routes/index.js

Este fragmento de código define un punto de entrada POST (`/reset-password/request`) que gestiona la solicitud inicial de restablecimiento de contraseña. Primero verifica que se haya proporcionado un correo electrónico válido y que el usuario exista en el sistema. A continuación, genera un token criptográfico aleatorio con un tiempo de expiración de una hora, lo almacena vinculado al usuario y le envía un correo electrónico con dicho token para que pueda completar el proceso.

<p align="center">
<img src="images/Armaxis resertpassword.png" width="600" alt="Resultado de Nmap">
</p>

File: routes/index.js

Este fragmento de código procesa la ruta POST (`/reset-password`) para completar el cambio de contraseña exigiendo un token, una nueva contraseña y un correo electrónico. Su vulnerabilidad crítica radica en que, aunque valida que el token exista y busca al usuario por el correo proporcionado, **nunca comprueba si el token pertenece realmente a ese usuario**, permitiendo que un atacante utilice su propio token válido para cambiar la contraseña de cualquier otra cuenta.

<p align="center">
<img src="images/Armaxis resetpassword.png" width="600" alt="Resultado de Nmap">
</p>

File: database.js

Esta función asíncrona, denominada `updateUserPassword`, se encarga de actualizar en la base de datos la contraseña de un usuario específico a partir de su identificador único y la nueva clave. Para lograrlo de forma segura, ejecuta una sentencia SQL parametrizada (`UPDATE users SET password = ? WHERE id = ?`) que previene ataques de inyección SQL mediante el uso de un array de parámetros, y cuenta con un bloque de control de errores para capturar y relanzar cualquier fallo que ocurra durante la ejecución.

<p align="center">
<img src="images/Armaxis updatepassworsd.png" width="600" alt="Resultado de Nmap">
</p>

File: database.js

Esta función asíncrona denominada getPasswordReset consulta la base de datos de forma segura mediante una sentencia SQL parametrizada para buscar un registro en la tabla password_resets que coincida con el token proporcionado y cuyo tiempo de expiración (expires_at) sea superior al momento actual (Date.now()), devolviendo el resultado obtenido o propagando cualquier error capturado en el bloque try...catch.

<p align="center">
<img src="images/Armaxis validacion de token.png" width="600" alt="Resultado de Nmap">
</p>

Una vez comprendido, revisando otra vez el mail observo que el correo viene de `noreply@armaxis.htb` decido cambiar noreply por admin quedaría así: `admin@armaxis.htb` Se comprueba que existe:

<p align="center">
<img src="images/Armaxis admin.png" width="600" alt="Resultado de Nmap">
</p>

## Explotación

Seleccionamos el **forgot password** y escribimos en el apartado email address lo siguiente `admin@armaxis.htb`

<p align="center">
<img src="images/Armaxis password.png" width="600" alt="Resultado de Nmap">
</p>

Como la vulnerabilidad consiste en que no verifica el token que se envió a `admin@armaxis.htb` podemos usar el token que se consiguió en el anteriormente. `c9ab010c69ec21835f5a87e60d35f979`

<p align="center">
<img src="images/Armaxis toeknsda.png" width="600" alt="Resultado de Nmap">
</p>

Una vez cambiado la contraseña, se consigue loguearse con el usuario `admin@armaxis.htb`

<p align="center">
<img src="images/Armaxis wapon.png" width="600" alt="Resultado de Nmap">
</p>

### Enumeración

File: routes/index.js

La primera función corresponde a una ruta `GET` en `/weapons/dispatch` que está protegida por un middleware de autenticación y una validación estricta del rol del usuario. Su propósito principal es comprobar que el usuario posea privilegios de administrador (`role === "admin"`), denegando el acceso con un código 403 si no cumple la condición, y permitiendo renderizar la vista HTML correspondiente en caso contrario. Esta función aplica correctamente controles de acceso basados en roles (RBAC), por lo que cuenta con una buena base de seguridad siempre que el middleware previo valide de forma íntegra la sesión del usuario.

La segunda función define una ruta `POST` en la misma ruta `/weapons/dispatch`, la cual también verifica que el usuario autenticado sea administrador antes de procesar los datos enviados en el cuerpo de la petición (`name`, `price`, `note` y `dispatched_to`). Su principal vulnerabilidad potencial radica en la línea que ejecuta `const parsedNote = parseMarkdown(note);`, ya que si la función `parseMarkdown` no realiza una correcta sanitización del contenido o permite la ejecución/renderizado de etiquetas HTML o JavaScript sin escapar, podría introducir una vulnerabilidad de **Cross-Site Scripting (XSS)** o inyección de código que afectaría a los administradores u otros usuarios que visualicen posteriormente esa nota.

<p align="center">
<img src="images/Armaxis waepons.png" width="600" alt="Resultado de Nmap">
</p>

File: markdown.js

Este fragmento de código define la función `parseMarkdown`, la cual procesa texto mediante la librería `markdown-it` permitiendo etiquetas HTML y buscando sintaxis de imágenes en Markdown para descargar su contenido de forma remota. Su vulnerabilidad crítica radica en el uso inseguro de `execSync('curl -s ${url}')` con la URL extraída, lo que provoca una **vulnerabilidad de ejecución remota de comandos (RCE)** o una inyección de comandos en el sistema operativo si un usuario malintencionado manipula el contenido de la nota para introducir comandos arbitrarios junto a la URL.

<p align="center">
<img src="images/Armaxis md.png" width="600" alt="Resultado de Nmap">
</p>

### Explotación

Llevado a la practica sería:

<p align="center">
<img src="images/Armaxis passwd.png" width="600" alt="Resultado de Nmap">
</p>

Luego, en el apartado **Dispatch** nos aparecerá lo siguiente:

<p align="center">
<img src="images/Armaxis embedded Image.png" width="600" alt="Resultado de Nmap">
</p>

Desde el código fuente observamos una larga cadena en código base 64.

<p align="center">
<img src="images/Armaxis based64.png" width="600" alt="Resultado de Nmap">
</p>

Se realiza el siguiente comando:

```
echo -n "cm9vdDp4OjA6MDpyb290Oi9yb290Oi9iaW4vc2gKYmluOng6MToxOmJpbjovYmluOi9zYmluL25vbG9naW4KZGFlbW9uOng6MjoyOmRhZW1vbjovc2Jpbjovc2Jpbi9ub2xvZ2luCmxwOng6NDo3OmxwOi92YXIvc3Bvb2wvbHBkOi9zYmluL25vbG9naW4Kc3luYzp4OjU6MDpzeW5jOi9zYmluOi9iaW4vc3luYwpzaHV0ZG93bjp4OjY6MDpzaHV0ZG93bjovc2Jpbjovc2Jpbi9zaHV0ZG93bgpoYWx0Ong6NzowOmhhbHQ6L3NiaW46L3NiaW4vaGFsdAptYWlsOng6ODoxMjptYWlsOi92YXIvbWFpbDovc2Jpbi9ub2xvZ2luCm5ld3M6eDo5OjEzOm5ld3M6L3Vzci9saWIvbmV3czovc2Jpbi9ub2xvZ2luCnV1Y3A6eDoxMDoxNDp1dWNwOi92YXIvc3Bvb2wvdXVjcHB1YmxpYzovc2Jpbi9ub2xvZ2luCmNyb246eDoxNjoxNjpjcm9uOi92YXIvc3Bvb2wvY3Jvbjovc2Jpbi9ub2xvZ2luCmZ0cDp4OjIxOjIxOjovdmFyL2xpYi9mdHA6L3NiaW4vbm9sb2dpbgpzc2hkOng6MjI6MjI6c3NoZDovZGV2L251bGw6L3NiaW4vbm9sb2dpbgpnYW1lczp4OjM1OjM1OmdhbWVzOi91c3IvZ2FtZXM6L3NiaW4vbm9sb2dpbgpudHA6eDoxMjM6MTIzOk5UUDovdmFyL2VtcHR5Oi9zYmluL25vbG9naW4KZ3Vlc3Q6eDo0MDU6MTAwOmd1ZXN0Oi9kZXYvbnVsbDovc2Jpbi9ub2xvZ2luCm5vYm9keTp4OjY1NTM0OjY1NTM0Om5vYm9keTovOi9zYmluL25vbG9naW4Kbm9kZTp4OjEwMDA6MTAwMDpMaW51eCBVc2VyLCwsOi9ob21lL25vZGU6L2Jpbi9zaAo=" | base64 -d
```

Se obtiene el archivo **/etc/passwd** del sistema

<p align="center">
<img src="images/Armaxis etcpasss.png" width="600" alt="Resultado de Nmap">
</p>

Obtención de la flag:

<p align="center">
<img src="images/Armaxis flag.png" width="600" alt="Resultado de Nmap">
</p>

Obtenemos la flag en base64

<p align="center">
<img src="images/Armaxis base64d.png" width="600" alt="Resultado de Nmap">
</p>

```
echo -n "SFRCe200cmtkMHduX2J1Z3NfMW5fdGgzX3cxbGQhfQo=" | base64 -d
```

<p align="center">
<img src="images/Armaxis flagasdas.png" width="600" alt="Resultado de Nmap">
</p>

## Conclusión

El desafío _Armaxis_ demuestra cómo la combinación de un fallo de control de acceso lógico en la recuperación de contraseñas —que facilita el secuestro de la cuenta de administrador— y una vulnerabilidad de ejecución de comandos por un procesamiento inadecuado de entradas en Markdown puede comprometer por completo la seguridad de una aplicación. Mediante la explotación encadenada de estas debilidades, fue posible acceder a paneles restringidos de administración, leer archivos sensibles del sistema operativo y obtener finalmente la flag del reto.