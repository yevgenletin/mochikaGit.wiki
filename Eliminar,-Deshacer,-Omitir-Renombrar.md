# Eliminar

`git rm `-> Eliminar un archivo

# Renombrar

`git mv ` -> Cambiar el nombre a un archivo

`git mv viejo_nombre nuevo_nombre`

# Ocultar

`.gitignore `-> En este archivo a git le decimos que archivos debe omitir para el repositorio actual.

Ejemplo: `echo .DS_STORE > .gitignore` -> Los archivos con un punto delante son archivos ocultos.

`ls` -> visualizar todos los arvhivos incluyendo los ocultos.

#Deshacer cambios antes del commit

Revertir los cambios `git checkout nombre_archivo` -> hasta la ultima instancia de almacenamiento, antes de que se realicen en etapas.

Visualizamos con `git status`

<img width="467" alt="image" src="https://user-images.githubusercontent.com/10648800/181310050-c884be0a-75ca-41fe-9ba0-f42cec1eebe5.png">



<img width="494" alt="image" src="https://user-images.githubusercontent.com/10648800/181309211-700ed385-0835-442a-a30e-88fe10aa2370.png"                 >                   


`git add .gitignore`

`git commit -m 'Add a git ignore file'`

Puede deshacer los cambios hasta la ultima instantanea de almacenamiento, antes de que se realicen las etapas.

Cuando hemos añadido los cambios al Stage area utilizamos el comando 

`git all_checks.py > output.txt`

`git reset HEAD output.txt`

 