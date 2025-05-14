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

**6-**  











