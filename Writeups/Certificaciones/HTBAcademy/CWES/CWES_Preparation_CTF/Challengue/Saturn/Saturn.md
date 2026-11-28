___
Tags: #challengue #cwes #SSRF
___

# Saturn

## Información General

Saturn corp acaba de lanzar su nuevo servicio de proxy. Según ellos, se han asegurado de que su servicio de proxy no contenga problemas de seguridad, ya que han implementado medidas de seguridad decentes con componentes actualizados.

**- Dificultad:** Fácil <br>
**- Fecha de resolución:** 26/10/2026 <br>
**- Enlace:** [Saturn](https://app.hackthebox.com/challenges/Saturn?tab=play_challenge) <br>

## Listado de Vulnerabilidades Identificadas

- **SSRF (Server-Side Request Forgery)**
    
    - **Descripción principal:** La aplicación web procesa una URL enviada por el usuario a través de un campo de entrada y realiza la petición HTTP real utilizando la función `requests.get(url)`.
    
    - **Impacto:** Permite que el servidor realice solicitudes hacia sí mismo para acceder a rutas internas y restringidas, específicamente al endpoint `/secret` (que solo permite conexiones desde `127.0.0.1:1337`) para leer el archivo `flag.txt`.
    
- **TOCTOU (Time-of-Check to Time-of-Use) y Discrepancia de Analizadores (_Parser Differential_)**
    
    - **Desacoplamiento defensivo:** La validación de seguridad inicial realizada por la librería `safeurl.execute(url)` y la ejecución de la petición con `requests.get(url)` están separadas y emplean analizadores o motores distintos.
    
    - **Ventana de evasión:** Esta diferencia de criterio permite que un atacante engañe al filtro con trucos de sintaxis o redirecciones HTTP (como un servidor intermediario que cambia su comportamiento entre la primera comprobación y el uso real), logrando burlar la seguridad bajo la falsa creencia de que el estado sigue siendo seguro.

## Reconocimiento

HTB nos proporciona lo siguiente **154.57.164.65:43987**

## Enumeración

Se nos proporciona el siguiente sitio web:

<p align="center">
<img src="images/Saturn.png" width="600" alt="Resultado de Nmap">
</p>

Además, tenemos el código fuente del servidor, que está en Flask (Python).

Este es el archivo `app.py`:

Este código de Flask implementa una aplicación web vulnerable a SSRF (Server-Side Request Forgery) diseñada para un desafío de CTF, donde la ruta principal procesa una URL enviada por el usuario validándola supuestamente con la librería `safeurl`, pero luego realiza la petición HTTP real utilizando la entrada original mediante `requests.get(url)`; el objetivo del reto es aprovechar esta brecha para hacer que el servidor se consulte a sí mismo accediendo a la ruta interna `/secret` (la cual solo permite conexiones desde `127.0.0.1:1337`) y así poder extraer el contenido de la bandera almacenada en `flag.txt`.

<p align="center">
<img src="images/Saturn qapp.py.png" width="600" alt="Resultado de Nmap">
</p>

**¿Que es safeurl()?**

`safeurl` es una librería de seguridad diseñada para mitigar ataques de Server-Side Request Forgery (SSRF) mediante la validación y filtrado estricto de las URLs antes de que la aplicación realice una petición, bloqueando por defecto el acceso a recursos locales, internos o privados; la dificultad extra en este desafío radica en que dicha librería actúa como un guardián defensivo que lanza una excepción y aborta si intentas apuntar directamente a `127.0.0.1`, obligándote a descubrir una discrepancia de análisis (_parsing discrepancy_) o un truco de evasión que engañe a la validación de `safeurl` para que dé el visto bueno, permitiendo así que la línea de `requests.get(url)` procese la petición hacia el endpoint secreto.

**¿Qué es la vulnerabilidad TOCTOU (Time-of-Check to Time-of-Use)?**

El **TOCTOU (Time-of-Check to Time-of-Use)** es una vulnerabilidad de condición de carrera que ocurre cuando un programa verifica si un recurso es seguro o válido en un momento determinado (comprobación), pero lo utiliza un instante después (uso), abriendo una diminuta ventana temporal en la que un atacante puede modificarlo. Debido a que el sistema asume que el estado sigue siendo el mismo que aprobó inicialmente sin volver a realizar una validación, termina ejecutando o procesando la versión alterada bajo la falsa creencia de que sigue siendo segura.

Tras saber esto, este desafío presenta esta vulnerabilidad debido a una discrepancia crítica en el analizador (_parser differential_) entre librerías, ya que la aplicación valida la entrada con `safeurl.execute(url)` pero realiza la petición real utilizando exactamente el mismo string en `requests.get(url)`. Te das cuenta de esto al auditar el código y notar que la validación y la ejecución están completamente desacopladas y usan motores diferentes, lo que te permite buscar un truco de sintaxis en la URL que logre engañar a `safeurl` para que la deje pasar, mientras que `requests` la interpreta de otra forma y termina consultando el endpoint interno y privado de la bandera (`127.0.0.1`).

## Explotación

Creamos este servidor intermediario en Flask para burlar la validación estricta de la librería `safeurl` mediante una estrategia de redirección y una condición de carrera lógica: cuando el servidor del desafío realiza la primera petición para comprobar la URL, nuestro script responde de manera inocua (`asdf`) para superar con éxito el filtro defensivo; inmediatamente después, al recibir la segunda petición real de ejecución, el script cambia su estado interno y responde con una redirección HTTP (`redirect`) hacia el endpoint privado y protegido (`http://127.0.0.1:1337/secret`), provocando que la aplicación victima procese el salto de forma automática y exponga la bandera almacenada internamente.

Para lanzar el servidor usaremos el siguiente comando: `python3 solve.py`

<p align="center">
<img src="images/Saturn solve.png" width="600" alt="Resultado de Nmap">
</p>

El comando `ssh -p 443 -R0:localhost:5000 a.pinggy.io` establece una conexión segura mediante el protocolo SSH con el servicio Pinggy, abriendo un túnel inverso que redirige el tráfico que llega al puerto 443 del servidor remoto directamente hacia el puerto 5000 de tu máquina local; esto permite exponer tu aplicación de Flask a internet de forma inmediata, saltándose restricciones de red o cortafuegos al utilizar el puerto estándar HTTPS.

La URL generada:
`https://uwkjo-37-132-194-252.run.pinggy-free.link` y `https://vsnqp-37-132-194-252.free.pinggy.net`

<p align="center">
<img src="images/Saturn url.png" width="600" alt="Resultado de Nmap">
</p>

funciona como una dirección pública y temporal en la web que actúa como un puente directo hacia tu ordenador; gracias a esto, cualquier petición HTTP que el servidor del desafío de Hack The Box envíe a dicha dirección pública llegará al instante a través del túnel a tu script de Flask, permitiendo que este procese la solicitud y responda con la redirección hacia el endpoint interno.

Luego, se usa esta url `https://uwkjo-37-132-194-252.run.pinggy-free.link` para obtener la flag del desafio **HTB{Expl01t1ng_ssrfs_f0r_fun}**

<p align="center">
<img src="images/Saturn flag.png" width="600" alt="Resultado de Nmap">
</p>

## Conclusión

El desafío "Saturn" se completó con éxito aprovechando una vulnerabilidad de SSRF y una condición de carrera TOCTOU originada por la discrepancia de analizadores entre la librería de validación `safeurl` y la función de ejecución `requests.get`, para lo cual se implementó un servidor intermediario en Flask expuesto mediante un túnel con Pinggy que logró burlar el filtro defensivo y acceder al endpoint interno `/secret`.