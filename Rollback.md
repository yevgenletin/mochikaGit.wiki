![image](https://user-images.githubusercontent.com/10648800/183448992-d4d80588-b4b2-497e-9b68-0a1c5620d142.png)

Hay alguna forma de deshacer un commit en Git:

`git revert`

No solo significa deshacer el commit, sino que en su lugar crea un commit que contiene el inverso de todos los cambios para la información incorrecta para cancelarlos.

Por ejemplo: Si se agrega una linea en particular en la confirmación incorrecta, se eliminara la misma linea.

De esta manera obtienes el efecto de haber deshecho los cambios pero el historial de los commit sigue siendo consistente dejando en un registro de lo que realmente sucedio.

Podemos revertir la ultima confirmacion usando `HEAD` alias de cabeza que mencionamos antes.


<img width="545" alt="image" src="https://user-images.githubusercontent.com/10648800/183451453-712c2591-727b-402b-9ca0-eb46fd12a9e8.png">

