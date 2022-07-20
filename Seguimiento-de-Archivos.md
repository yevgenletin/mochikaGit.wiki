 Cada proyecto git consiste en tres fases

* **Directorio Git** -> Contiene el historial de todos los archivos y cambios.
* **Área de ensayo** -> son los archivos que han sido marcados para ser incluidos en el siguiente commit
* **El árbol de trabajo** -> contiene el estado actual del proyecto, incluyendo cualquier cambio que hayamos realizado.

Git es el codigo, los archivos asociados  y una serie de instantaneas. Cada vez que Git registra un commit se registra una nueva instantanea del estado der su proyecto en ese momento. Es una imagen de exactamente como se veran todos los archivos en un determinado momento en el tiempo.

Combinadas estas instantaneas con el historial de su proyecto y es la informacion que se almacena en el directorio Git.

Cuando operamos con git nuestros archivos tienen dos estados:

* Rastreados
* No Rastreados

Cada _archivo_ puede estar en uno de los _tres estados:_
* Modificado
* Por etapas o Staged
* Commited - Comprometido

<img width="514" alt="image" src="https://user-images.githubusercontent.com/10648800/180094386-669c5c9b-f0d1-41e2-a026-8dec6756856b.png">

## Practica

Creamos un archivo

<img width="431" alt="image" src="https://user-images.githubusercontent.com/10648800/180096215-425bd221-c01b-4f24-8b10-ff405321d79c.png">

`git status`

`git add _nombreArchivo_`

`git commit -m 'Nuestro mensaje'`





 

