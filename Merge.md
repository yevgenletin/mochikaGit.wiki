## Fusionar ramas

El siguiente comando lanzado, desde la rama master, permite fusinarla con la rama experimental

`git merge experimental`

Un merge necesita un mensaje igual que un commit

`git merge experimental -m "Escribir un mensaje"`

Secuencia de comandos: 
1. Cambiar a la rama master
`git checkout master`

2. Confirmar en la rama que estamos:
`git branch`

3. Por ultimo el comando merge para fusionar las ramas
`git merge experimental -m "Escribir un mensaje"`

## Actualizar la rama experimental con la master

Estando en la rama experimental lanzamos el siguiente comando

`git merge master -m "Un mensaje del merge master en el branch experimental"`


