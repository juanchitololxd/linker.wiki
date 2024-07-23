![image](https://github.com/user-attachments/assets/55a4afb9-aa70-47c5-bea6-35ab47e2f1f7)

Como parte de una de las metodologías a poner en práctica, los 12 principios son una serie de prácticas para generar un software con buena calidad y que su proceso de desarrollo sea eficiente y confiable. En enta página explicaremos como en Linker estamos aplicando cada uno de los 12 principios, la descripción de cada uno de estos se pude encontrar [aquí](https://12factor.net/es/).

## I. Código base (Codebase)

Linker esta alojado en GitHub, lo que nos permite hacer uso de Git como controlador de versiones y también permite que cualquier persona pueda ver el código de Linker y revisar todos los cambios que se han realizado a lo largo del tiempo.

![image](https://github.com/user-attachments/assets/f3564fef-b43a-42ab-9c14-5a32ff0b0fb0)

## II. Dependencias

![image](https://github.com/user-attachments/assets/72fa2d56-4127-4f0f-a0e6-839acb0217a0)

El backend de linker esta desarrollado en Go, así Go tiene un controlador de dependencias que analisa cuales se estan usando y cuales no, lo que ayuda a identificar las dependencias obsoletas y que no aportan nada al código. Go no permite la compilación del proyecto si existen dependencias que no se estan usando. En cada clase de Go podemos ver las dependecias en la parte superior dentro de import, como se muestra a continuación:
 
![image](https://github.com/user-attachments/assets/290bfc1c-bfc1-4a66-84b5-6388c8d49718)

## III. Configuración

![image](https://github.com/user-attachments/assets/7c8ae97f-b31c-47c5-bffa-2667c80cb4c1)

Linker maneja variables de entorno que estan almacenadas en el repositorio de GitHub como secretos y que también deben estar en cada máquina en la que Linker se este ejecutando. Así controlamos la configuración de la aplicación dependiendo de donde se despliega. Al tener dos ambientes, producción y desarrollo, configuramos los pipelines para que dependiendo del entorno al que se vaya a configurar sus variables de entorno cambien y son usadas por la aplicación.

## IV. Backing services

Como backing service solo tenemos la base de datos MySQL, la cual es accesible a través de una variable de entorno que almacena la conexión a la base de datos y sus credenciales.

## V. Construir, distribuir, ejecutar

![image](https://github.com/user-attachments/assets/c9eb99e1-b8e8-4a78-a8d8-c217ef29c44a)

Linker tiene separadas sus fases de construcción, distribución y ejecución, a través de los Workflows de GitHub automatizamos cada una de ellas.

### Construcción:

Durante la construcción validamos las variables de entorno que estan en el repositorio de GitHub y compilamos el proyecto, asi como tambien ejecutamos la pruebas de este para poder comprobar la calidad del codigo.

### Distribución:

Luego de la cosntrucción tenemos dos diferentes distribuciones, cuando se realiza un pull request se envía la aplicación al ambiente de desarrollo, y si se acepta el pull request y se realiza un merge a la rama main, entonces se envía al ambiente de producción. En este proceso, también se cargan las variables de entorno para adaptar Linker a cada ambiente.

### Despliegue:

Por último, automáticamente ponemos en funcionamiento el ejecutable de Linker que enviamos en la fase de distribución y comprobamos que la aplicación funciona haciendo uso del endpoint /ping para validar su despliegue.

## VI. Procesos

![image](https://github.com/user-attachments/assets/41c0e260-0e76-44e1-8471-9ebe057d2df8)

Linker es completamente stateless, ya que nunca es necesario que la aplicación alamcene información dentro de su codigo para funcionar, los links acortados son alamcenados en una base de datos MySQL, asi que cualquier instancia que este ejecutando Linker y tenga las credenciales para conectarse a la base de datos podra usar la información, y como mencionamos anteriormente las varibales de entorno son cargadas en el pipeline.

## VII. Asignación de puertos

Linker estará escuchando siempre en el puerto 8080, dentro de cada ambiente también tenemos otros servicios como el servidor de Prometheus que escucha en el puerto 9090 y el servidor de Grafana asignado al puerto 3000.

## VIII. Concurrencia

Linker en este momento no maneja concurrencia, todo es manejado como un solo proceso que reponde a la peticiones HTTP y luego realiza ciertos procesos a partir de esa petición.

## IX. Desechabilidad

Linker es una aplicación pequeña que no requiere de mucho capcidad de computo y así mismo es capaz de ejecutarse rapidamente y de poderse parar sin ningun problema, además linker puede ser desplegado en varios entornos, pero es necesario poder tener en mente las conexiones a la base de datos para que sea capaz de funcionar correctamente.

## X. Igualdad entre desarrollo y producción

![image](https://github.com/user-attachments/assets/3f96fa1a-5a01-4e82-acb3-186cb54950f2)

Como ya mencionamos anteriormente Linker dispone de dos ambientes, los cuales son iguales en cuanto a caracteristicas técnicas, la unica diferencia es que uno esta expuesto al acceso de los usuarios y el otro solo los desarrolladores pueden acceder a el.

Como parte de la automatización de GitHub los depliegues se hacen primero en el ambiente de desarrollo para probar la funcionalidad y una vez es aprobado y verificado, entonces es desplegado en producción.

## XI. Historiales

![image](https://github.com/user-attachments/assets/7eae6aa0-b12c-4ee9-b1f6-a8a7618dc4cc)

Linker tiene un directorio en donde almacenamos los logs de la aplicación, en los ambientes que tenemos a nuestra disposición, esta en la raiz del usuario Ubuntu, donde también se encuentra el ejecutable de Linker. Desde ahi podemos ver el registro de lo que sucede con la aplicación y sus problemas o historial de acciones.

## XII. Administración de procesos

Ya que los dos ambientes disponibles son iguales, siempre realizamos las mismas acciones manuales en acada máquina, como por ejemplo los servidores de Prometheus y Grafana estan en cada ambiente y pueden ser accesibles de la misma forma. Al probar los comandos primero en desarrollo nos aseguramos que al momento de hacerlo en producción es poco probable que fallen o que se generen errores, ya que intentamos mantener los ambiente lo mas parecidos posible.