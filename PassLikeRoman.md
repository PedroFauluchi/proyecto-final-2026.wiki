# 1. INTRODUCCIÓN

## 1.1 Objetivo

El videojuego **“Pass like Román”** aplica como el primer proyecto a realizar dentro de las materias **Proyecto Informático II, Programación Orientada a Objetos y Análisis de Sistemas**.

Con el juego se busca entretener pero a la vez lograr una complejidad que requiera un trabajo y desarrollo importante.

Este videojuego de fútbol trata sobre realizar pases desde un jugador hacia su compañero, y este mismo compañero, al siguiente. Así de manera sucesiva, es decir, hasta que el pase sea errado.

Para el mecanismo de lanzamiento vamos a tomar el lanzamiento de estilo **“Angry Birds”**, en el cual se arrastra una línea punteada que define la trayectoria.

Esa misma línea se muestra hasta un rango cercano al jugador, es decir, no se podrá ver toda la trayectoria, sino que se ve dentro de un radio alrededor del jugador.

Cada jugador va a tener estadísticas de:

- Potencia
- Recepción
- Pase
- Efecto

Por otro lado existe un mecanismo de recepción, que actúa mediante un arco que cubre al jugador receptor, de color verde.

El lenguaje que vamos a utilizar es **Java (JDK 21)**, y el objetivo es que el juego se pueda ejecutar en **Windows** al menos.

---

## 1.2 Alcance

Lo que queremos alcanzar es conseguir un videojuego que tenga características y mecánicas similares a **Angry Birds**, pero que la temática del videojuego sea de fútbol y que tenga varios aspectos e interacciones dentro del mismo.

Dentro del juego habrá un menú principal donde estarán las opciones:

- Empezar partido/juego
- Tienda de camisetas/skins
- Selección de estadio
- Configuración
- Salir del juego

La tienda contará con camisetas o skins con distintos valores según sus estadísticas.

Cada una de estas camisetas/skins hace referencia al fútbol argentino, incluyendo el equipamiento de los **30 equipos de la Primera División y los 36 de la Primera Nacional**.

Otro menú funcionará para seleccionar el estadio que queremos que aparezca en el fondo mientras jugamos.

Por ahora los estadios que queremos implementar son los de los cinco grandes:

- Boca Juniors
- River Plate
- Independiente
- Racing
- San Lorenzo

También existirá una opción de configuración para poder cambiar algún control, quitar la música o quitar el sonido del juego.

Por último estará la opción de salir del juego, que tendrá un submenú en el cual se preguntará si realmente se desea salir o no.

### Funcionalidades y mecánicas

El juego contará con las siguientes funcionalidades:

- **Sistema de recepción:** representado por un arco de color verde alrededor del jugador receptor, cuya amplitud varía según la estadística de Recepción del personaje activo.
- **Estadísticas por skin:** Efecto, Precisión, Potencia y Recepción. Cada kit de equipo otorga valores distintos en estas cuatro categorías.
- **Obstáculos de entorno:** lluvia, niebla, viento y tormenta eléctrica. Cada uno afecta de distinta manera la trayectoria o la visibilidad durante el pase.
- **Obstáculos espontáneos:** arquero fijo en plataforma intermedia, jugador interceptor con movimiento, cono barrera, pared de neumáticos, ráfaga de viento puntual y defensor de cartón.
- **Sistema de monedas:** se otorgan al completar pases exitosos, con recompensas adicionales escaladas según la dificultad del obstáculo superado, entre +15 y +120 monedas por ronda.

---

# 2. DESCRIPCIÓN DE LA PROPUESTA

Dentro del juego, cuando empezás a jugar, se inicia una **“partida infinita”**.

Nuestra idea no es que existan niveles, sino que sea un juego constante y que solo se pierda cuando se erra el pase o un obstáculo impide realizarlo.

También se utilizará un sistema de monedas y compra de skins dentro del juego.

Nuestra idea es tomar mecánicas y acciones similares al videojuego **“Angry Birds”**.

Vamos a realizar una investigación y utilizar módulos parecidos a los del videojuego. En cuanto al desarrollo del programa, primero consideramos necesario definir las herramientas de programación que utilizaremos y luego realizar el desarrollo.

---

## 2.1 Tácticas de trabajo

Para el desarrollo del proyecto se plantea una metodología de trabajo cooperativa basada en la comunicación absoluta de cada pequeño detalle y cada pieza mínima de código que modifique cualquier miembro.

Tenemos planeado dividir el trabajo en **4 etapas importantes**.

### Etapa 1 – Núcleo de mecánicas

En esta etapa se realizará:

- Implementación del motor de física del proyectil.
- Implementación de la trayectoria parabólica.
- Detección de colisión entre la pelota y el arco de recepción.
- Cálculo del puntaje en función de la precisión del pase.

### Etapa 2 – Interfaz y navegación

En esta etapa se realizará:

- Desarrollo del menú principal.
- Pantalla de selección de estadio.
- Datos descriptivos de los estadios:
  - Capacidad
  - Club
  - Ciudad
- Pantalla de gameplay.
- HUD con:
  - Puntaje
  - Monedas

### Etapa 3 – Obstáculos y sistema de economía

En esta etapa se realizará:

- Integración de los efectos climáticos como variables que modifican parámetros físicos del lanzamiento.
- Implementación de obstáculos espontáneos.
- Aparición aleatoria de obstáculos por ronda.
- Sistema de recompensas en monedas según la dificultad de los elementos superados.

### Etapa 4 – Tienda y personalización

En esta etapa se realizará:

- Implementación de la tienda de skins.
- Personalización de jugadores.
- Implementación de cuatro balones históricos.
- Preview de acción de cada skin.
- Visualización de estadísticas de:
  - Efecto
  - Precisión
  - Potencia
  - Recepción

---

## 2.2 Gráficos o bocetos ilustrativos

Las imágenes utilizadas en la propuesta representan **bocetos conceptuales del aspecto visual del juego**.

No constituyen el modelo final de las interfaces ni los gráficos definitivos, sino que representan una aproximación preliminar y orientativa de la distribución de los elementos en pantalla.

Debido a ciertos problemas con la capacidad de la inteligencia artificial utilizada para generar las imágenes, existen algunos errores de coherencia entre ellas.

Sin embargo, en cuanto a los botones y el aspecto general, representan lo que buscamos realizar.

---

## 2.3 Otros aspectos a tener en cuenta

### Balones históricos

El juego incluye cuatro balones cosméticos:

- Tango del 78
- Jabulani 2010
- Brazuca 2014
- Al Rihla 2022

Estos balones no modifican las físicas del pase, sino que representan una personalización visual ligada a la historia del fútbol mundial.

### Estadios del fútbol argentino

Cada estadio tendrá:

- Nombre real
- Capacidad
- Club asociado
- Ciudad

El estadio actuará como fondo del gameplay.

Los efectos climáticos, como lluvia, niebla y viento, se representarán visualmente sobre el estadio seleccionado.

### Equilibrio de estadísticas

La suma de puntos de atributos de cada skin variará su distribución entre las cuatro categorías.

Esto busca garantizar que ningún kit, dentro de los que tienen un mismo precio en monedas/créditos, sea dominante en todos los aspectos.

De esta manera se busca promover decisiones estratégicas por parte del jugador.

Intentaremos que los jugadores con mejores estadísticas sean jugadores importantes históricamente, aunque esto puede ser subjetivo para cada fanático del fútbol.

### Controles

El mecanismo de lanzamiento funcionará únicamente con **mouse**, utilizando el sistema de **arrastrar y soltar**.

---

# 3. APORTES

En esta sección se enumeran las contribuciones que surgen a raíz del desarrollo del tema propuesto, considerando qué se aportará a lo ya existente y qué aspectos pueden representar una mejora o una idea innovadora.

## Sistema de obstáculos híbridos

Uno de los aspectos que consideramos único es el **sistema de obstáculos híbridos**.

La combinación de obstáculos ambientales, como:

- Lluvia
- Niebla
- Viento
- Tormenta

con obstáculos de agentes, como:

- Arquero
- Interceptor
- Defensor de cartón
- Cono

dentro de la misma ronda genera situaciones impredecibles.

Esto busca aumentar significativamente la rejugabilidad y evitar el sentimiento de juego repetitivo.

## Temática local y cultural

A diferencia de la mayoría de videojuegos de fútbol disponibles, **Pass Like Román** hace foco en el fútbol argentino.

El juego incorporará:

- Estadios reales de primera división.
- Balones históricos.
- Kits de equipos locales.

Esto busca dotar al juego de una identidad cultural reconocible para el público objetivo, trasladando el foco central de FIFA/UEFA hacia la AFA y el fútbol argentino.

## Skins con impacto en la jugabilidad

En lugar de limitarse a cambios estéticos, cada kit de equipo modifica las estadísticas de:

- Efecto
- Precisión
- Potencia
- Recepción

Esto convierte la elección de una skin en una decisión estratégica y aporta profundidad al juego.

## Arco de recepción

El indicador del arco del jugador receptor varía según el atributo de recepción del personaje seleccionado.

Esto permite que la estadística de Recepción tenga un impacto directo en la mecánica principal del juego.

## Economía escalonada

El sistema de recompensas diferenciadas según la dificultad del obstáculo superado incentiva el riesgo calculado.

De esta manera se busca añadir profundidad estratégica al bucle principal de juego.
