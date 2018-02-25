## Trabajando con Gulp
_También conocido como "Mi amigo Gulp y yo"_

Gulp es simplemente una herramienta que permite automatizar comandos para que tú, el desarrollador, no tengas que perder tiempo de trabajo innecesariamente. En este caso vamos a usar Gulp para que nos compile nuestro SCSS a CSS (usando gulp-sass) y nuestros archivos JS/JSX ES6 a algo que pueda entender cualquier navegador básico (gulp-babel).

Cómo usar esta maravilla? Pues simple, vais a la pestañita Tareas/Tasks de vuestro IDE y buscáis Ejecutar Tarea/Run Task o lo que sea (puede tardar un poquito). Las dos tareas que nos interesan son **sass:watch** y **sass:babel**. Le dais a click a alguna de las dos y, si sale bien todo, aparecerá una ventana de terminal indicando que ya está funcionando el invento. Hacéis lo propio con la otra y aparecerá otra ventana de terminal!

Ahora, cuando guardéis vuestro archivo scss en src/, Gulp compilará un css en dist/. Y los js en src/ se convertirán por obra de magia en js (babelificados, eso sí) en dist/

Y eso es todo! Ya está! No ha sido para tanto, verdad? Pues ea, a programar!