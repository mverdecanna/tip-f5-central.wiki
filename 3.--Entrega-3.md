# Entrega 3

# Diagrama de Casos de Uso

![diagrama](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/Diagrama%20de%20Casos%20de%20Uso%20Entrega%203.jpg)

## Casos de Uso


* ### Login:
Se agregó el campo "grupo", para que al ingresar (si corresponden las credenciales con el grupo), visualice todo lo correspondiente al contexto del grupo ingresado.


* ### Pantalla Principal:
Se agregó el guardado de la sesión en una cookie, si el usuario refresca la página, no deberá volver a loguearse.
Además, el icono de menú (de arriba a la izquierda) se despliega al hacerle click y tiene links para navegar.


* ### Suspender partido
Al presionar el botón de suspender partido, todos los jugadores que estaban anotados hasta ese momento, van a recibir un mail con el aviso de dicha suspensión.

* ### Confirmar partido
Al presionar el botón de confirmar partido, todos los jugadores anotados van a recibir un mail con el aviso de dicha confirmación y la lista de jugadores anotados.


* ### Logout
Se agregó la funcionalidad al botón del usuario (arriba a la derecha) para realizar el logout.  Esto elimina la sesión en el backend y redirige a la página de login.


* ### Pantalla Historial
Se agregó la pantalla de historial (dentro del menú desplegable de la izquierda).  En la misma, al ingresar nos muestra los datos del último partido.


* ### Ver partidos por fecha
Hay un calendario para elegir una fecha (sólo del pasado y del día de partido), eso nos trae el partido de esa fecha.


* ### Cargar datos en los partidos
Los usuarios solamente pueden ver los datos del partido, mientras que el Admin pueden cargar datos y editarlos.  Se pueden armar los equipos que jugaron, marcar quién gano (o si empataron) y hay un cuadro para escribir.