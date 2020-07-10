# Arquitectura de F5 app

Se utiliza el stack tecnológico **_MERN_**

![mern](https://github.com/mverdecanna/tip-f5-central/blob/master/images/MERN.jpg)


## Backend

El backend está construido en NodeJS, utilizando Express para la parte de server, ya que proporciona un conjunto sólido de características para las aplicaciones web, facilitando la creación de una API sólida, rápida y sencilla.
Se va a agregar PassportJS como Middleware de autenticación, con estrategia Local, junto con Express session.
Para la persistencia se utiliza MongoDB, con la libreria Mongoose como ODM.
Para los test se utilizó Jest.



## Frontend

El frontend está construido en React, una librería de JavaScript. Se utiliza la librería de CSS Material-UI para los componentes, lo cual proporciona un look & feel más moderno y vistoso.
Para los test se utilizó Jest y Enzyme.



# Diagrama de Arquitectura

## Flujo Principal



![diagrama](https://github.com/mverdecanna/tip-f5-central/blob/master/documents/F5%20app%20Diagrama%20de%20Arquitectura.jpg)