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

YA tenemos la rama experimental actualizada con todos los cambios de master.

## Subir una rama al repositorio remoto (Github o similar)

Por mucho que creamos ramas en nuestro ordenador, las rams no se publican en el ordenador:

`git push -u origin experimental`

Estamos haciendo un push hacia origin, nombre que se suele dar al repositorio en remoto

## Conflictos con merge

Git nos hace la fusion automaticamente pero algunas veces tenemmos conflictos y le tenemmos que decir git como resolverlos.

1. Desde la rama master ejecutamos: 
`git merge nueva-rama .m "merge nueva-rama con master"`

2. No permite hacer merge y nos dice que resolvamos el conflicto

3. resolvemos el conflicto

4. git add archivo

5. git commit -m "mensaje"

6. git merge nueva-rama -m "conflicto solucionado"







