# Prueba de Concepto de F5 app


## Diagrama de Casos de Uso

![Diagrama_Casos_de_Uso](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/Diagrama%20de%20Casos%20de%20Uso%20PoC.jpg)
    
## Casos de Uso

* ### Pantalla Principal:
El usuario ingresa a la pantalla principal (sin Login), y visualiza una lista de jugadores disponibles.


* ### "Anotarse" a la lista:
El usuario puede "Anotar" jugadores de la lista de "disponibles" hasta llegar a 10.


* ### "Bajarse" de la lista
El usuario puede "Bajar" jugadores de la lista de "confirmados".
     

* ### Confirmar Partido
El usuario puede puede "confirmar el partido" presionando un botón, que se dibuja cuando la lista de "jugadores confirmados" llega a 10.  Una vez que se confirma el partido, ya no se pueden realizar cambios.
    
    
## User Stories

* Como usuario administrador, ingreso a la aplicación (sin login) y ver la lista de jugadores "disponibles".
* Como usuario administrador, deseo "Anotar" jugadores a la lista de "confirmados".
* Como usuario administrador, deseo "Bajar" jugadores de la lista de "confirmados".
* Como usuario administrador, deseo que al agregar al décimo jugador a la lista de "confirmados" un cartel me avise que ya se puede jugar el partido.
* Como usuario administrador, deseo que haya una validación que no permita agregar mas jugadores a la lista de "confirmados" cuando ya hay diez.
* Como usuario administrador, deseo que se pueda confirmar el partido, para "cerrar" la lista y que no se permitan más cambios.      
    
     
&nbsp;
## Descripción detallada de las tareas desprendidas de las User Stories para PoC
    
El usuario administrador ingresa a la aplicación (sin login) y se carga en la pantalla la lista de jugadores "disponibles".  Esto se hace en el componente **_PlayerList_** utilizando una función nativa de React _componentWillMount()_, en donde se llama a **_PlayerService.js_**, que invoca con un GET, al endpoint **_/getAllPlayers_** . El _Request_ es recibido por el _Route_ o _Controller_ **_playerRoute.js_**, que utiliza un método llamado **_getAll()_** (del servicio interno **_PlayerService.js_**) que trae los jugadores de la Collection **_Player.js_**, haciendo un _find({})_ para traerlos a todos y retornándolos en un _Response_ dentro de _data_, junto con un _status_ y un _code_.  La base de datos es MongoDB y para la conexión se utiliza Mongoose como ODM.
La lista de jugadores disponibles que se dibuja en pantalla es representada mediante un componente **_Card.js_** que contiene el nombre y el apodo del jugador y un botón para pasar a la lista de "confirmados".  Cuando un jugador se encuentra en la lista de confirmados, el botón sirve para salir de dicha lista y volver a la de disponibles.  
Las funciones que manejan las listas poseen la lógica necesaria para no permitir que se puedan seguir agregando jugadores a la lista de confirmados cuando llegó a 10.  Además en ese momento se despliega un componente de diálogo **_DialogConfirmGame.js_** que nos avisa que estamos listos para jugar el partido y que ya lo podemos confirmar.  Cuando se cierra este popUp, se renderiza un componente **_ConfirmGame.js_** que actúa como botón con algunos efectos copados, que al presionarlo confirma el partido y ya no permite más cambios en las listas.
Aquí se utilizó pasaje de funciones por parámetro para lograr la renderización deseada, por el momento lo pude resolver sin utilizar Redux ni Hooks.


     
    
&nbsp;
## Presentación
[Ver Presentación en PDF](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/F%C3%BAtbol%205%20app.pdf)    
    
      
&nbsp; 
## Documento de Arquitectura    
    
    

#### Diagrama de la arquitectura para la Prueba de Concepto, incluyendo una parte del circuito principal que todavía no fue implementado (fuera de alcance para PoC).    
     
     
&nbsp;    
    
    
&nbsp;
![diagrama](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/F5%20Diagrama%20de%20arquitectura%20PoC.jpg)