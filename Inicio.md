## Aplicaciones Móviles

En este repositorio se subirán todos los proyectos en flutter de la materia Desarrollo de Aplicaciones Móviles Híbridas del semestre Enero-Junio 2025

## Instalación de Flutter.

(Documentación pendiente).


### Errores que pueden ocurrir al querer subir tus archivos.
```
To https://github.com/nombre_usuario/nombre_repositorio.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/nombre_usuario/nombre_repositorio.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
### Para corregirlos, debes hacer lo siguiente:
* ```git fetch origin main:tmp```
* ```git rebase tmp```
* ```git push -u origin main```<br>
Al ejecutar los comandos anteriores, UNO POR UNO, debe solucionarse el error y al hacer el **push** (comando anterior) te debe de cargar el siguiente mensaje:
```
Enumerating objects: 47, done.
Counting objects: 100% (47/47), done.
Delta compression using up to 12 threads
Compressing objects: 100% (42/42), done.
Writing objects: 100% (46/46), 22.24 KiB | 2.22 MiB/s, done.
Total 46 (delta 9), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (9/9), done.
To https://github.com/nombre_usuario/nombre_repositorio.git
   6011bba..211e63f  main -> main
branch 'main' set up to track 'origin/main'.
```
### Clonar un repositorio

Al crear un repositorio, existe como un repositorio remoto. Puedes clonar tu repositorio para crear una copia local en tu computadora y sincronizarla entre las dos
ubicaciones.

### Pasos para clonar un repositorio

1. En el sitio de Github, abre el repositorio que deseas clonar, y arriba de la lista de archivos está un botón de color verde que dice ```<>Code```.
2. Te va a aparecer el link(url) de tu repositorio, y lo copias en el portapapeles.
3. Posteriormente abre la terminal en Git Bash o VSCode
4. Ubica la carpeta en la que quieres que se clone el repositorio.
5. Luego ingresas el siguiente comando de clonación ```git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY```
6. Se te habrá copiado todo el repositorio.




