**Historias de Usuario**

1) Como usuario, quiero controlar el auto desde la computadora.

Tarea: Se debe crear un programa en la IDE de arduino para permitirle al esp8266 conectarse a una red Wifi y crear un servidor TCP, este se mantendrá a la espera de datos enviados desde un cliente en el computador creado con Python.

2) Como usuario, quiero que el auto pueda moverse a diferentes velocidades y en todas las direcciones.
3) Como usuario, quiero que el auto me informe sobre el estado de sus baterías y la cantidad de luz en el entorno.
4) Como usuario, quiero poder controlar las luces delanteras, traseras y direccionales del auto.

Tarea: Implementar las funciones que controlaran los diferentes pines del NodeMCU en base a los datos recibidos del cliente.

5) Como administrador, quiero que el auto encienda una luz neón cuando este conectado a una red WiFi, para así tener información de su estado de conexión.

Tarea: Implementar el código para que se enciendan las luces de neón luego de que el auto se conecte a una red WiFi.

6) Como administrador, quiero que el usuario se comunique con el carro por medio de ciertos comandos predefinidos desde la consola de Python.

Tarea: Agregar las diferentes acciones que realizara el programa cliente de Python dependiendo de los inputs del usuario.

7) Como desarrollador, quiero una función que reciba una  lista de 8 bits (ej. [1,0,1,1,1,0,0,1]) y me retorne su valor en decimal, para controlar más fácilmente las luces del auto.

Tarea: Desarrollar una función que convierta un lista de 1 byte a un número decimal.

8) Como usuario, quiero que el auto realice ciertos movimientos de forma automática.

Tarea: Implementar las funciones  en Arduino encargadas de ejecutar los movimientos automáticos que debe realizar el auto.

9) Como administrador, quiero que el esp8266 se conecte siempre a una ip predefinida.

Tarea: Modificar el código del esp8266 para que siempre se conecte a una ip fija.