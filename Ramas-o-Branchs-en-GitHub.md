GitHub cuenta con alternativas para llevar un control de las versiones del proyecto, para esto podremos trabajar en diferentes ramas en dado caso que queremos enfocarnos en una sola función sin alterar la rama principal. Para esto crearemos una nueva branch localmente, verificamos las branchs existentes con el comando `git branch`, la única existente es la principal llamada `main`. Para crear una nueva ejecutamos `git checkout -b darioFeature`, enseguida ejecutamos `git branch` en donde aparecerá la nueva creada. Usamos `git checkout main` para cambiarnos al branch main y nos regresamos a branch darioFeature con `git checkout darioFeature`. (Imagen 12)

Ahora editaremos el archivo README dentro de la nueva branch (darioFeature). Una vez realizado lo anterior agregamos las modificaciones, verificamos los cambios pendientes con `git status` y agregamos con `git add .` (Este comando es para agregar todo el contenido en donde estamos situados) o `git add README.md` (Este comando agrega solo la modificación del archivo que queramos), posteriormente agregamos el comentario de la actualización `git commit -m "Se actualizó el archivo README.md"`. Por último, subimos los cambios con el comando `git push --set-upstream origin darioFeature`. (Imagen 13)
Con todo lo anterior tendremos subido y modificado el archivo README.md pero solo en la rama `darioFeature` y no en la rama principal `main`.

![Imagen 12](https://github.com/Shuke28/imgs/blob/main/12.PNG)

Imagen 12


![Imagen 13](https://github.com/Shuke28/imgs/blob/main/13.PNG)

Imagen 13