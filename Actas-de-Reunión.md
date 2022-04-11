Miembros del Equipo
* Ignacio Such Ballester
* Andrés Fonts Santana

# Acta Reunión 22.Marzo.2022
* Acordamos trabajar en un dataset que contenga reseñas de juegos de mesa publicados en mishigeek.com (https://mishigeek.com/). Capturaremos las reseñas, cogiendo datos como la fecha de publicación, la editorial, nota global, etc. Consideremos que sería interesante en supuestos como:
   * Identificar los mejores juegos publicados cada año según mishigeek.com
   * Saber qué editoriales de juegos de mesa tienen más éxito
   * Estudiar los tipos de juego de mesa según la temática/mecánica de juego por editorial, diseñador...
   * Comparar precios entre editoriales
   * Buscar un juego de mesa por puntuación y según diferentes criterios
   * etc.

* Realizaremos el web scraping con Python 3.7
   * Utilizar Miniconda3 como distribución de python sobre Python 3.7 https://docs.conda.io/en/latest/miniconda.html
   * Utilizar GitHub Desktop para interactuar con el repositorio git hub (clonar repo, hace commit, etc)

##  Borrador tareas a realizar

1. Instalación entorno python --> **Hecho!**

2. Completar preguntas pdf PRA1 (parte descriptiva) --> Ignacio trabaja un primer borrador en página Wiki de GitHub
   * Entre otras cosas, definir qué campos contendrá el dataset (año de publicación, nota global, precio, editorial, etc)
   * Para sábado 26 de marzo a las 11h tener un borrador de las preguntas 1-7 --> **Hecho!**

3. Búsqueda de librerías para _web scraping_ --> Para sábado 26 11h proponer librerías (Andrés) --> **Hecho!**

4. Estrategia a seguir para evitar el bloqueo --> **Hecho!**

5. Dividir el problema a resolver en partes --> Andrés dar más detalle de los pasos a seguir/tareas a realizar --> **Hecho!**
   * Dada una dirección web de una reseña, obtener los campos previamente definidos
   * Obtener todos los enlaces a cada una de las reseñas de mishigeek.com
      * Por ejemplo, usando regex, función recursiva, etc
   * Juntar ambas piezas para obtener el dataset

6. Preparación del vídeo, documentar y entregar --> **Hecho!**

## Otras tareas pendientes --> **Hecho!**
* Consulta de dudas --> Ignacio Such
   * Qué se nos pide en "Representación Gráfica".
   * Consultar al profesor si es necesario recibir autorización de mishigeek.com para realizar el trabajo.
   * Si es necesario, enviar correo a mishigeek informando del objetivo del trabajo y aclarar si podemos o no compartir los datos de forma pública.


# Acta de reunión 26.Marzo.2022
Tanto Andrés como Ignacio tenemos entorno listo para trabajar.

Primeras pruebas realizadas, es necesario cambiar el header del request HTTP (User Agent) para evitar el bloqueo. Hemos comprobado que analizando el sitemap.xml no obtenemos todas las reseñas.

Para evitar bloqueo hemos conseguido consentimiento del propietario de la web. No consiente compartir los datos de forma pública, pero sí realizar web scraping en su web.

Abrir y cerrar cada conexión con requests.get() es un proceso lento, pero garantiza que no saturamos el servidor por exceso de peticiones.

Dividir el problema a resolver en partes
* No es suficiente con el sitemap.xml
* Las reseñas se encuentran organizadas en ../page/<X>, podemos realizar peticiones aumentando el valor de <X> hasta recibir un error 404
* Encontramos diferentes tipos de reseñas, algunas que tienen valoraciones, otras no las tienen. Faltará decidir si analizamos todas las reseñas o dejamos de lado las que no cumplan un determinado formato. Dependerá de la complejidad y del impacto en la cantidad de datos del dataset.
* Los bloques son:
    1. Obtener todos los enlaces con reseñas y guardarlos en un fichero en formato .csv (script de python). **Responsable: Andrés Fonts** --> **Hecho!**
    2. Crear una función en python que dado un url de una reseña (variable tipo `string`) obtiene los campos definidos y devuelve un array. También será necesario obtener metadatos como fecha de publicación de la reseña en mishigeek.com **Responsable: Ignacio Such**. --> **Hecho!**
    3. Un script que abre el csv con reseñas e itera sobre la función de python (punto 2) y guarda el dataset en formato csv (NOTA: contemplar posibilidad de encriptar el dataset, usando `cipher`/`decipher`). **Responsable: Por determinar** --> **Hecho!**

* Otros cometnarios
Medir tiempo entre request y request para documentar los delays, justificar evitar el bloqueo y considerar si añadimos más delays o no...

## Tareas Pendientes para el 30.Marzo.2022
* Búsqueda sobre datasets o estudios/análisis de reseñas de juegos de mesa. En caso de no haber, buscar algún ejemplo similar. Responsable: **Andrés** --> **Hecho!**
* Subir respuestas a preguntas 1-11 en formato Markdown dentro de /doc **Ignacio** --> **Hecho!**
* Primer borrador de script para obtener los campos de una reseña de mishigeek.com --> **Hecho!**
* Primer borrador de script para obtener todas las reseñas que no estan en el sitemap.xml. --> **Hecho!**

# Acta de reunión 31.Marzo.2022
Siguientes pasos:
* Publicar borrador práctica. Responsable **Andrés** --> **Hecho!**
* Búsqueda análisis anteriores. Responsable **Andrés** --> **Hecho!**
* Relativo al código --> 
   * Empaquetar solución en formato función para el análisis de reseñas. El formato de entrada es el enlace y un string que contiene la valoración cualitativa. Llamar a la función `get_info` **Ignacio** --> HECHO!
   * Añadir capturar otros datos del juego como duración, precio, etc **Ignacio** --> **Hecho!**
   * Script que itera sobre enlaces llamando a get_info **Andrés** --> **Hecho!**








# Anexos
 
* Autorización de tratado de datos Mishigeek.com:

[Autorización Recopilación de Datos Mishigeek.pdf]
(https://github.com/andresfontsUOC/boardgame-reviews/files/8334423/Autorizacion.Recopilacion.de.Datos.Mishigeek.pdf)





