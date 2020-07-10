# Entrega 2

# Diagrama de Casos de Uso

![diagrama](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/Diagrama%20de%20Casos%20de%20Uso%20Entrega%202.jpg)

## Casos de Uso


* ### Pantalla Principal:
Al ingresar se visualiza el siguiente partido a disputarse.  Se calcula la fecha del mismo y se recupera de la base datos mediante un servicio.  Ahora los estados del partido son persistidos y recuperados.


* ### "Anotarse" o "Bajarse" de la lista:
Las modificaciones que se realizan en las listas, se persisten dentro del partido.


* ### Confirmar partido
Se modifica el estado del partido a "CONFIRMED".  Dicho estado queda visible en el botón.


* ### Suspender partido
Se modifica el estado del partido a "SUSPENDED".  Se agregó un botón, de similares características al de confirmar, para suspender el partido (este también cuenta con un efecto de sonido).  Dicho estado queda visible en el botón y no permite seguir realizando modificaciones.