
# Propuesta y planteamiento del proyecto

## Introducción

Las redes sociales son una ventana al mundo electoral. Si bien las elecciones no se ganan en el mundo virtual, miles de opiniones son moldeadas por la información publicada en estas. El número de seguidores e interacciones en redes sociales suele ser un medidor de popularidad entre candidatos políticos. El problema viene a la hora de medir la veracidad de estos seguidores y su real capacidad de influencia en la elección.


## Caraterización de los datos

Basándonos en varios artículos que podrá ver en la bibliografía, creemos que varias de las pistas para encontrar cuentas con una veracidad dudosa son las siguientes:

1. Actividad: La actividad de estas posibles cuentas falsas suele comportarse de manera extraña. La actividad puede ser calculada como el número de tweets sobre la cantidad de días desde su creación. Si este numero supera los 50, 72 o 144 tweeets por día, se considera como actividad sospechosa dependiendo del criterio que se use.

2. Foto de perfil: La mayoría de cuentas falsas no suelen tener una foto de perfil asociada.

3. Velocidad de retweets: Las cuentas falsas suelen retwittear un mismo tweet a la misma hora.

4. Fecha de creación: Las cuentas falsas suelen ser creadas en una misma fecha.

5. Contenido en común: Un grupo de cuentas falsas presenta un comportamiento muy similar. Suelen retwittear los mismos posts, se retwittean entre ellos o se siguen mutuamente.


### What?

Teniendo en cuenta lo anterior. Los datos que queremos recolectar de twitter temporalmente son los siguientes:

Tabla candidatos:

* Id - Categórico
* Timestamp - Ordinal Secuencial
* Número de followers - Cuantitativo Secuencial
* Número de tweets - Cuantitativo Secuencial
* Profile Pic - Categórico

Tabla Seguidores:

* Id - Categórico
* Fecha de creación - Ordinal Secuencial
* Id candidato - Categórico
* Número de followers - Cuantitativo Secuencial
* Número de friends - Cuantitativo Secuencial
* Profile Pic - Categórico

Tabla Tweets:

* Id - Categórico
* Fecha de creación - Ordinal Secuencial
* Id candidato - Categórico
* Texto - Categórico
* Hashtags - Categórico

Tabla Retweets:
* Id - Categórico
* Id Tweet Original - Categórico
* Fecha de creación - Ordinal Secuencial
* Id candidato - Categórico
* Id autor - Categórico
* Texto - Categórico
* Hashtags - Categórico

Network - interacciones

**Nodos**: Items de la tabla Seguidores
**Links**: Hay un link entre un seguidor y otro en caso de que se hayan retweeteado mutuamente.
  Atributos de los links:
    * Cantidad de retweets: el valor con la cantidad de retweets que han hecho entre si los seguidores.
 
### Why?

* **Discover** **Features** (picos de seguidores) entre el número de seguidores por candidato a través del tiempo.
* **Compare** **Trends** entre el número de seguidores por candidato a través del tiempo.
* **Discover** **Topologies** (clusters) entre los seguidores de un candidato (donde los seguidores están conectados por una cantidad de retweets dada por parámetro).
* **Discover** **Features** (picos) en las fechas de la creación en los seguidores de un candidato.
* **Discover** **Features** (clusters) entre los followers y los friends de los seguidores de un candidato.
* **Discover** **Features** (picos de interacciones) entre la cantidad de retweets de los tweets de los candidatos por segundo.
* **Compare** **Features** (cantidad de followers sin foto) entre los candidatos    

## Propuesta de Solución - How?

* **Line chart**: Cada linea es un candidato, el eje x es el tiempo y el eje y el número de seguidores. Cada linea representa a un candidato distinto
* **Horizon chart**: Cada gráfica representa un tweet de un candidato dado, el eje x el tiempo y el eje y la cantidad de retweets.
* **Calendar view**: En cada día se muestra un color que representa la fecha de creación de los perfiles de un candidato dado.
* **Matriz de adyacencia**: Una matriz con los seguidores de cada candidato donde cada celda define si hay interacciones (retweets) entre los candidatos, y el color define qué tantas interacciones hay.
* **Bar chart**: Cada barra representa un candidato y la altura la cantidad de followers que tienen sin foto.

## Bibliografía

[Botsport: twelve ways to spot a bot](https://medium.com/dfrlab/botspot-twelve-ways-to-spot-a-bot-aedc7d9c110c)
[Tweetometro](http://tweetometro.co)