Comandos de GITHUB

GIT - GITHUB


GIT EN TERMINAL
GITHUB EN WEB

Documentación oficial de GIT
https://git-scm.com/download/mac

Descargar e instalar GIT
Homebrew
Install [homebrew](https://brew.sh/) if you don't already have it, then: $ brew install git

Ingresar a la carpeta desde terminal 
Cd + nombre de carpeta

Salir de la carpeta
Cd ..


Crear Token en GIT
https://collabnix.com/how-to-fix-support-for-password-authentication-was-removed-error-in-github/

Inicializar git en la carpeta que se subira.
Comando: git init

Sincronizar local con repositorio.
git remote add origin https://github.com/alexfdez26/AutomatizacionPruebas.git
git remote add origin [https://github.com/alexfdez26/clase.git](https://github.com/alexfdez26/AutomatizacionPruebas.git)




Agregar cambios
git add .  (O nombre del archivo o punto agrega todo)

Verificar estado que muestra información de los cambios.
git status 

Hacer Commit para confirmar los cambios agregados
git commit -m "first commit" 

En caso de que requiera usuario y nombre el GIT se debe implementar así: (Una única vez)
git config --global user.email "xxxxx@gmail.com" 
git config --global user.name "xxxxx"   


Hacer push para subir los cambios
git push -u origin master   


Hacer pull para bajar los cambios del repositorio
git pull origin master


Listar las ramas de git
git branch 


Crear ramas (por defecto se creo master al inicio)
git branch stage     
git branch develop


Cambiar de rama
git checkout stage 
git checkout develop
git checkout master


Ver los logs de los cambios realizados en git
Git log


Volver a una versión de un cambio anterior
Git checkout +numero de commit

_______

En caso de requerir algún proyecto se debe clonar el proyecto para bajar los cambios de X.
git clone https://github.com/alexfdez26/AutomatizacionPruebas.git