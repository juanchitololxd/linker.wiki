Linker se compone de un backend y un frontend, por lo tanto, cada uno usa distintas tecnologias para desarrollar cada uno de los objetivos de linker.

## Frontend

Para su frontend se usa [HTML](https://developer.mozilla.org/es/docs/Web/HTML), [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)y como librería [Bootstrap](https://getbootstrap.com).

Su frontend luce asi:

![Linker1](https://github.com/user-attachments/assets/46ae1e67-6060-425b-b37a-3ffd3f9cb058)

Su frontend se encarga de enviar el link que el usuario quiere acortar y luego mostrarlo para que el usuario lo copie y lo pueda usar de la manera que desee. Hay mas detalles de el funcionamiento en el apartado de la wiki de la [guia de uso](https://github.com/co-eiv-devsecops/linker-1-app/wiki/Guia-de-uso) de linker.

## Backend 

![image](https://github.com/user-attachments/assets/89a88f57-5279-4754-a1b0-7dde958bba59)

Para su backend usamos [Go](https://go.dev) y almacena los links que se acortan en una base de datos [MySQL](https://www.mysql.com). Como parte de la metodologia de trabajo del proyecto se usaron diferentes herramientas para poder lograr los objetivos propuestos. Para los pipelines usamos GitHub Actions,
impementamos [Prometheus](https://prometheus.io) en la aplicacion para generar metricas y [Grafana](https://grafana.com) para poder visualizarlas.

![image](https://github.com/user-attachments/assets/2f9c3b0b-2643-4055-8530-3938c82fc86b)

### Prometheus

![image](https://github.com/user-attachments/assets/291311e8-4e14-45cc-b238-6b07735e4f7d)

Prometheus es un software que permite monitorizar ciertos datos de la aplicación, para linker estamos monitorizando la cantidad de peticiones que se realizan a cada endpoint expuesto por la aplicación y cuanto tardan estas peticiones. Prometheus esta dentro del codigo de linker en la clase [main.go](https://github.com/co-eiv-devsecops/linker-1-app/blob/main/cmd/api/main.go), donde se genera el historial y se expone el endpoint /metrics para que luego el servidor de pormetheus pueda acceder a este y almacenar las metricas. Mas detalles de la infraestructura son dados en la pagina de la [arquitectura](https://github.com/co-eiv-devsecops/linker-1-app/wiki/Arquitectura) de linker.

### Grafana

![image](https://github.com/user-attachments/assets/ef25c26a-b50b-4286-986f-3ebde5dc4764)

Grafana no permite generar un dashboard en el que pedimos las metricas a prometheus y logramos ver el estado de linker. Se puede acceder a Grafana a travez del puerto 3000 en las maquinas virtuales, pero este acceso solo esta permitido para los 4 integrantes de linker-1 y si se quiere solicitar un acceso a Grafana es necesario ponerse en contacto con ellos.

Una breve imagen de Grafana en funcionamiento es la siguiente:

![image](https://github.com/user-attachments/assets/70896de1-2bf4-48a0-8cd0-526e5bbdcf9e)
