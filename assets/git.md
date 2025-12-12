# Aprendiendo git

### inicializar repositorio

```sh
git init
````
![Descripción de la imagen](/assets/images/Captura%20de%20pantalla%202025-12-12%20105518.png)

### Agregar todos  los cambios

````sh
git add .
````

![Descripción de la imagen](/assets/images/Captura%20de%20pantalla%202025-12-12%20110328.png)


###  capturar el cambio y crear un comentario sobre el que nos permita saber lo que hicimos

````sh
git commit -m "mensaje significativo"
````

![commit](/assets/images/Captura%20de%20pantalla%202025-12-12%20110802.png)

### crear una rama de trabajo  personal para trabajar sobre una parte especifica del proyecto y utilizar automaticamente esta rama

````sh
git checkout  -b nombre-nueva-rama
`````
![checkout](/assets/images/Captura%20de%20pantalla%202025-12-12%20111023.png)

### fusionar rama con la main

````sh
git merge nombre-rama
````

### Saber sobre que rama estamos trabajando

````sh
git branch
````

### Eliminar una rama luego de fusionarla

````sh
git branch -d nombre-rama
````

### Forzar eliminacion de una rama

````sh
git branch -D nombre-rama
````





