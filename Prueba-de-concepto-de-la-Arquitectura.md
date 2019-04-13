## Arquitectura
Como en la primera parte del proyecto, la aplicación es un creador/editor de un mapa de cochera, solo estuvimos utilizando componentes de front-end. Ellos son:
* Angular 7
* TypeScript
* Angular Material
* Font Awesome
* Pencil Proyect
* Figma

## Caso De Uso Base

### Introducción
Como primera instancia un usuario de ParkAdmin tiene que construir la cochera que después va a administrar.¿Cómo va hacer esto? Bueno, el usuario va tener un editor donde va a poder seleccionar y poner los tipos de cochera que él desee. Entonces, el primer caso de uso es "Como usuario de la aplicación, quiero agregar un espacio para un coche compacto al mapa de la cochera".

### Componentes
Para poder realizar esa tarea, la aplicación tiene, por ahora, los siguientes componentes:
* Barra lateral De edición: un componente sidenav de Angular Material que va contener las opciones de edición del mapa.
* Botón de espacio de coche compacto: otro componente de Angular Material con icono de Font Awesome para mostrar el coche.  
* Mapa de cochera: el canvas de HTML5 que va a servir como contenedor de las ediciones.

### Pasos a seguir
1. El usuario clickea el botón con el tipo de cochera compacto.
2. El usuario arrastra un icono de un coche hasta el mapa.
3. El usuario suelta el icono en el lugar donde quiere que este el espacio en el mapa y después, este se genera.

Para el paso 2 y 3 se utiliza el componente drag and drop de Angular Material para poner el icono en el mapa.


