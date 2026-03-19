# Explica aquí os métodos e variables dos seguintes scripts:

## ConnectionManager.cs

- Variables del Script:

    - *_profileName*: almacena el nombre que el jugador ingresa al iniciar el programa y lo utiliza para identificarlo.

    - *_sessionName*: nombre de la sesión a la que se conecta el jugador.

    - *_maxPlayers = 10*: número máximo de jugadores en la sesión.

    - *_state*: estado de la sesión.

    - *_session*: almacena la sesión creada.

    - *m_NetworkManager*: almacena el componente NetworkManager.

    - *ConnectionState*: registra el estado actual de la conexión y los estados en los que puede estar.

- Métodos del Script:

    - **Awake()**: recoge el NetworkManager, 

    - **OnSessionOwnerPromoted()**: llamada que ocurre cuando el cliente es el dueño de la sesión.

    - **OnClientConnectedCallback()**: llamada que ocurre cuando un cliente se conecta al servidor, e imprime por consola su identificador de sesión junto con el permiso para instanciar el NetworkObject por defecto.

    - **OnGUI()**: dibuja el recuadro de la interfaz solo si el estado de la sesión es diferente de conectado (*Connected*). Si no está conectado, pero tampoco está en proceso de, aparecerán los botones para ingresar el *_profileName* y el *_sessionName*. Si se está conectado, aparecerán los botones y campos para introducir datos, pero no se podrá interactuar con ellos.
    Por último, una vez rellenados los campos, activará el botón que lleva al método **CreateOrJoinSessionAsync()**.

    - **OnDestroy()**: ocurre cuando el objeto se destruye, que es llamado por el ConnectionManager, y desconecta al jugador de la sesión.

    - **CreateOrJoinSessionAsync()**: si el estado de la sesión es *Connecting*, intentará instanciar al nuevo jugador con su *_profileName*, comprobará el nombre de la sesión proporcionado y el máximo de jugadores, para posteriormente conectar al jugador, cambiando su estado a *Connected*.
    en caso de conseguir conectar al jugador, el estado cambiará a *Disconnected* e imprimirá por consola la excepción *e*.

## PlayerCubeController.cs

- El Script se divide en dos clases, una para modificar la interfaz del componente en el inspector y otra para el movimiento.

    - Interfaz del inspector:

        - Variables:

            - *m_Speed*: variable que almacena la propiedad real.

            - *m_ApplyVerticalInputToZAxis*: variable que almacena la propiedad real.
        
        - Métodos: 

            - **OnEnable()**: recoge las propiedades reales *Speed* y *ApplyVerticalInputToZAxis* y las almacena en sus respectivas variables. También activa la clase base *NetworkTransformEditor*.

            - **DisplayPlayerCubeControllerProperties()**: muestra las variables *m_Speed* y *m_ApplyVerticalInputToZAxis* en el inspector.

            - **OnInspectorGUI()**: crea dos desplegables, uno para las variables creadas y otro para las de la clase base; facilitando la organización y visualización en el inspector.

    - Movimiento del jugador: 

        - Variables:

            - *Speed*: define la velocidad de movimiento del GameObject.
            
            - *ApplyVerticalInputToZAxis*: variable que define si el input vertical es aplicado en el eje Y o Z.

            - *m_Motion*: variable que almacena la propiedad real.
        
        - Métodos: 

            - **Update()**: solo se actualizará si el jugador ha sido instanciado y no tiene autoridad. 
            En caso de ser así, establece la variable *m_Motion* a 0, luego recoge en el eje X de la variable el Input "Horizontal", y, dependiendo de la variable *ApplyVerticalInputToZAxis*, el eje Y de *m_Motion* será Y o Z.
            Finalmente, si se está aplicando algún Input que aumente la magnitud de *m_Motion*, entonces se le aplica ese incremento junto con la velocidad (*Speed*) a la transform del GameObject. Este movimiento se estandariza al redimiento de cada dispositivo con el Time.deltaTime.



Explica os compoñentes seguintes do GameObject `NetworkManager`:

## Network Manager
- Es el componente que se encarga de gestionar el sistema de red para videojuegos multijugador. Controla y sincroniza a los clientes que se conectan o desconectan, así como los objetos entre ellos.

## Unity Transport
- Es el componente que gestiona la conexión y envío de datos a través de la red. Define parámetros como el tipo ded Protocolo, el puerto de conexión o el tiempo de inactividad antes de desconectarse del servidor.

## Connection Manager
- Es el componente que gestiona la lógica de la conexión multijugador y la interfaz para conectarse a la misma.

Explica os compoñentes seguintes do Prefab `PlayerCube`:

## Network Object
- Es el componente que permite al jugador responder al servidor e interactuar con los elementos de la red.

## Player Cube Controller
- Es el componente que gestiona el movimiento del objeto según los *inputs* del jugador. Además, modifica la interfaz para 