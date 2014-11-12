La configuración del plugin se encuentra en el archivo `/plugins/40ServidoresMC/config.yml`, desde ahí se configura todo lo posible

# config.yml
<table>
<tr><th>Key</th><th>Tipo</th><th>Predefinida</th><th>Descripción</th></tr>
<tr><td>debug</td><td>boolean</td><td>false</td><td>Usado para un log más concreto y con más mensajes en caso de errores</td></tr>
<tr><td>clave</td><td>string</td><td>'key'</td><td>La clave privada de tu servidor. Obtenida en la sección 'Mi Servidor' de la Web</td></tr>
<tr><td>broadcast.activado</td><td>boolean</td><td>true</td><td>Retransmitir un mensaje a todo el servidor anunciando que el jugador X ha recibido su premio por votar</td></tr>
<tr><td>broadcast.mensajeBroadcast</td><td>string</td><td>'&aGracias a {0} por votarnos! El ya ha obtenido su premio, usa &2/voto40&a y obten el tuyo'</td><td>Mensaje a retransmitir a todo el servidor. {0} es sustituido por el nombre del jugador votante. (Admite códigos de color)</td></tr>
<tr><td>mensaje</td><td>string</td><td>'&6Gracias por votarnos! Aqui tienes tu premio: '</td><td>Mensaje enviado al jugador cuando valide su voto. (Admite códigos de color)</td></tr>
<tr><td>comandoCustom.activado</td><td>boolean</td><td>true</td><td>Verificar si está activado el modo de ejecutar comandos al validar el plugin</td></tr>
<tr><td>comandoCustom.comandos:</td><td>List<String></td><td>~~ </td><td>Comandos a ejecutar para dar más premio al jugador.{0} es sustituido por el nombre del votante</td></tr>
<tr><td>premioFisico.activado</td><td>boolean</td><td>true</td><td>Verificar si está activado el modo de premiar al jugador con items u objetos</td></tr>
<tr><td>premioFisico.items</td><td>List<int, int(,int)></td><td>~~ </td><td>La id del item del premio, y la cantidad. Se puede añadir un número más que de encantamientos al Item</td></tr>
<tr><td>configVer</td><td>int</td><td>2</td><td>Número de versión dentro de la config. NO cambiar manualmente</td></tr>
</table>
