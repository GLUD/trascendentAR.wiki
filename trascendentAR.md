# Welcome to the trascendentAR wiki!

## Añadir marcadores
0. espues de haber creado el marcador se agregan los archivos .patt en la carpeta Data ubicada en assets.

1. Ahora debemos cargar los marcadores en la aplicación, esto se hace en **AndroidLauncher** en la función configureARScene() especificando un nombre o alias, tipo del marcador, ruta al archivo y tamaño. Se recomienda un tamaño mayor a 4 unidades para evitar problemas de recorte cuando la camara está muy cerca al marcador.
![Añadir marcador en AndroidLauncher](https://pageshot.net/images/fb7d4a8d-b7fa-4777-a02e-36d5616c34c2.png)

2. El siguiente paso es referenciarlo en nuestra aplicación, en la clase **main** del módulo **core** referenciamos el nombre que asignamos al marcador junto a un modelo previamente cargado usando el assetManager de libGDX
![Asociar modelo a marcador](https://pageshot.net/images/27a37625-e63b-4d81-814c-1c0b9343d231.png)

3. Ejecutar Build y correr la aplicación en el dispositivo o simulador