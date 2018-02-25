## Configuración del Entorno de Trabajo
_También conocida como "Primeros pasos"_

Lo primero que tenemos que hacer es aceptar que somos humanos y vamos a cargarnos el repositorio con un comando medio mal puesto. Con eso en mente y teniendo en cuenta que somos el Equipo Adormecido, vamos a tomarnos esto con calma.

El juego empieza de forma sencilla:
1. Abrimos nuestro Git Bash
2. Vamos a una carpeta donde queramos albergar el proyecto (¡no hace falta crear una carpeta de antemano, Git ya lo hará solo!)  
  **ej**: ```C:\Users\Documents\Projects\``` o donde queráis
3. Tecleamos ```git clone https://github.com/mothcrown/TiendaAdormecida.git```
4. Se habrá creado la carpeta **TiendaAdormecida** dentro de vuestro directorio tan ricamente con el proyecto en su interior
5. Ahora entráis en la carpeta desde Git Bash y hacéis lo siguiente:  
  ```git checkout dev```  
  ```git checkout -b  <vuestro nombre>``` **ej**: Yo me llamo Marcos, así que aquí escribo ```git checkout -b  marcos```  
  ```git checkout -b <vuestro nombre>-dev``` **ej**: Yo escribo ```git checkout -b marcos-dev```  
  Ahora tenéis un clon del proyecto original con sus ramas master y dev, así como dos ramas locales donde podréis trabajar con seguridad de no perder nada si alguien mete la pata en algún momento. ¡Simple!
6. Abrid el proyecto usando Visual Studio Code o Atom (es casi lo mismo, de veras)
7. **Importante!**  
  Antes de hacer nada aseguraos de que tenéis instalados tanto **node.js** como la extensión **EsLint** para VSC o vuestro IDE de turno, así como que estáis dentro de la rama **joel-dev** o **victor-dev**
8. Una vez con el proyecto abierto dentro del IDE pulsad ```Ctrl+Alt+Ñ``` , eso abrirá vuestra Terminal (Victor, échale un vistazo a esto: [Terminal Plus](https://github.com/jeremyramin/terminal-plus), si no, toca abrir Powershell y rezar porque esté bien integrado con node).  
  Teclead: ```npm install```  
  Ahora iros a por una magdalena o algo...
  Si todo sale bien ahora tendréis una carpeta llamada ```node_modules``` , pase lo que pase **NUNCA** miréis lo que pasa ahí adentro. Nunca. Ok? Ok!
9. ???
10. Profit!

¡Ya estáis dentro del entorno de desarrollo oficial, único e intransferible de TiendaAdormecida! Pero antes de empezar a aporrear el teclado... toca presentaros una herramienta fiel... a veces:

* [Mi amigo Gulp y yo](https://github.com/mothcrown/TiendaAdormecida/wiki/Gulp)

