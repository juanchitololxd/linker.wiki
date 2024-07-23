![image](https://github.com/user-attachments/assets/202a4486-670f-4d83-a0ed-cce6b913fb1c)

Linker tiene una gran parte de su proceso automatizado, pero tenemos algunos puntos donde aun es necesario la intervención de una persona.

## Oracle

![image](https://github.com/user-attachments/assets/b2aff294-3898-44c4-9716-ad790f52260c)

Linker esta desplegado en máquinas virtuales porporcionadas por el profesor [Sebastian Aguado Bedoya](https://github.com/saguadob) que son administradas por el equipo de Linker, pero si surge algún problema es necesario ponerse en contacto con él para buscar soluciones a problemas que se puedan presentar con las maquinas virtuales.

Solo tenemos a nuestra disposición dos máquinas virtuales, y, si por alguna razón es necesario la elminicación de una de estas solo el equipo de Linker puede acceder a estas por medio de la plataforma de Oracle, y la creación de máquinas virtuales nuevas solo puede ser realizada de manera manual con un script especifico que esta en el repositorio, el archivo es el siguiente: [launch-new-vm.sh](https://github.com/co-eiv-devsecops/linker-1-app/blob/main/scripts/launch-new-vm.sh)

## Pull request

![image](https://github.com/user-attachments/assets/8ab20a87-a211-4689-a791-4322ce513b1c)

Los pull request necesitan de una revision manual por parte de al menos dos integrrantes del equipo, lo que conlleva que una persona tenga que revisar los cambios que se realizan.

## Ambiente de desarrollo

![image](https://github.com/user-attachments/assets/92be48e2-3b0b-4d35-8326-44e17a6fa77c)

Para verificar que el ambiente de desarrollo se esta comportando como debe, solamente los integrantes del equipo de Linker lo pueden hacer, así como especificamos en la [Guía de uso](https://github.com/co-eiv-devsecops/linker-1-app/wiki/Guia-de-uso#despliegue-de-linker-en-un-ambiente-de-nube) es necesario hacer un port forwarding para comprobar el funcionamiento de la misma o conectarse por ssh para revisar el estado de la misma.

## Prometheus

![image](https://github.com/user-attachments/assets/8d074716-a62a-4c9f-a360-1a4e5f7eac32)

Prometheus nos ayuda con las métricas de la aplicación, pero para su correcto funcionamiento es necesario tener un servidor en funcionamiento, en este caso las dos maquinas virtuales que tenemos tienen un servidor de Prometheus instalado y en funcionamiento que esta almacenando la informacion de Linker, en caso de que haya algun problema con las metricas es necesario conectarse a las máquinas virtuales por medio de ssh para poder evaluar el problema y hallar una solución. Algunas veces el servicio de Prometheus se detiene solo, por lo que es necesario ir al directorio ```/home/ubuntu/prometheus/prometheus-2.53.1.linux-amd64``` y usar ```./prometheus &```

## Grafana

![image](https://github.com/user-attachments/assets/61971960-4b8c-49ac-8b21-3abe28067264)

Grafana consume las métricas que almacena Prometheus, pero para poder hacerlo, es necesario la instalación de un servidor de Grafana en cada máquina virtual. Estas métricas son mostradas en dashboards configurados en cada servidor de grafana y se pueden acceder a travez del puerto 3000, el problema es que solo los integrantes de Linker pueden acceder a estos dashboards, pues son los únicos que cuentan con la llave para poder conectarse a la maquina virtual y tienen las credenciales para acceder al servidor de Grafana.
