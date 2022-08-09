Los errores pueden tardar mucho tiempo en detectarse, y tenemos que revertir otros commit en el tiempo.

Podemos apuntar a una confirmación especifica  mediante el uso de su ID  de confirmación.

El ID es un conjunto de confirmación de letras y números llamado hash que se usa usando el algoritmo llamado SHA1

> **Linus Torvalds**

> Puedes verificar que los datos que recibes son exactamente los mismos datos que colocaste.

El hash se calcula a partir de toda la información que toma una confirmación.

La posibilidad de que dos commit diferentes produzcan el mismo hash llamado como colisión, es extremadamente pequeña. Tan pequeña que no pasaría por casualidad. Se requiere mucha potencia de procesamiento para hacer que esto suceda a propósito. No puede cambiar nada en el commit sin que el hash cambie también.

Si un disco se deteriora o se corrompe intencionalmente, Git puede usar el hash para detectar la corrupción.

`git revert id_hash` -> Revierte los cambios hasta el commit indicado.

<img width="507" alt="image" src="https://user-images.githubusercontent.com/10648800/183627950-a7832f5b-5c7f-4c0f-ac86-c2bf5a642355.png">


