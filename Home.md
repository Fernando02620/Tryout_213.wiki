Nombre: Martínez Hernández Luis Fernando
Fecha: 12/05/2025
Reporte: Primer práctica


**1-** De forma general, se generó un par de claves SSH en la computadora del usuario. Esto es lo que se hizo:
Se creó un par de claves criptográficas:
Clave privada: se guarda localmente y nunca debe compartirse.
Clave pública: se puede compartir y sirve para identificarse en sistemas remotos.
Se almacenaron en la carpeta .ssh del usuario.
Opcionalmente, se podría usar una contraseña adicional para proteger la clave privada, aunque en este caso se dejó en blanco.
Se generó una huella digital (fingerprint) y una representación visual (randomart) de la clave.
¿Para qué sirve esto?
Sirve para autenticarse de forma segura en servidores remotos, plataformas como GitHub, GitLab, servicios en la nube, etc., sin necesidad de escribir contraseñas cada vez. Solo se usa la clave pública en el servidor y la clave privada queda protegida en tu equipo.

**FOTO:** ![Clave SSH](blob:https://web.whatsapp.com/6b385318-69c7-4f80-9966-1af7e6fe7913)

**2-** GitHub usando tu clave SSH, sin necesidad de escribir usuario y contraseña cada vez que empujes (push), descargues (pull) o clones (clone) un repositorio.

**FOTO**  ![Se aprobó la conexion a GitHub usando la clave generada en el 1er paso](blob:https://web.whatsapp.com/d4540c8e-e73a-44f0-9b62-a9bcad8948aa)



**3-** Conectaste tu proyecto local con un repositorio en GitHub y subiste (publicaste) tu trabajo por primera vez usando SSH. A partir de ahora puedes usar comandos como git push o git pull para mantenerlo actualizado.

**FOTO** ![se configuró un repositorio remoto de GitHub y se subieron los archivos locales a ese repositorio por primera vez.](blob:https://web.whatsapp.com/2bc804b2-9d38-4af0-8aed-cf77ab96cdde)


** 4-**  Se añadió un archivo nuevo al repositorio, se hizo un commit para guardar los cambios localmente y se verificó que el repositorio local estuviera sincronizado con el remoto. 
**FOTO** ![Se añadió un archivo nuevo al repositorio](blob:https://web.whatsapp.com/b4f596ee-e61e-4ede-a3db-fa9f7b0c7516)


**5-** El usuario primero se aseguró de que su repositorio local estuviera actualizado, luego preparó un nuevo archivo para ser guardado, creó un "punto de control" local con ese archivo (el commit) y finalmente compartió ese nuevo punto de control con el repositorio remoto para que otros puedan acceder a los cambios.
**FOTO**  ![Se realizó un commit para guardar los cambios](blob:https://web.whatsapp.com/be2e8cb7-d37b-4a4d-9064-c8a9e0bd3a4b)


**6-**  En esta imagen estoy usando la terminal para trabajar con Git. Primero reviso el estado del repositorio con git status y veo que hay un archivo nuevo. Luego hago un commit con un mensaje que indica que agregué un documento de Word. Después uso git push para subir los cambios al repositorio en GitHub y, al final, hago un git pull para confirmar que todo está actualizado. En general, estoy siguiendo los pasos básicos para guardar y sincronizar cambios en un proyecto con Git.

**FOTO: ** ![En la imagen se hizo un commit y un push de un archivo nuevo (un documento de Word) a un repositorio de GitHub, y luego se verificó que todo estuviera actualizado con git pull.](blob:https://web.whatsapp.com/678ff6e6-3dce-47ec-9aa1-211c6a0bcb22)

**7-** Primero intento compilar y ejecutar un programa en Java, pero me aparecen errores porque la forma en la que ejecuto el archivo no es la correcta. También parece que el nombre del archivo está mal escrito, lo que impide que el programa corra bien.

Después, paso a configurar Git, una herramienta que se usa para el control de versiones. Establezco mi nombre de usuario y mi correo electrónico, y luego verifico que la configuración se haya guardado correctamente. Todo esto forma parte de un proceso básico de preparación para trabajar en proyectos de programación.

**FOTO:** ![Se intentó ejecutar un programa en Java y se configuró Git por primera vez.](blob:https://web.whatsapp.com/28aefbc9-51a0-4586-96bf-45cc9cd17d92)


**8-** En esta imagen estoy configurando Git con mi nombre de usuario y correo, luego inicializo un repositorio con git init en una carpeta donde tengo algunos archivos, como Suma.cpp y una carpeta llamada programa_01. También uso comandos para ver el contenido del directorio y asegurarme de que todo esté listo para trabajar con Git.

**FOTO:** ![Configuro mi Git con mi nombre de usuario](blob:https://web.whatsapp.com/e175655e-0caa-484d-925f-5265fe25a05c)


**9-** Posteriormente, se ejecutó el comando git branch -M main. Esta instrucción se utiliza para renombrar la rama actual. En este caso, la rama previamente denominada "master" fue renombrada a "main", tal como se refleja en el cambio del indicador de la rama activa en la línea de comandos.

**FOTO: ** ![Renombramiento de "Master" a "main"](blob:https://web.whatsapp.com/48bca089-71c0-48fa-995f-2984c7edeea9)


**10-**  Primero le di un git status para ver qué onda con mis archivos, y me dijo que todavía no he guardado nada y que hay archivos nuevos que no está viendo, como el "Suma.cpp", el "j.css" y la carpeta "programa_01/".

Luego abrí el .gitignore con vim .gitignore. Ahí seguro le puse qué archivos no quiero que se guarden.

Después volví a checar con git status -s para que me lo diga más rápido, y ahí seguían apareciendo con ?? el .gitignore, el "Suma.cpp", el "j.css" y la "programa_01/".

Y al final, le di un git add . para decirle que ya quiero empezar a guardar todos esos archivos nuevos y los cambios. Me salió ahí un mensaje de que va a cambiar unas cosas de los saltos de línea en los archivos de "programa_01/", pero ya está listo

**FOTO:** ![Agregué archivos para guardar los cambios ](blob:https://web.whatsapp.com/08f5f5a4-8d91-4466-a4b9-f2df0f9b72cb)

**11-**  Primero, otra vez le di git status y me dijo que todavía tengo archivos sin guardar, como "Suma.cpp", "j.css" y la carpeta "programa_01/".
Luego, volví a abrir el .gitignore con vim .gitignore. Seguro le agregué o modifiqué qué archivos ignorar.
Después, chequé el estado rápido con git status -s. Ahora me salen con ?? el .gitignore, "Suma.cpp", "j.css" y "programa_01/".
Luego usé git add . otra vez para decirle que quiero guardar esos archivos. Me salieron las mismas advertencias de los saltos de línea en los archivos de "programa_01/".
Y al final, volví a ver el estado con git status -s. ¡Ahora sí! Los archivos que antes tenían ?? ahora tienen una A, lo que significa que ya están listos para guardarse ("added" o añadidos al área de staging)
Esos signos de interrogación ?? que salen antes de los nombres de los archivos cuando usas git status -s significan que Git está viendo esos archivos o esa carpeta, pero todavía no los está rastreando.

**FOTO:** ![Añadí archivos al area de preparacion de Git](blob:https://web.whatsapp.com/cd0b22e3-fd1c-4efc-b864-2b1908bfa60f)


**12-** Primero, volví a darle git add . para asegurarme de que todos los archivos nuevos y los cambios estén listos. Me salieron otra vez las bronquitas de los saltos de línea, pero ya sabemos que eso es normal.
Luego, le di el comando importante: git commit -m "Commit de creacion de rprograma 01". Con eso, ya guardé todos los cambios que había agregado con el git add. El -m es para ponerle un mensaje a este "guardado", para acordarme qué hice. Ahí me dice que se guardaron 6 archivos y se hicieron 10 cambios.
Y al final, volví a checar el estado con git status -s. ¡Ahora ya no sale nada raro! Eso significa que ya guardé todos mis cambios y mi proyecto está limpio.


**FOTO:**  ![Guardó los cambios con un mensaje ](blob:https://web.whatsapp.com/d386a037-6d3e-4cb8-8185-11cdaf8f3e9f)



**13-**  Primero, usé git log --oneline. Este comando me muestra todos los "guardados" (commits) que he hecho, pero de una manera más cortita, con una línea por cada uno. Ahí veo el código cortito del "guardado" y el mensaje que le puse.
Luego, usé git show HEAD. Este comando me enseña los detalles del último "guardado" que hice. Me dice quién lo hizo (Author), cuándo (Date), el mensaje que le puse ("Se modifico el mensaje de programa 01"), y también me muestra qué archivos cambiaron y qué tanto cambiaron. En este caso, solo cambió un archivo y se modificó una línea.
Después, usé git log. Este comando también me muestra la historia de los "guardados", pero con más detalles que el --oneline. Aquí veo el código completo del "guardado" (commit), quién lo hizo, cuándo, y el mensaje completo.
Así que, en resumen, estuve revisando los "guardados" que he hecho en mi proyecto para ver qué cambios hice y cuándo.


**FOTO: ** ![Vi los cambios de la historia que he guardado](blob:https://web.whatsapp.com/7fdd6455-3116-4402-b095-67dcc0939535)








