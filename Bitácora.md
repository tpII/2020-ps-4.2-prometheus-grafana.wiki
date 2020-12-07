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
version: "2"
services:
  grafana:
    image: grafana/grafana:latest
    container_name: monitoring_grafana
    ports:
      - "3000:3000"
    volumes:
      - ./data/grafana:/var/lib/grafana
    links:
      - prometheus
    restart: always
  
  prometheus:
    image: prom/prometheus:latest
    container_name: monitoring_prometheus
    volumes:
      - ./data/prometheus/config:/etc/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    ports:
      - "9090:9090"
    restart: always
~~~  

Donde el cambio se presenta en la sección "command" de la imagen de Prometheus. Se levanta el archivo de configuración *prometheus.yml*, donde se especifica la IP de las RPi a monitorear (donde se encuentra corriendo el Node-Exporter):  
~~~
[...]

scrape_configs:

  - job_name: 'prometheus'
    
    scrape_interval: 5s
    
    static_configs:
            - targets: ['192.168.0.6:9100']              # [IP:Port] para levantar las métricas del Node-Exporter.
              labels:
                      hostname: Raspi-1
            - targets: ['192.168.0.6:9101']
              labels:
                      hostname: Raspi-2   
~~~

 
 ## 16/11/2020
 #### Instalación de la herramienta Node exporter
 Para exportar las métricas de las RPi a monitorear (uso de CPU, memoria, disco, etc.), se instalará la herramienta Node_exporter de Prometheus en cada una de ellas. De esta manera, el exportador de métricas es la única herramienta que necesita ser instalada en las máquinas virtuales.  

 Se optó por realizar una instalación directa en las RPi, sin utilizar Docker. 
 * Como guía de instalación usamos el siguiente enlace:
    ``https://medium.com/@prashant.vats/how-to-install-node-exporter-on-ubuntu-16-04-a087496767ed`` 
    el cual tuvimos que ir adaptando según algunas diferencias de recursos/compatibilidades con la guía de instalción.
 
 Algunas de las modificaciones que hubo que hacer a la instalación fueron: 

 * Descargar node_exporter manualmente desde la página oficial de github (https://github.com/prometheus/node_exporter/releases), ya que el link utilizado en la guía no funcionaba.
 * Utilizar la versión de intel 386 en vez de la amd64, ya que simula ser un sistema de 32 bits.
 * Cambiar el usuario y grupo a pi, ya que es el usuario y grupo por defecto de nuestro Raspberry Pi OS

Todo el resto funcionó perfectamente, inclusive al reiniciar la máquina virtual, node_exporter se inicializaba junto con el sistema.


## 18/11/2020
#### Comunicación de Node_exporter con prometheus
Luego de instalar node_exporter en la máquina virtual, empezamos a hacer pruebas de su funcionamiento, para esto, primero utilizamos el software netstat, para ver si el puerto 9100 estaba en estado LISTEN. Efectivamente, el puerto 9100 estaba en estado LISTEN, pero utilizando el protocolo TCP6, como se muestra en la siguiente imágen.

<div align="center">
<em>Puertos abiertos en la máquina virtual</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20proyecto%20final/puertos.jpg" width="800">
</p>

Al ver esto, decidimos configurar erroneamente Prometheus para que acceda a la máquina virtual a través de IPV6, lo que hizo que no funcione y nos costó bastante tiempo de debugging, hasta que investigando descubrimos que había que usar IPV4. Una vez configurado Prometheus con IPV4 no hubo más problemas y logramos ver las métricas de la máquina virtual.

Al estar todo funcionando, inclusive Prometheus comunicandose con la máquina virtual, se decidió hacer un clon de dicha máquina virtual, vinculando el puerto 9100 de la misma con el puerto 9101 de la máquina host. Prometheus se configuró para comunicarse con esta máquina virtual también, lo cual funcionó perfectamente.

## 20/11/2020
#### Prueba de funcionamiento y configuración inicial
Una vez instalados todas las herramientas y comprobar su correcto funcionamiento de manera independiente, procedimos a comprobar el funcionamiento completo del sistema, para verificar la comunicación y transporte de información. Una vez están todos los servicios andando y las RPi funcionando con el exportador de métricas, la configuración se realiza únicamente desde la herramienta Grafana. Lo primero a realizar es la creación del Data Source, eligiendo a Prometheus como fuente de datos 


<div align="center">
<em>Data Source de Prometheus</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/Data%20Source%20-%20Grafana.png" width="500">
</p>

Una vez creado el Data Source, procedemos con la creación del Dashboard. Este será nuestro tablero de control, donde luego agregaremos los paneles con las métricas a monitorear:

<div align="center">
<em>Dashboard de Grafana</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/crear%20Dashboard%20-%20Grafana.png" width="500">
</p>


## 23/11/2020 y 24/11/2020
#### Configuración de paneles
 Una vez creado el Dashboard, comenzamos con la creación de paneles para el monitoreo de las métricas. Primero elegimos las métricas que se van a monitorear, las principales serán:
 * Uso de CPU
 * Tamaño y uso de Disco
 * Tamaño y uso de memoria RAM
 * Tiempo de actividad del sistema (RPi en funcionamiento)
 * Subida y bajada de Red  

En este punto, se recomienda estudiar las características básicas del lenguaje de consulta de Prometheus, **PromQL**, en:  
* https://prometheus.io/docs/prometheus/latest/querying/basics/  

Luego, comenzamos a crear los primero paneles:

<div align="center">
<em>Crear panel en Grafana</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/crear%20panel%20-%20Grafana.png" width="800">
</p>

Una vez creado el panel de observación, es posible realizar toda su configuración según gusto y necesidades. Es posible elegir entre varias formas de viasualización (estilo velocímetros, gráficos, gráficos de barra, estadísticas), como así también es posible configurar la unidad de medición, intervalos de tiempo a mostrar, etc.  
Por ejemplo, para el uso de CPU, es optó por elegir la visualización en estilo velocímetro, mostrando el porcentaje de uso (0-100%). Donde a partir del 50% se configuró un umbral donde los valores comienzan a mostrarse con color naranja y luego rojo a modo de advertencia:

<div align="center">
<em>Panel de Uso de CPU</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/metricas%20-%20Grafana.png" width="800">
</p>


## 24/11/2020
#### Definir variable para selección de RPi
Al contar con más de una RPi, se buscó la manera de definir una variable a fin de poder contar con un selector para elegir las métricas de qué RPi mostrar. De esta manera, se cuenta con un único Dashboard organizado, y se puede elegir qué RPi visualizar en cada momento. La definición de esta variable se realiza mediante una Query en la sección Configuración del Dashboard -> Variables:

<div align="center">
<em>Variable de elección de RPi</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20herramientas/variable%20-%20Grafana.png" width="800">
</p>

Como se puede observar, el nombre asignado a esta variable es "instancia", luego, dentro de las querys de cada panel, se accede como "$instancia".


## 25/11/2020
#### Label para variable definida
Al utilizar la variable en Grafana para cambiar de una RPI a la otra, notamos que solo se podía elegir cada una mediante su IP y puerto, y no mediante algún nombre descriptivo, por lo que se modificó el archivo prometheus.yml para que cada una de las RPI tenga un nombre. Se las llamó Raspi-1, y Raspi-2, a continuación se muestra la sección del archivo de configuración de Prometheus que tiene los hostname de cada una de las máquinas virtuales:

```
    static_configs:
            - targets: ['192.168.0.6:9100']              # [IP:Port] para levantar las métricas del Node-Exporter.
              labels:
                      hostname: Raspi-1
            - targets: ['192.168.0.6:9101']
              labels:
                      hostname: Raspi-2  
```

Luego, dentro de Grafana hubo que modificar la variable para que tome los valores de todos los hostname disponibles. 

<div align="center">
<em>Valores posibles de la variable en Grafana</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20proyecto%20final/valores_variable.jpg" width="200">
</p>

Otro pequeño problema que tuvimos fue que al inicializar el dashboard por primera vez, las métricas no funcionaban, ya que la variable tenía un valor nulo y había que elegir una de las 2 RPI manualmente. Esto se solucionó modificando la configuración de la variable, logrando así que se refresque cada vez que se inicializa el dashboard.

<div align="center">
<em>Configuración de refresco de la variable</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20proyecto%20final/config_variable.jpg" width="300">
</p>


## 27/11/2020
#### Configuración de paneles (continuación)
Se continuó con la configuración y organización de paneles para el monitoreo de las demás métricas. 

<div align="center">
<em>Tablero de métricas</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20proyecto%20final/tablero%20grafana.png" width="800">
</p>  


## 30/11/2020
### Informe Final
#### Proyecto
Comenzamos con la definición del proyecto. Definimos las métricas principales que se serán monitoreadas y los objetivos y alcance del mismo.

#### Materiales y Presupuesto
No necesitamos de mucho desarrollo en esta sección, se explicó que al tratarse de un proyecto casi exclusivamente de software pude desarrollarse de manera totalmente gratuita.

#### Descripción del Proyecto 
Se explican brevemente las herramientas utilizadas y el esquemático utilizado de guía durante la realización del proyecto, este no tuvo modificaciones al planteado en el Informe de Avance. 
Luego, se señala el hardware simulado y de qué manera se llevó a cabo dicha simulación.

## 02/12/2020
#### Guía de instalación: Proyecto y ambiente de desarrollo
No se cuenta con código fuente de desarrollo, solo con los archivos de configuración *.yml* para levantar los servicios en un contenedor de Docker.  
En cuanto a gúia de instalción, se señalan detalladamente los pasos para instalar todas las herramientas tanto en el servidor como en el sistema a monitorear.

#### Problemas y soluciones
Se mantuvieron los problemas señalados hasta el momento de la redacción del Informe de Avance y se agregaron los problemas que surgieron nuevos. Entre estos se encuentra la instalción y configuración de la herramienta Node_exporter.  
A su vez, en esta sección se incluye el posible trabajo a futuro para continuar con la expansión del proyecto.

## 03/12/2020
#### Organización de los paneles de Grafana 
Antes de continuar con la redacción del informe, se congifuraron los paneles de visualización en Grafana. Se definieron filas que incluyen más de un panel cada una, según la información mostrada:

<div align="center">
<em>Tablas de métricas</em>
</div>
<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/capturas%20proyecto%20final/tablas%20grafana.png" width="800">
</p> 

Dejando el tablero listo para la realización del video.

## 04/12/2020
#### Material en formato gráfico y de video
Casi terminando la redacción del informe final, se agregaron capturas de las herramientas funcionando, instalación, configuraciones, etc.

## 07/12/2020
#### Conclusiones
Por último, se redactó la sección conclusiones del documento, dando por finalizado la escritura del Informe Final.
#### Video
Teniendo todos los paneles configurados y organizados, se realizó la grabación del video mostrando las funciones del sistema.