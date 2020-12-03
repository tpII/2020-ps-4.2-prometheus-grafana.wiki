## 24/9/2020
Elegimos el proyecto PS-4.2. Implementación de monitoreo de Raspberry Pi con Prometheus y Grafana.
Los integrantes del grupo serán:
* Arreche, Cristian
* Blasco, Federico

El profesor a cargo del proyecto es Gastón Maron

## 25/9/2020
### Investigación
Comenzamos a investigar sobre las herramientas que vamos a tener que utilizar, qué software y qué hardware necesitaremos. 
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/imagenes%20esquema/prometheus.png" width="500" margin-left="auto">
</p>
Primero buscamos que es prometheus y para que sirve, leyendo la página oficial:  

https://prometheus.io/docs/introduction/overview/

Entendiendo las ideas básicas del software, buscamos un video explicativo para entender mejor como funciona:
https://www.youtube.com/watch?v=h4Sl21AKiDg&ab_channel=TechWorldwithNana 

<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/imagenes%20esquema/grafana.png" width="500">
</p>

Investigamos sobre la plataforma Grafana, su alcance y utilización:
https://grafana.com/grafana/  


Tuvimos la oportunidad que uno de los integrantes cursó la materia "Internet de las Cosas" y ya había utilizado este software con anterioridad, lo que nos hizo más fácil entenderlo.


## 26/9/2020
### Investigación (continuación)
Continuamos con la investigación de las herramientas necesarias para el proyecto. Hablando con el profesor decidimos que las Raspberry Pi serán virtualizadas con algún software como VirtualBox

#### VirtualBox 
Ambos habiamos utilizado este software antes, por lo que procedimos directamente a descargar las imágenes de Raspberry Pi OS (Raspbian) para simularlas.

#### Docker
Ambos habíamos trabajado con contenedores de Docker. Realizamos un repaso de su utilización. La idea es utilizar docker-compose para que la configuración de los contenedores sea más simple.

### Plan de Proyecto 
#### Introducción
Comenzamos con el desarrollo del Plan de Proyecto. Con las investigaciones realizadas anteriormente, redactamos la introducción del mismo. 
#### Objetivos
Establecimos los objetivos principales y secundarios del proyecto. Detallando las herramientas a utilizar y las métricas que se pretenden monitorear de las RasPi. 


## 27/9/2020
### Plan de Proyecto (continuación)
#### Esquema gráfico
Realizamos el esquema gráfico del proyecto. Investigando el componente de Prometheus "Node_Exporter", decidimos que las RPI exporten sus métricas para no tener corriendo Prometheus y Grafana dentro de las RPI, a fin de que no afectar su performance. 

<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/esquema.png" width="500">
</p>

#### Identificación detallada de las partes
Al ser un proyecto de software, los únicos componentes de hardware serán las computadoras que correrán las máquinas virtuales y el servidor de prometheus y grafana. El resto de las partes del proyecto serán distintos software, como contenedores de docker o máquinas virtuales.

#### Tareas iniciales
Las tareas iniciales definidas fueron:
* Simular varias RPI con VirtualBox.
* Crear un contenedor de docker en el servidor Linux.
* Instalar Prometheus y grafana dentro del contenedor.

## 28/9/2020
Entrega del Plan de Proyecto mediante la plataforma Ideas.

## 05/10/2020
#### Comienzo de las tareas iniciales
* Simular varias RPI con VirtualBox:
Con la imagen de Raspbian, levantamos dos instancias en VirtualBox. 
Como se sabe, estamos trabajando a distancia, por lo que una manera de que ambos integrantes tengamos acceso a las RPI, es mediante el protocolo SSH. Por eso procedimos a abrir los puertos de cada una de las máquinas virtuales donde están corriendo las RPI, así como tambien en el router para poder acceder desde afuera.

###### Pruebas desde Chascomús
<div align="center">
<em>Conexión por SSH a la máquina virtual 1</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/SSH%20RPI_1.png" width="500">
</p>

<div align="center">
<em>Conexión por SSH a la máquina virtual 2</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/SSH%20RPI_2.png" width="500">
</p>

###### Máquinas virtuales en La Plata
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/PruebasSSH.png">
</p>

## 08/10/2020
#### Comienzo de las tareas iniciales (continuación)
* Crear contenedor de Docker e instalar Prometheus y Grafana.
Como habiamos comentado, la idea era utilizar Docker-Compose para que la configuración de los contenedores y servicios sea más simple. Instalamos el software:

<div align="center">
<em>Versión de docker-compose instalada</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/docker-compose.jpeg" width="500">
</p>

De esta manera, procedimos a configurar el archivo .yml para directamente levantar los servicios de Grafana y Prometheus dentro del contenedor. Como primer prueba, utilizamos un .yml que también instala otras herramientas que no nos interesan (InfluxDB, Telegraf, MySQL), la idea es comprobar que Grafana y Prometheus funcionen correctamente para luego instalar solo estas dos. Utilizamos el siguiente comando:
<div align="center">

`docker-compose up -d`

</div>
Donde cada servicio queda corriendo en los puertos 3000 (Grafana) y 9090 (Prometheus):

<div align="center">
<em>Contenedores de docker funcionando</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/servicios%20docker.jpeg" width="800">
</p>

Ya quedaron todas las herramientas instaladas funcionando, listas para comenzar con su correspondiente configuración. El siguiente paso era probar los servicios en su puerto correspondiente:

<div align="center">
<em>Servicio de Grafana en el puerto 3000</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/grafana.jpeg" width="800">
</p>

<div align="center">
<em>Servicio de Prometheus en el puerto 9090</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/prometheus.jpeg" width="800">
</p>

A modo de prueba, levantamos un dashboard en Grafana que utilice como datos de entrada a Prometheus, así determinamos que las herramientas funcionan correctamente:

<div align="center">
<em>Dashboard de Grafana con Prometheus</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/dashboard%20grafana.jpeg" width="800">
</p>


## 19/10/2020
#### Comienzo de desarrollo del informe de avance
*Se trabajó en Google Drive para desarrollar el informe de manera conjunta.*
Se redactó una idea general de cada inciso. No se agregaron imágenes ni capturas. 

## 23/10/2020 y 24/10/2020
#### Desarrollo y acomodo del informe de avance
* Se acomodaron y agregaron detalles a las secciones del informe
* Se agregaron capturas de pantalla de las tareas realizadas
* Se grabó el video de el recorrido del proyecto hasta el momento.

El informe está listo para ser entregado. 


## 09/11/2020
#### Reinstalación de servicios en Docker
Como habiamos mencionado en la sección de tareas iniciales (08/10/2020), el archivo .yml utilizado en un principio para levantar los servicios, incluía algunas herramientas que no nos interesan. De esta manera, comenzamos con la reinstalación de los servicios en Docker solo con las dos herramientas que son de nuestro interés:
* **Grafana:** No necesitaba mayores cambios que la configuración utilizada en un principio.  
* **Prometheus:** La configuración principal es la misma. La complejidad se presenta al momento de tener que vincular el sistema de Node-Exporter para levantar las métricas de las RPi.  
 
Guardamos la configuración básica del .yml con ambos servicios, y prodecemos a investigar la conexión con el Node-Exporter.

## 13/11/2020
#### Reinstalación de servicios en Docker (continuación)
El objetivo es que los servicios de Grafana y Prometheus corran en un servidor aparte, no dentro de las RPi, a fin de no condicionar su rendimiento. Esto lleva a una configuración extra para el servicio de Prometheus, ya que este es el encargado de levantar las métricas enviadas por Node-Exporter. A continuación, vemos el *docker-compose.yml* utilizado: 
~~~
prometheus:
    image: prom/prometheus:latest
    container_name: monitoring_prometheus
    restart: unless-stopped
    volumes:
      - ./data/prometheus/config:/etc/prometheus/
      - ./data/prometheus/data:/prometheus
    command:
      - '-config.file=/etc/prometheus/prometheus.yml'
      - '-storage.local.path=/prometheus'
    expose:
      - 9090
    ports:
      - 9090:9090
  
grafana:
    image: grafana/grafana:latest
    container_name: monitoring_grafana
    restart: unless-stopped
    links:
      - prometheus:prometheus
    volumes:
      - ./data/grafana:/var/lib/grafana
    ports:
      - 3000:3000
~~~  

Donde el cambio se presenta en la sección "command" de la imagen de Prometheus. Se levanta el archivo de configuración *prometheus.yml*, donde se especifica la IP de las RPi a monitorear (donde se encuentra corriendo el Node-Exporter):  
~~~
[...]

scrape_configs:
  - job_name: 'prometheus'
    scrape_interval: 120s
    static_configs:
         - targets: ['192.168.0.6:9100']     # [IP:Port] para levantar las métricas del Node-Exporter.
~~~

