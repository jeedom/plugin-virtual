# Complemento virtual

El complemento **Virtuel** permite crear dispositivos virtuales y comandos virtuales.

En esta documentación, denominaremos a un dispositivo creado por este complemento como **dispositivo virtual**.

Un equipo virtual puede resultar útil para las siguientes necesidades:

- reunir en un único dispositivo la información y/o las acciones de varios dispositivos físicos o virtuales,
- crear un dispositivo alimentado por una fuente externa en Jeedom *(Zibase, IPX800, etc.)*,
- duplicar un dispositivo para dividirlo en dos, por ejemplo,
- realizar un cálculo con varios valores de los equipos,
- ejecutar múltiples acciones *(macro)*.

>**IMPORTANTE**
>
>No hay que abusar de los entornos virtuales, ya que provocan un consumo excesivo general *(CPU/memoria/swap/disco)*, tiempos de latencia más largos, desgaste de la tarjeta SD, etc. Por lo tanto, ¡bajo NINGÚN CONCEPTO se deben duplicar (todos) los equipos en entornos virtuales sin que sea absolutamente necesario! Las máquinas virtuales son herramientas que deben utilizarse con moderación, únicamente cuando sea necesario.

# Configuración

## Configuración del complemento

Este complemento no requiere ninguna configuración especial y solo hay que activarlo tras la instalación.

## Crear/Actualizar el monitor de Jeedom

Botón que permite crear un dispositivo Jeedom de Internet que te proporcionará información interna sobre Jeedom:

- Para cada complemento que tenga un demonio, un comando sobre el estado del demonio
- Para cada complemento que tenga un demonio, un comando para iniciar el demonio
- Para cada complemento que tenga un demonio, un comando para detenerlo
- Número de actualizaciones disponibles
- Número de mensajes en el centro de mensajes
- versión de Jeedom
- hacer una copia de seguridad
- Iniciar la actualización de Jeedom (y de los complementos)


## Configuración de los dispositivos

Se puede acceder a los dispositivos virtuales desde el menú **Plugins → Programación → Virtual**.

Haz clic en un dispositivo virtual para acceder a su página de configuración:

- **Nombre del dispositivo virtual**: nombre de tu dispositivo virtual.
- **Objeto principal**: indica el objeto principal al que pertenece el equipo,
- **Categoría**: las categorías del equipo *(puede pertenecer a varias categorías)*,
- **Activar**: permite activar el equipo,
- **Visible**: permite que el equipo aparezca en el panel de control.
- **Actualización automática**: Frecuencia de actualización de los comandos de información *(mediante cron; hay un asistente disponible al hacer clic en el signo de interrogación al final de la línea)*.
- **URL de retorno**: es posible modificar el valor de un dato virtual mediante la API (``http://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_VIRTUEL#&plugin=virtual&type=event&id=#CMD_ID#&value=#VALUE#``)
- **Descripción del dispositivo virtual**: te permite describir el dispositivo virtual.

>**CONSEJO**
>
>En cuanto a la **URL de retorno**, asegúrate de añadir ``/jeedom`` después de ``#IP_JEEDOM#`` si es necesario.

En la esquina superior derecha tienes acceso a tres botones, además de los que son comunes a todos los complementos:

- **Expresión**: abre el probador de expresiones para facilitar la configuración de determinados virtuales.
- **Plantilla**: permite crear un dispositivo virtual muy rápidamente seleccionando una plantilla.
- **Importar equipo**: permite duplicar automáticamente un equipo existente como equipo virtual *(para ahorrar tiempo a la hora de dividir un equipo en dos, por ejemplo)*.

# Controles

Al hacer clic en la pestaña **Comandos**, aparecerá la lista de comandos virtuales:

- **ID**: el número de identificación del pedido.
- **Nombre**:
    - **Nombre del comando**: el nombre que se muestra en el panel de control.
    - **Icono**: si procede, el icono que representa el comando.
    - **Comando de información vinculado** *(acciones)*: permite introducir el comando de información de estado vinculado al comando de acción.
- **Tipo**: el tipo y el subtipo,
- **Valor**: permite asignar el valor del comando en función de otro comando, de una clave *(cuando se crea un interruptor virtual)*, de un cálculo, etc.
- **Configuración**:
    - **Valor de retorno de estado** y **Tiempo hasta el retorno de estado** *(información)*: permite indicar que el valor debe volver a ``Y``, ``X minutes`` tras un cambio. Por ejemplo, en el caso de un detector de movimiento que solo emite una señal cuando detecta movimiento, resulta útil configurar ``0`` en valor y ``4`` en tiempo, de modo que, 4 minutos después de detectar un movimiento, el valor del mando vuelva a ``0`` *(si no se han detectado otras desde entonces)*.
    - **Información que hay que actualizar** y **valor de la información** *(acciones)*: permite indicar una orden de información que hay que actualizar al ejecutar la orden y el valor que hay que asignarle.
- **Opciones**:
  - **Mostrar**: permite mostrar el comando en el panel de control.
  - **Registrar**: permite registrar el comando.
  - **Invertir**: permite invertir el valor del comando *(solo info/binario)*.
  - **Mín./Máx.**: límites de los valores del comando *(pueden dejarse en blanco; por defecto, mín.: 0/máx.: 100)*.
  - **Unidad**: unidad del valor del pedido *(puede estar vacía)*.
  - **Lista de valores**: Lista de ``valeur|texte`` separadas por un ``; (point-virgule)`` *(solo acción/lista)*.
- **Acciones**:
    - **Configuración avanzada** *(ruedas dentadas)*: permite visualizar la configuración avanzada del control *(método de registro, widget, etc.)*.
    - **Probar**: permite probar el comando.
    - **Eliminar** *(signo -)*: permite eliminar el comando.

>**INFORMACIÓN**
>
>Cada dispositivo virtual dispone de un comando **Actualizar** que permite forzar la actualización de todos los comandos de información.

# Ejemplos de virtuales

## Interruptor virtual

Para crear un interruptor virtual, hay que añadir dos acciones virtuales de la siguiente manera:

![virtual5](../images/virtual5.png)

A continuación, guarda los cambios y Jeedom añadirá automáticamente el comando de información virtual:

![virtual6](../images/virtual6.png)

Añade «acción» a los comandos ``On`` y ``Off``, el control ``Etat`` (esto permite a Jeedom establecer la conexión con el control de estado).

Para que el widget quede bonito, hay que ocultar el comando de estado:

![virtual7](../images/virtual7.png)

Asigna un widget que gestione la respuesta de estado a los dos comandos de acción; por ejemplo, en este caso, el widget «light». Para ello, haz clic en la ruedecilla dentada situada junto al comando. ``On`` y, en la segunda pestaña, selecciona ``light`` como widget:

![virtual8](../images/virtual8.png)

Guárdalo y haz lo mismo con el comando ``Off``. Y obtendrás un bonito widget que cambiará de estado al hacer clic:

![virtual9](../images/virtual9.png)

## Control deslizante virtual

Para crear un control deslizante virtual, hay que añadir una acción virtual de la siguiente manera:

![virtual12](../images/virtual12.png)

Al igual que hace un momento, tras guardar los cambios, Jeedom creará automáticamente el comando «info»:

![virtual13](../images/virtual13.png)

Y, como se ha mencionado anteriormente, se recomienda vincular la acción al comando de estado y ocultar este último.

## Interruptor de palanca

A continuación te explicamos cómo crear un interruptor de tipo palanca (o pulsador). Para ello, debes crear una acción virtual de este tipo:

![virtual14](../images/virtual14.png)

A continuación, guarda los cambios para que aparezca el comando de estado:

![virtual15](../images/virtual15.png)

Aquí hay que introducir en el valor de la acción de comando ``not(#[...][...][Etat]#)`` *(sustituye por tu propio comando)* y vincula el estado al comando de acción (atención: esta vez no debes ocultar el comando de estado). También hay que pasar el comando info en subtipo binario.

## Múltiples comandos

¡Hacer un cálculo con varios comandos es muy fácil! Solo tienes que crear un comando virtual de tipo ``info/Numérique`` y, en el campo «valor», introduce tus cálculos. El comprobador de expresiones puede ayudarte en este paso a validarlos. Por ejemplo, para calcular la media de dos temperaturas:

![virtual10](../images/virtual10.png)

Hay varios aspectos que hay que tener en cuenta:

- Elegir correctamente el subtipo en función del tipo de información (en este caso, se trata del cálculo de una media, por lo que es un valor numérico),
- Poner paréntesis en los cálculos permite asegurarse del resultado de la operación,
- Colocar correctamente la unidad,
- Marca la casilla para guardar el historial si es necesario.

Aquí veremos cómo crear un comando que apague dos luces. No puede ser más sencillo: basta con crear un comando virtual de tipo ``action/Défaut`` y colocar los dos comandos separados por un ``&&`` :

![virtual11](../images/virtual11.png)

Es imprescindible que el subtipo del comando sea el mismo que los subtipos de los comandos controlados. Por lo tanto, todos los comandos del campo «valor» deben tener el mismo subtipo *(todos «otro», todos «deslizador», todos de tipo «color», etc.)*.

## Respuesta de estado virtual

Cuando se utiliza un dispositivo que no dispone de información de estado y dicho dispositivo se controla únicamente a través de Jeedom, es posible obtener una información de estado virtual. Para ello, hay que crear un dispositivo virtual que recoja los comandos de acción (por ejemplo: Encendido y Apagado) del equipo y que cuente con un comando de información (el estado). A continuación, hay que rellenar la columna «Parámetro» para cada comando de acción, seleccionando el nombre del comando de información (estado) e indicando el valor que debe adoptar.

También se puede imaginar un comando virtual que encienda o apague varias lámparas (acciones separadas por &&) y así obtener un estado de este comando general.
