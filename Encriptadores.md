Los encriptadores son la forma en que Locker cifra y descifra el texto en los archivos. El trabajo de un encriptador es tomar su archivo y codificar (o encriptar) su contenido en un archivo nuevo que sea completamente diferente al anterior. Para asegurarse de que sus archivos no se puedan descifrar fácilmente por medios ilegítimos, los encriptadores usan la contraseña que usted proporciona y los chequeos para hacer su trabajo.

Por lo general, un poco de matemática o uso inteligente de su contraseña es suficiente para mantener su archivo seguro, incluso con contraseñas un tanto malas. Sin embargo, se recomienda utilizar una contraseña larga de al menos 10 caracteres de longitud. Es la única que tendrá que recordar de ahora en adelante, entonces asegure que sea fuerte.

Una vez que haya creado y almacenado su archivo, es posible que desee abrirlo más tarde para usarlo en el futuro (obviamente). En ese caso, deberá proporcionar la misma contraseña que cuando lo guardó. Asegúrese de que su encriptador seleccionado sea el mismo que usó para guardar su archivo, o se le presentará un error ya que el archivo obviamente no puede ser descifrado por un encriptador diferente. Puede seleccionar un encriptador diferente en la opción ** Configuración** > **Cambiar configuración** del menú.

El encriptador **XOR** está seleccionado por defecto. Si no desea encriptar su archivo, hay un encriptador que literalmente no le hace nada. Ni idea de por qué lo usaría, pero se llama **None** en la lista de encriptadores si así lo desea.

¡Y eso es todo con respecto a los encriptadores! Si desea (o le importa) saber cómo funciona cada encriptador en el programa, lea la sección **Algoritmos**, pero en general ahora (con suerte) comprende cómo funciona Locker. Si está leyendo toda la información de ayuda, continúe con la [Página de uso] (https://github.com/ajoscram/Locker/wiki/Uso).

## Algoritmos

Para aquellos que estén interesados ​​en cómo funcionan los algoritmos, lo que sigue es una lista que describe cómo cada encriptador maneja tanto el cifrado como el descifrado:

### 1. None:
   * **Cifrado**: No le hace nada a su archivo y lo almacena con la estructura descrita en la [página de Archivos](https://github.com/ajoscram/Locker/wiki/Archivos). Su contraseña no importa en absoluto.

   * **Descifrado**: Nuevamente no hace nada y lee el archivo. Es importante tener en cuenta que todavía se necesitan chequeos en el archivo.

### 2. XOR:
   * **Cifrado**: Realiza una operación XOR a nivel de bit por carácter. Una vez que llega al final de su contraseña se comienza de nuevo desde el principio, hasta que se hayan modificado todos los caracteres del archivo.

   * **Descifrado**: realiza exactamente el mismo algoritmo que cuando se cifra. Esto se debe a que XOR tiene una propiedad bastante ingeniosa cuando se aplica dos veces con la misma contraseña: devuelve el texto original (también conocido como algoritmo simétrico).