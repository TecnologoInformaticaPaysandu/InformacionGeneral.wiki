### Instrucciones

> Se puede crear un sitio para el usuario o organización o para cada proyecto (repositorio) en particular

1. Crear un repositorio cuyo nombre sea el del nombre_usuario.github.io
2. Clonar el repositorio 

   > necesita tener [GIT](https://github.com/TecnologoInformaticaPaysandu/InformacionGeneral/wiki/Instalar-GIT) instalado en su pc

   ```
   git clone https://github.com/nombre_usuario/nombre_usuario.github.io
   ```

3. Ir a la carpeta del repositorio y crear el archivo `index.html`
   ```
   cd nombre_usuario.github.io
   echo "Hola Mundo" > index.html
   ```
4. Confirmar los cambios y subirlos al repositorio en GitHub
   
   ```
   git add --all
   git commit -m "Commit inicial"
   git push -u origin master
   ```
5. Visitar http://nombre_usuario.github.io y listo!!!


[GitHub Pages](https://pages.github.com/)
