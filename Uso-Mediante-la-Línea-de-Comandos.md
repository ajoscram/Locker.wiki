> **Esta página asume que tiene algún conocimiento sobre el uso de la línea de comandos.** Si nunca la ha usado, le sugiero que lea [esta página](http://www.falconmasters.com/offtopic/como-utilizar-consola-de-windows) primero como una introducción básica. Si eso suena como una tarea demasiado pesada, puede omitir esta página de la wiki por completo y usar Locker a través de la interfaz gráfica de usuario sin ningún problema. Si ya conoce cómo usar la línea de comandos, continúe.

En primer lugar, puede agregar opcionalmente el directorio de Locker como una variable de entorno. Esto le permitirá fácilmente llamar a `locker` en lugar de tener que especificar la ruta de Locker cada vez. Puede averiguar cómo hacerlo, revise [esta página](https://parzibyte.me/blog/2017/12/21/agregar-directorio-path-windows/). Puede llamar a Locker así:

```
C:\> locker
```

Locker necesita argumentos para funcionar a través de la línea de comando. Para pasarle argumentos simplemente escríbalos separados por espacios después de escribir el nombre del programa. Hay un total de cinco argumentos que Locker puede recibir: `-new` (nuevo),` -file` (archivo), `-decrypt` (descrifrar),` -ui` (interfaz gráfica de usuario) y `-field` (campo). Por ahora usemos `-ui` y` -new`. Su consola debería verse así:

```
C:\> locker -new -ui
```

Cuando ejecuta ese comando, una nueva instancia de Locker debería haberse abierto, y dentro de ella un nuevo archivo. Esto se debe a que el argumento `-ui` le dice a Locker que desea abrir la interfaz gráfica de usuario (o, en otras palabras, la ventana principal de Locker), y `-new` le dice que abra un nuevo archivo. Si incluye otros argumentos y no `-ui`, Locker NO abrirá una sola ventana. Esto se debe a que, por lo general, si estamos usando la línea de comando para abrir Locker, no estamos interesados ​​en la interfaz gráfica de usuario. Para ilustrar mejor este punto, veamos los últimos tres argumentos: `-file`,` -decrypt` y `-field`.

Para usarlos, debemos proporcionarles otros argumentos. Al igual que la forma en que proporcionamos argumentos a Locker, estos argumentos deben proporcionarse con otros argumentos para que funcionen. Para estos próximos pasos necesitará un archivo de Locker, entonces cree uno a través de la interfaz gráfica de usuario y agregue algunos campos. El primer paso es escribir lo que necesitamos para la línea de comando, así:

```
C:\> locker -file
```

Como probablemente podría esperar por el nombre, `-file` necesita una ruta a un archivo para funcionar. Déle la ruta al archivo Locker que creó anteriormente. Su línea de comandos debería verse así:

```
C:\> locker -file C:\Usuarios\Yo\Documentos\archivo.locker
```

Si la ruta contiene espacios, debe encerrarla entre comillas, como esta:

```
C:\> locker -file "C:\Usuarios\Yo\Documentos\Directorio con espacios\archivo con espacios.locker"
```

Si está en el mismo directorio que el archivo `.locker`, no necesita especificar la ruta, de esta manera:

```
C:\> locker -file archivo.locker
```

Ejecútelo. Si no pasó nada, entonces genial! Eso es lo que se supone que debe pasar. Todo lo que ha hecho aquí es darle a Locker la ruta de acceso a un archivo. Recuerde que los archivos deben ser descifrados para leerlos en primer lugar, por lo que Locker no tiene más opción que no hacer nada ya que le ha dado información incompleta.

Para el descifrado se usa el argumento `-decrypt`. A diferencia de `-file`,` -decrypt` en realidad toma dos subargumentos: una **contraseña** y un **nombre de encriptador**. La contraseña y el encriptador **deben** ser los que utilizó anteriormente al crear y cifrar su archivo. También es importante tener en cuenta que estos dos subargumentos **deben** siempre venir en ese orden exacto y ninguno puede omitirse.

Así que continúe y agregue el argumento `-decrypt` a su línea de comando con los argumentos que necesita. Actualmente debería verse más o menos así:

```
C:\> locker -file archivo.locker -decrypt mi_contrasena xor
```

Si la contraseña o el nombre del encriptador tienen espacios, asegúrese de incluirlos entre comillas. Ejecute eso. Y nada de nuevo. ¡Excelente! Así es como debería funcionar (le prometo que no estamos perdiendo el tiempo). 

La razón por la que esta vez no pasó nada es porque Locker tomó su archivo, lo descifró y... ¿y luego qué? ¡No le dijo qué hacer con él! Ahí es donde entra en juego el último comando: `-field`. Si ha descifrado su archivo correctamente, `-field` recibe la llave de un campo que usted proporciona para obtener el valor de ese campo de su archivo y pegarlo en el portapapeles de Windows. Agregue el argumento `-field` y la clave de un campo en ese archivo. Su línea de comando debería verse así:

```
C:\> locker -file archivo.locker -decrypt mi_contrasena xor -field Skype
```

Tanto las contraseñas como las llaves de campo deben usar las mismas mayúsculas que cuando las creó. Esto es por razones de seguridad. Ejecute el comando por última vez. Ahora el valor del campo que especificó debe permanecer en su portapapeles hasta que se agote el tiempo de espera. ¡Hurra! Finalmente ha obtenido un campo a través de la línea de comando en el portapapeles. Como nota al margen, aún puede hacer todo esto y llamar a `-ui`, incluso cuando faltan algunos de estos argumentos.

Lo que sigue es una lista de todas las formas posibles de iniciar Locker con el argumento `-ui` usando nuestro ejemplo anterior:

* Esto abre una nueva instancia de Locker y le pide al usuario la contraseña de inmediato, no es necesario volver a seleccionar el archivo:

```
C:\> locker -ui -file archivo.locker
```

* Esto abre el archivo en una nueva instancia de Locker y lo descifra de inmediato:

```
C:\> locker -ui -file archivo.locker -decrypt mi_contrasena xor
```

* Esto hace lo mismo que antes pero copia el campo indicado en el portapapeles de inmediato:

```
C:\> locker -ui -file archivo.locker -decrypt mi_contrasena xor -field Skype
```

¡Eso es todo! Ahora sabe absolutamente todo lo que necesita sobre Locker. Si alguna vez necesita un repaso de cómo usar cualquiera de estos argumentos, se enumeran por separado en [esta página](https://github.com/ajoscram/Locker/wiki/Referencia-R%C3%A1pida-a-Argumentos-de-L%C3%ADnea-de-Comandos) para referencia rápida. ¡Gracias por leer y por usar Locker ❤️!