Una vez clonado el repositorio verificamos con el comando `ls` en donde se listará el archivo README. Después creamos un archivo con `vim hello.txt` y agregamos unas líneas (Imagen 5), para después subirlo al repositorio en la web.

Ahora debemos subir las modificaciones al repositorio en línea, para esto usaremos los comandos `git` que debemos tenerlos previamente instalados en nuestra terminal. Primero agregamos los cambios con `git add .`, con esto el archivo está subido pero ocupamos comentar los cambios para llevar un control del proceso, ejecutamos el comando `git commit -m "Se agregó el archivo hello.txt"`. Con el procedimiento anterior queda guardado pero no se muestra ya en el repositorio en línea, por lo cual debemos ejecutar el comando `git push` para que los cambios queden en el repositorio en línea con los comentarios agregados anteriormente. Verificamos con `git status` que el repositorio está actualizado. (Imagen 6)

Con el paso anterior tendremos en el repositorio en línea nuestro archivo creado localmente (Imagen 7)

![Imagen 5](https://github.com/Shuke28/imgs/blob/main/5.PNG)

Imagen 5


![Imagen 6](https://github.com/Shuke28/imgs/blob/main/6.PNG)

Imagen 6


![Imagen 7](https://github.com/Shuke28/imgs/blob/main/7.PNG)

Imagen 7