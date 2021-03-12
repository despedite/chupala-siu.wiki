*Así que decidiste probar ChupalaSIU.* ¡Bienvenid@! Tené en cuenta que el setup puede tardar de 5 a 15 minutos, dependiendo de tu nivel de experiencia - así que recomendaría que hagas el setup o *antes* de que empiecen las inscripciones, o *después*, cuando no encuentres cupos y te encuentres en ese limbo familiar de no saber cuando van a llenarlos.

Esta guía de instalación es comprensiva - no le tengas miedo al tamaño, la mayoría de los pasos tardan poco y nada.

(También que no me responsabilizo por las consecuencias del uso de esta herramienta - pero eso es lingo técnico.)

## Instalar Python

¿Estamos? Joya. Lo primero que vamos a necesitar hacer es **instalar Python**, un lenguaje de programación, en tu computadora. Si estás corriendo Linux o Mac, lo más probable es que ya lo tengas instalado. Si estás corriendo Windows, vamos a tener que instalarlo.

Para comprobar esto, vamos a ir a la *ventana de comandos*. En Windows es presionar Windows + R y escribir "CMD" en la pestaña de Ejecutar, en Mac dirigíte al Finder y debería estar en Aplicaciones > Utilidades > Terminal, en Linux... bueno, en Linux probablemente ya sepas como. Si escribir "python" y presionar enter nos envía una pantalla parecida-similar a esto...

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2019-53-51.png)

¡...tenemos Python instalado! Escribí exit() para salir y sigamos al siguiente paso.

Si no tenemos Python en nuestra computadora, [**seguí una guia de instalación.**](https://tutorial.djangogirls.org/es/python_installation/)

## Instalar dependencias (y el código)

Si todavía no tenes ChupalaSIU, [descargalo acá](https://github.com/despedite/chupala-siu/archive/main.zip). Abrí en la misma carpeta donde está el programa una ventana de comandos, y para instalar las dependencias, escribí `pip install .` para que se instalen todas las dependencias (pedacitos de código de los cuales CSIU depende) necesarias.

En un momento vamos a ejecutar el script - pero antes de eso...

## Modificar variables

Abrí `siu.py` en un editor de texto. (Si no tenés uno, o estás atascad@ con *Bloc de Notas*, ¿podría recomendar [Sublime](https://www.sublimetext.com/)?).

El script depende de ciertas variables para funcionar correctamente, desde la parte que dice `VARIABLES A MODIFICAR` hasta... bueno, `EL CÓDIGO`. Vamos a ir una por una:

- **Path al Webdriver**

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2020-28-59.png)

Un webdriver, resumido, es una aplicación que nos permite abrir un navegador y simular acciones en el vía código. Es, esencialmente, lo que hace que CSIU pueda leer la página web y notificarte de algún cambio en vez de que vos lo tengas que hacer manualmente. [(Más info para nerds)](https://www.selenium.dev/documentation/en/webdriver/)

Descargá el Webdriver apropiado para el navegador que usas - ya sea [Chrome](https://sites.google.com/a/chromium.org/chromedriver/home) o [Firefox](https://github.com/mozilla/geckodriver/releases/tag/v0.29.0) - y dejalos en una carpeta. Preferiblemente, la misma donde está el resto del código. Lo probé solo con Chrome, así que tus resultados pueden diferir. 

En fin - lo que necesitamos acá es el PATH (donde esta guardado ese webdriver en el disco duro). Si estás en Windows, usás Google Chrome y lo guardaste en Descargas, el path se vería algo parecido a `C:\Users\Usuario\Descargas\chromedriver`.

- **Cursos y Comisiones**

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2020-29-05.png)

Esta es la parte más manual: el programa necesita saber los cursos a los que estás interesad@ en unirte, y que horarios (comisiones) te sirven.

Para esto, dirigite a SIU Guaraní manualmente y encontrá el código de la materia a la que te quieras inscribir (debería estar al lado del título). Podés introducir más de una comisión en un curso, en orden de prioridad (un horario te sirve más que otro), poniendolós en una lista.

Digamos que quiero inscribirme a dos comisiones: Matemática I ("00498") y Introducción a Desarrollo de Videojuegos ("01173"). En Matemática me sirven los horarios de la comisión 4 ("498-4-G13"), y si esa no está disponible, la comisión 2 ("498-2-G13"). En Desarrollo de Videojuegos solo me sirve la comisión 3 ("1173-3-G13"). La estructura se vería así:

```python
subjects = {
	"00498": ["498-4-G13", "498-2-G13"],
	"01173": ["1173-3-G13"]
}
```

Si no se entiende la sintáxis, [acá hay una guía.](https://devcode.la/tutoriales/diccionarios-en-python/).

- **Correo electrónico**

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2020-29-42.png)

Esto es opcional - pero recomendado. Podés hacer que se envíe un correo a tu casilla cuando se encuentre un cupo disponible en alguna de tus materias, o cuando se haya creado una nueva comisión.

Para esto, se va a necesitar la dirección de correo a la cual enviar los correos (la tuya), el nombre de usuario y la contraseña de la dirección de correo la cual envía (tiene que ser Gmail). Debido a la sensibilidad de la data que lleva esto, recomiendo altamente crear una dirección de correo exclusivamente para Chupala SIU.

Puede que tengas que activar [aplicaciones poco seguras](https://www.google.com/settings/security/lesssecureapps) en la configuración de Google para la cuenta de correo que envía.

- **URL**

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2020-29-47.png)

La URL del login de tu SIU Guaraní, y la del sitio que muestra todas las inscripciones disponibles. ChupalaSIU solo fué testeado en la versión de SIU Guaraní que usa la Universidad Nacional de Quilmes, así que puede que no funcione igual de bien en otras.

- **Cooldown**

![](https://raw.githubusercontent.com/despedite/chupala-siu/main/wiki/Captura%20de%20pantalla%20de%202021-03-11%2020-29-53.png)

El tiempo que tarda el código de pasar de ṕagina a página. Si tu conexión a internet es mala y te tira errores de timeout, talvez convenga subir este valor.

## Correr el código

Si ya está todo listo - instaladas las dependencias, modificadas las variables - ¡estamos listos para correr el programa! En la misma carpeta donde está siu.py, en la terminal, ejecutá `python siu.py [DNI]`, donde DNI es tu número de documento.

Al correr este código, te va a solicitar la contraseña que uses para loguearte en SIU Guaraní - y si introdujiste las credenciales correctas, el código va a empezar a correr por su cuenta, y revisar todo automáticamente. Minimizá la ventana del navegador, y dejá que el programa haga lo suyo.