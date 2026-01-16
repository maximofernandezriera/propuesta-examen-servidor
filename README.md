# Propuesta de examen de desarrollo en entorno servidor

## Preguntas del Test

1. ¿Cuál es la etiqueta de apertura estándar y recomendada para comenzar un bloque de código PHP según las especificaciones actuales?  
A) <javascript>  
B) <?php  
C) <?  
D) PH>  
2. En el lenguaje PHP, ¿cuál es la forma correcta de definir una variable?  
A) var nombre;  
B) Dim nombre  
C) $nombre  
D) @nombre  
3. ¿Qué instrucción se utiliza habitualmente para imprimir texto o variables directamente en el cuerpo de la página web?  
A) echo  
B) print_line  
C) write  
D) sys.out  
4. ¿Cuál es la diferencia fundamental en el comportamiento de require frente a include cuando el archivo solicitado no existe?  
A) require produce un error fatal (detiene el script), mientras que include solo genera un aviso (warning).  
B) include detiene la ejecución del script y require no.  
C) No existe ninguna diferencia funcional entre ambas.  
D) include solo sirve para archivos locales y require para archivos remotos.  
5. En una arquitectura Web, ¿en qué lugar exacto se procesa y ejecuta el código escrito en PHP?  
A) En el navegador del usuario (cliente).  
B) En el servidor web donde está alojada la aplicación.  
C) Directamente en el motor de la base de datos.  
D) En el sistema operativo local del cliente antes de enviar la petición.  
6. ¿Qué array superglobal se debe consultar para obtener los datos enviados desde un formulario HTML que utiliza el método "POST"?  
A) $_GET  
B) $_SERVER  
C) $_POST  
D) $_REQUEST  
7. ¿Cuál es el operador utilizado en PHP para realizar la concatenación de dos o más cadenas de texto?  
A) El signo más (+)  
B) El signo ampersand (&)  
C) El carácter punto (.)  
D) La coma (,)  
8. ¿Qué función nativa de PHP devuelve el número total de caracteres (longitud) de una cadena de texto?  
A) str_len()  
B) length()  
C) strlen()  
D) count()  
9. Para utilizar una variable definida en el ámbito global dentro de una función, ¿qué palabra clave debemos emplear?  
A) Se hereda automáticamente sin hacer nada.  
B) La palabra clave global seguida del nombre de la variable.  
C) No es posible acceder a variables globales desde funciones.  
D) Usando el prefijo @global.  
10. ¿Cuál es la función necesaria para iniciar o reanudar una sesión de usuario en el servidor?  
A) session_start();  
B) init_session();  
C) start_session();  
D) $_SESSION['start'] = true;  
11. ¿Dónde se almacenan físicamente las cookies creadas por una aplicación web?  
A) En una carpeta temporal dentro del servidor.  
B) En el navegador o disco duro del equipo cliente.  
C) En una tabla especial de la base de datos.  
D) En la memoria caché del servidor web.  
12. ¿Cuál es la función correcta para enviar una nueva cookie al navegador del cliente?  
A) make_cookie()  
B) setcookie()  
C) Asignando un valor a $_COOKIE[]  
D) createCookie()  
13. ¿Qué función se considera el estándar actual para encriptar contraseñas de forma segura en PHP?  
A) md5()  
B) sha1()  
C) password_hash()  
D) base64_encode()  
14. ¿Qué representan las siglas PDO dentro del ecosistema de bases de datos en PHP?  
A) PHP Database Object  
B) PHP Data Objects  
C) Process Data Object  
D) Public Data Output  
15. ¿Cuál es la ventaja principal de utilizar "Prepared Statements" (sentencias preparadas) en nuestras consultas SQL?  
A) Hacen que el código sea más corto de escribir.  
B) Protegen la aplicación contra ataques de Inyección SQL.  
C) Permiten conectar a la base de datos sin necesidad de usuario.  
D) Cierran la conexión automáticamente tras la consulta.  
16. En Programación Orientada a Objetos, ¿cómo se accede a una propiedad de la clase desde un método de la propia clase?  
A) this.propiedad  
B) $this->propiedad  
C) self::propiedad  
D) $propiedad  
17. ¿Qué palabra clave se utiliza para implementar la herencia entre una clase hija y una clase padre?  
A) implements  
B) inherits  
C) extends  
D) super  
18. ¿Cuáles son los tres componentes que separa el patrón de diseño MVC?  
A) Modelo, Vista y Controlador.  
B) Módulo, Ventana y Código.  
C) Método, Variable y Constante.  
D) Modelo, Vista y Comando.  
19. ¿Cuál es la herramienta estándar para la gestión de dependencias y librerías externas en proyectos PHP?  
A) NPM  
B) Composer  
C) Pip  
D) Maven  
20. En el framework Laravel, ¿cuál es el comando de la interfaz de línea de comandos (Artisan) para crear un controlador?  
A) php artisan make:controller  
B) php artisan new:controller  
C) php artisan create:controller  
D) php artisan generate:controller
---
### Respuestas
Pregunta	Respuesta Correcta
1	B (<?php)
2	C ($nombre)
3	A (echo)
4	A (require detiene el script)
5	B (Servidor web)
6	C ($_POST)
7	C (El punto)
8	C (strlen)
9	B (global)
10	A (session_start)
11	B (Navegador del cliente)
12	B (setcookie)
13	C (password_hash)
14	B (PHP Data Objects)
15	B (Evitan Inyección SQL)
16	B ($this->propiedad)
17	C (extends)
18	A (Modelo, Vista y Controlador)
19	B (Composer)
20	A (make:controller)
