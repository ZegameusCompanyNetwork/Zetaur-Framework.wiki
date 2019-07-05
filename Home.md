# Bienvenidos a la wiki de Consola básica con comandos

Esta consola está escrita en C#, solo es de uso formativo, no tiene ninguna utilidad **DE MOMENTO**.

La estructura del programa es muy simple:
* El archivo **Program.cs** es el primero en iniciarse y en el nos encontramos con una llamada al archivo **Startup.cs**.
* El código para ello es: `Startup init = new Startup(); init.Sec_init();`, Con esto llamamos al método _`Sec_init`_ alojado en la clase Startup al cual hemos denominado _`init`_.
* Hecho lo anterior la consola ejecutara el código del archivo anteriormente mencionado.
* En el archivo **Startup.cs** declaramos una cadena de texto invariable con `const string line = "(c) Zegameus Company Network Records\nConsola de Prueba."`, donde **_line_** es el nombre de la constante, y el valor entre comillas es el texto de la constante (`\n` es para realizar un salto de línea).
* Después realizamos un `Console.WriteLine(line);` para imprimir en pantalla el texto de la constante.
* Luego hacemos lo mismo que en el paso 2, `Comandos cmd = new Comandos(); cmd.Comand();`, llamamos al archivo **Comandos** al cual denominamos _`cmd`_ y a su vez iniciamos el método _`Comand`_
* Dentro de **Comandos.cs** encontramos el método _`Comand`_ con unos cuantos _else if_ que comprobaran el valor de la variable de tipo _string `Cmd`_ (está es definida por el usuario con `string Cmd = Console.ReadLine();`)

## Y eso es todo amigos!!

© Zegameus Company Network Records® 2019
