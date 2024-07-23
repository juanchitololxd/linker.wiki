![image](https://github.com/user-attachments/assets/d6fc1c8c-0761-4d5f-bc88-daca0ec7c8e3)

## Pre-Requisitos
1. Instalar Golang (*1.19* o más)
2. Instalar Git (*ultima* versión)
3. Disponer de una base de datos relacional por ejemplo MySQL.

### Guía para usar Linker de manera remota:

Para poder ejecutar linker es necesario clonar este repositorio:

![CloneRepo](https://github.com/user-attachments/assets/fe085915-89e7-4636-ae61-961b8562f1b1)

Ahora debemos ingresar al proyecto a través de la terminal y se deben ejecutar los siguientes comandos:

```
go mod tidy
```

Este comando se usa para limpiar y actualizar dependencias.

```
.\scripts\setup-project-linux.sh dev
```
Este comando para configurar el environment para que el proyecto tenga configuradas las variables de entorno (deberás pedir a soporte@linker1.com credenciales para la BD y sobreeescribirlas en el archivo .env del root). Si usas windows deberás usar `.\scripts\setup-project-windows.ps1 -RUN_ENV dev`

```
go run ./cmd/api/main.go
```

Este comando ejecutará Linker.

Ahora debemos acceder a [localhost:8080](http://localhost:8080) y podremos ver la página de Linker:

![Linker1](https://github.com/user-attachments/assets/61ef938c-b5d3-4074-8466-8b7a72bb9add)

Para probar el funcionamiento, deberás copiar el link que deseas acortar, para ese paso usaremos un video de YouTube como ejemplo:

![YoutubeVideo](https://github.com/user-attachments/assets/701b99a3-ce02-4f31-bd7e-315eb9df0f19)

Posteriormente vas a pegar el enlace copiado en la sección que dice “url” dentro de la aplicacion de linker:

![PasteURL](https://github.com/user-attachments/assets/345b342f-dd90-433f-9251-17c6b30ec079)

Ahora, presiona el botón y veras como se genera el link acortado:

![ShortenURL](https://github.com/user-attachments/assets/6e849cf7-4ccd-4031-9e8d-793a0c420805)

Puedes darle click al botón copiar:

![CopyButton](https://github.com/user-attachments/assets/368dbf8a-3542-43f3-8666-9d4aeacb4aa1)

Ahora, ve a tu navegador, y pega el link copiado y dale enter:

![PasteShortenURL](https://github.com/user-attachments/assets/0c870481-f889-4bf6-96a8-8f0c69e5a5c3)

Si todo salió bien ahora puedes acceder al recurso original:

![Video](https://github.com/user-attachments/assets/f72c6ad4-5dde-4427-bc83-c3320faa4f74)

### Despliegue de Linker en un ambiente de nube:

Como ya habíamos mencionado anteriormente Linker está diseñado para poder ser desplegado en la nube, en este caso y por efectos del curso estaremos usando máquinas virtuales proporcionadas por Oracle.

Linker ya esta desplegado en estas, usando este [link](http://1.unli.ink) se puede comprobar.

Para poder llegar a desplegar Linker tenemos un proceso que detallaremos y explicaremos su paso a paso.

Para empezar, una de las herramientas que vamos a usar es proporcionada por GitHub, esta es [GitHub Actions](https://docs.github.com/en/actions), con la cual podemos crear [workflows](https://docs.github.com/en/actions/using-workflows)
que nos ayudan a automatizar todo el despliegue de linker en nuestro ambiente de nube.

### Workflow

Nuestro workflow tiene dos pasos, una vez se hace un pull request hacia la rama main, se verifica la calidad del código, se ejecutan pruebas y se compila para 
poder evitar problemas con la ejecución, luego de esto de comienza la trasferencia del ejecutable generado hacia nuestra maquina de desarrollo con la finalidad de probar los cambios en un ambiente controlado, y luego de que se comprueba que Linker funciona en el ambiente de desarrollo si se acepta el pull request 
entonces se realizara el mismo proceso pero para el ambiente de producción.

Ahora, explicando el proceso con mas detalle, tenemos lo siguiente:

![image](https://github.com/user-attachments/assets/60fa65eb-365f-4f23-9972-1c95d4492de3)

La anterior imagen es de un pipeline ejecutado por uno de nuestros integrantes, primero, se hace un set up del pipeline donde preparamos la variables de entorno y preparamos el ambiente para la compilacion y la ejecución de las pruebas.

![image](https://github.com/user-attachments/assets/dbe59d5a-bc06-4f2f-8293-df9e60367fcd)

Luego comprobamos que el código pueda compilarse y genere el ejecutable con el que se pude iniciar Linker:

![image](https://github.com/user-attachments/assets/5c6444f2-58cb-4e79-ad6a-6630c59d52f6)

Si el codigo pudo ser compilado ahora comprobamos la ejecución de las pruebas:

![image](https://github.com/user-attachments/assets/64822278-efc5-4db0-8fb9-7ddeffb9b352)

Una vez las pruebas pasaron, entonces realizamos el despliegue al ambiente de desarrollo:

![image](https://github.com/user-attachments/assets/ee85cb31-a2bf-4607-b1e2-6d89fb1840c8)

Para comprobar el funcionamiento de la aplicación en el ambiente de desarrollo es necesario realizar un port fordwarding hacia la maquina de desarrollo, este port fordwarding solo puede ser realizado por los integrantes del equipo de linker ya que es necesaria una llave para la conexion ssh.

Si el pull request es revisado por dos integrantes del equipo de linker este podrá ser introducido en la rama main y se realizara el mismo proceso de despliegue pero en el ambiente de producción.

Si todo está bien podemos comprobar que [Linker](http://1.unli.ink) funciona.

Los detalles de este proceso pueden ser vistos en los archivos [quilitycode.yml](https://github.com/co-eiv-devsecops/linker-1-app/blob/main/.github/workflows/qualitycode.yml) y [deploy.yml](https://github.com/co-eiv-devsecops/linker-1-app/blob/main/.github/workflows/deploy.yml)

## ¿Cómo ayudar en el desarrollo?

Linker está pensado para seguir la estrategia de [trunk based development](https://trunkbaseddevelopment.com) y también el principio de [small batch development](https://dora.dev/capabilities/working-in-small-batches/).
Con esto en mente, para poder ayudarnos en linker es necesario la creación de [ramas](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) en donde se desarrollen pequeñas funcionalidades
o características que luego puedan ser revisables por cualquiera de manera sencilla.

Para poder incluir esta funcionalidad es necesario crear un [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
con la finalidad de que este sea revisado por los integrantes del proyecto y pueda ser aceptado o rechazado y se pueda dar una retroalimentación de la decisión.

También tenemos a disposición otra herramienta de GitHub, [GitHub Codespaces](https://github.com/features/codespaces) la cual permite crear ambientes aislados de desarrollo
con la finalidad de que cualquier persona desde el navegador pueda realizar cambios y aportar a nuestro proyecto.