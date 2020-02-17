Los archivos son la forma en que Locker almacena sus datos (para sorpresa de nadie). Cada entrada en un archivo se llama un **campo**. Los campos constan de dos partes: una **llave** y un **valor**. La llave es el nombre del campo, mientras que el valor es el contenido que desea ocultar. Por ejemplo, si quiero almacenar mi contraseña de Skype `gatitos!`, `Skype` sería mi clave y y `gatitos!` mi valor. Los campos se almacenan en archivos línea por línea, así:

```
Skype	gatitos!
Gmail	perritos?
Steam	pug_hermoso
```

Como el salto de línea es necesario para separar los campos, **las llaves o los valores no pueden incluir el caracter de salto de línea** (el que se hace después de presionar Enter en su teclado). Además, es posible que haya notado el espacio en blanco que separa la clave y el valor en cada campo. Esto se conoce como el caracter de tabulación (el creado después de presionar Tab en su teclado). **Las llaves no deben incluir el caracter de tabulación** por este motivo, pero los valores, por otro lado, no tienen ningún problema.

Finalmente, hay una última pieza en un archivo: los **chequeos**. Estos son una forma de comprobar si al descifrar un archivo se recupera el archivo que creó originalmente. Como usuario, no necesita preocuparse por crear la verificación de archivos, se crean automáticamente cada vez que los guarda. Nuestro archivo anterior con chequeos se vería así:

```
ESTA ES UNA LÍNEA DE CHEQUEO
Skype	gatitos!
Gmail	perritos?
Steam	pug_hermoso
ESTA ES UNA LÍNEA DE CHEQUEO
```

En este caso, la primera y la última línea son chequeos, y son el mismo texto (`ESTA ES UNA LÍNEA DE CHEQUEO`). Después de descifrar un archivo, Locker verifica si la primera y la última línea coinciden. Si lo hacen, voilá su archivo fue descifrado correctamente. Si no lo hacen, se le presentará un error. En el ejemplo, el chequeo era solo una cadena de texto legible normal. Cuando guarde un archivo, se generará uno mucho más aleatorio. En resumen,

1. **Las llaves y los valores no deben incluir un salto de línea.**
2. **Las llaves no deben incluir una caracter de tabulación.**
3. **La primera y la última línea de un archivo son chequeos, y deben ser las mismas.**

Una vez que haya creado un archivo, puede moverlo o colocarlo donde desee. Locker coloca automáticamente una extensión `.locker` en los archivos, pero puede darles cualquier extensión que desee antes de guardar.

¡Eso es todo con respecto a archivos! Si está leyendo toda la información de ayuda, continúe con la [página de Encriptadores](https://github.com/ajoscram/Locker/wiki/Encriptadores).