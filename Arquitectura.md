![image](https://github.com/user-attachments/assets/b89d023e-b436-41f0-bf0a-f2ae7ee29d43)

Linker tiene una arquitectura muy sencilla:

![image](https://github.com/user-attachments/assets/53b40f24-e0e5-43d7-a2ee-ea8c19466bcf)

Linker esta desplegado en un ambiente de Oracle y son unicamente dos máquinas virtuales con un balanceador de carga.

Como podemos ver en la imagen, unicamente el ambiente de produccion esta expuesto a internet, es accesible unicamente a través de un balanceador de carga que se encarga de recibir todas las peticiones a [1.unli.ink](http://1.unli.ink).

El ambiente de desarrollo solo es accesible a través de ssh y solo los miembros de Linker pueden acceder a este. Github tiene la llave de conexión almacenada como un secreto para poder realizar los despliegues automáticos que son parde del Continuos Integration y Continuos Deployment.

## Ambientes

Las máquinas virtuales de produccion y desarrollo tiene como OS Ubuntu y cada una de estas tiene 3 servicios:

- Servicio de linker: puerto 8080
- Servidor de Prometheus: puerto 9090
- Servidor de Grafana: puerto 3000

Solo los miembros de Linker pueden acceder al servidor de Grafana ya que son los únicos con las credenciales.

