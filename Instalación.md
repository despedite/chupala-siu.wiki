*Así que decidiste probar ChupalaSIU.* ¡Bienvenid@! Tené en cuenta que el setup puede tardar de 5 a 15 minutos, dependiendo de tu nivel de experiencia - así que recomendaría que hagas el setup o *antes* de que empiecen las inscripciones, o *después*, cuando no encuentres cupos y te encuentres en ese limbo familiar de no saber cuando van a llenarlos.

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

Un webdriver, resumido, es una aplicación que nos permite abrir un navegador y simular acciones en el vía código. Es, esencialmente, lo que hace que CSIU pueda leer la página web y notificarte de algún cambio en vez de que vos lo tengas que hacer manualmente. [(Más info para nerds)](https://www.selenium.dev/documentation/en/webdriver/)

Descargá el Webdriver apropiado para el navegador que usas - ya sea [Chrome](https://sites.google.com/a/chromium.org/chromedriver/home) o [Firefox](https://github.com/mozilla/geckodriver/releases/tag/v0.29.0) - y dejalos en una carpeta. Preferiblemente, la misma donde está el resto del código. Lo probé solo con Chrome, así que tus resultados pueden diferir. 

En fin - lo que necesitamos acá es el PATH (donde esta guardado ese webdriver en el disco duro). Si estás en Windows, usás Google Chrome y lo guardaste en Descargas, el path se vería algo parecido a `C:\Users\Usuario\Descargas\chromedriver`.