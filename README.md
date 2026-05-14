# Fundamentos de Git
primero comandos de git

### git init
creacion de repositorio local

### git config --global user.name ""nombreUsuario"
Definir el nombre de usuario que va a interactuar con git desde el PC

### git config --global user.email "correoUsuario"
Definir el correo del usuario que va a a interactuar con git desde el PC

### git status
Revisar el estado del repositorio local

### git add nombreArchivo
añadir los cambios a stage de un archivo determinado

### git add .
Añadir los cambios a stage de todos los archivos modificados

### git commit -m "mensaje del commit"
añadir los cambios de stage a pendientes por subir a Github

### git log
Visualizar todos los commits realizados a detalle

### git log --oneline
Visualizar todos los commits realizados resumidos

### git checkout codigoCommit
Cambiarme a una rama temporal para visualizar el codigo de algun commit especifico

### git switch nombreRama
Cambiarme a una rama en especifico

### git checkout nombreRama
Cambiarme a una rama en especifico y crearla si no existe

### git restore --staged nombreArchivo
Retroceder los cambios de un archivo especifico que esta en stage

### git restore nombreArchivo
Retroceder los cambios de un archivo especifico que esta modificado sin stage

### git mv nombreViejo nombreNuevo
Renombrar un archivo

### git rm nombreArchivo
Eliminar un archivo

### git push origin nombreRama
subir los cambios de los commits al repositorio de Github

### git diff
