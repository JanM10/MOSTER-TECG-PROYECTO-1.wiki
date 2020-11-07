Nota: Las ventanas VentanaJuegoCliente y VentanaJuegoHost poseen exactamente el mismo código, la única diferencia es el número de puertos, por lo tanto solo vamos a dar los detalles de una para no tener que repetirlo.

VentanaJuegoCliente  parte 1:
1. Se crea la Clase VentanaJuegoCliente que extiende de javax.swingJframe.
2. Se crean las componentes, al giual que el hilo.
3. Se establece el servidor.
4. Se crea la variable privada initComponent, que a su vez crea los botones de enviar, al igual que el espacio destinado para la vida.


VentanaJuegoCliente  parte 2:
1. Se crean los espacios para los Jlabel de texto y el botón de enviar.
2. Se definen los lugares específicos en donde se van a ubicar la vida, el botón de enviar, el maná actual que el jugador posee además del puerto.


VentanaJuegoCliente parte 3, 4 y 5:
1. Se autogenera el código ya que fue creado en NetBeans debido a la facilidad que este nos brinda para crear interfaces graficas; el código describe la posición exacta de cada JLabel, JButon y JText, además el tamaño de letra, Font que se utilizó y el mensaje escrito adentro en caso de tener alguno. 

VentanaJuegoCliente parte 6:
1. En esta venta se le asigna la vida al jugador al igual que su maná, se establece que cunado la vida llegue a 0 este perderá, y que el máximo de maná que este puede poseer es 1000. Cada ronda que pase el jugador obtiene 25% de mana y en caso de tener el maná al máximo este no seguirá aumentando. 


Ventana Inicio 1:
1. Se crea la clase VentanaInicio que extiende de javax.swing.Jframe.
2. Se describen los componentes iniciales como el botón del host y del cliente, además de Jlabel.


Clase Servidor:
Se declaran las variables, se hace la extensión de observable al igual que el impleents de runnable.
Se define un server socket y un puerto el cual va dentro de este, además un DataInputStream el cual acepta los mensajes que se le envíen.
Se hace un try and catch por si el código tira un erro que el catch lo detecte o lo "atrape", este try and catch es en caso de que el Cliente o el Host aun no se haya conectado.

Clase Cliente:
Se declaran las variables, se hace la extensión de observable al igual que el implements de runnable.
Se define un Ip que en este caso será el local y un puerto especifico que va a estar a la escucha.
Se hace un try and catch por si el código tira un error que el catch lo detecte o lo "atrape", este try and catch es en caso de que el Cliente o el Host aun no se haya conectado.

Clase Nodo
Se define la Clase NodoDOble:
se define el la varibale public int dato, además del del constructor para cundo aún no hay nodos. Por otra parte está el constructor pra ya existen nodos.

Clase App:
Se importan las bibliotecas java.io.File, al igual que la de IOException, además de org.codehaus.jackson.map.ObjectMapper, org.codehaus.jackson.JsonParseException, org.codehaus.jackson.map.JsonMappingException, estas tres últimas tienen la función de recorrer el código y a la vez leerlo. La función principal de esta clase es leer el documento JSON y pasarlo a un objeto, haciendo que el programa lea y cree un array, lo siguiente es que el programa lee el archivo JSON e imprime en la consola esos mismos datos pero ya en objetos para ponerlos en la pila y así poder seguir con utilizar estas cartas dentro del juego.
