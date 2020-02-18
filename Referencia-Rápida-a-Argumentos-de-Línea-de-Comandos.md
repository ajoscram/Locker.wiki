Esta es solo la lista de argumentos de línea de comando para el casillero. Si desea una explicación más matizada del uso de Locker a través de la línea de comandos, visite [esta página](https://github.com/ajoscram/Locker/wiki/Uso-Mediante-la-L%C3%ADnea-de-Comandos).

**1. `-ui`**

Indica a Locker que abra su interfaz gráfica de usuario. Se puede usar junto con otras combinaciones de comandos para obtener resultados diferentes.

**2. `-new`**

Abre un nuevo archivo.

**3. `-file ruta`**

Abre un archivo para que trabaje con Locker ubicado en `ruta`. Si usa `-new` y` -file` en el mismo comando, entonces `-file` tiene prioridad sobre `-new`.

**4. `-decrypt contraseña encriptador`**

Da a Locker la información que necesita para descifrar un archivo. Necesita un argumento `-file` para funcionar. Tanto la `contraseña` como el `encriptador` **deben** venir en el orden presentado.

**5. `-field llave`**

Obtiene un campo dado su `llave` de un archivo descifrado y copia su valor en el portapapeles. Necesita los argumentos `-file` y` -decrypt` para funcionar.