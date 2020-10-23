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
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/prometheuslogo.png" width="500" margin-left="auto">
</p>
Primero buscamos que es prometheus y para que sirve, leyendo la página oficial:
https://prometheus.io/docs/introduction/overview/

Entendiendo las ideas básicas del software, buscamos un video explicativo para entender mejor como funciona:
https://www.youtube.com/watch?v=h4Sl21AKiDg&ab_channel=TechWorldwithNana 

<p align="center">
<img src="https://raw.githubusercontent.com/tpII/2020-ps-4.2-prometheus-grafana/master/Im%C3%A1genes/grafanalogo2.png" width="500">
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
Al ser un proyecto de software, los únicos componentes de hardware serán las computadoras que correrán las máquinas virtuales y el servidor de prometheus y grafana.







































