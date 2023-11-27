# Consideraciones
En la ejecución de Las pruebas automatizadas con datos aleatorios se realizó la construcción de 120 escenarios de prueba, 60 construidos en Kraken y 60 construidos en Cypress, a partir de las funcionalidades que se han trabajado a lo largo del proyecto. La lista de funcionalidades pueden ser consultadas en el siguiente archivo de excel: 

[Archivo de Excel remoto](https://uniandes-my.sharepoint.com/:x:/g/personal/jp_rodriguez22_uniandes_edu_co/EetYi3PCqFdKvpZD8D_ge-QBmsHKpZmvAHcDM-Sfqg-y3Q?e=5SHwbA)

# Generación aleatoria
La generación aleatoria de datos corresponde a las 40 pruebas construidas originalmente. Estos códigos se construyeron como pruebas positivas para garantizar el funcionamiento de las funcionalidades descritas en semanas anteriores. La estrategia de generación consistió en hacer uso de la integración de Kraken con Faker, empleando cadenas de texto en Gherkin que luego se integraban al conjunto de steps de la aplicación gracias a la implementación de Cucumber. Un ejemplo es el siguiente:

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/1a04d27d-de17-487d-b69c-d3c64161ad5a)

Para el caso de Cypress, se optó por usar la integración de lodash en cypress para generar valores aleatorios que se integraban a cadenas de texto

# Generación de datos a priori y dinámicos
Para la construcción de los datos a priori y dinámicos se utilizó la herramienta Mockaroo, construyendo un conjunto de esquemas los cuales se exportaron como un archivo .json para las pruebas a priori; y usando una conexión directa a la API de los esquemas para hacer las pruebas dinámicas. Esto se hizo por medio de una interfaz común tanto a Kraken como a Cypress:

> Código base de la interfaz "de Mockaroo" al momento de la escritura de esta entrada. Se observa la forma de importación de los archivos almacenados 

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/f1905965-26b1-49e0-9910-b24d30bc0ebe)


> Enlaces de los esquemas importados por API

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/1bda6e5e-5373-4fde-af02-684d63a89bf0)


El código muestra como al inicio de una prueba se puede hacer la importación de los datos de acuerdo a la estrategia, ahorrando significativamente la carga de código a programar en las pruebas y facilitando la posibilidad de adicionar nuevos esquemas de manera sencilla

# Estructura Kraken
Para cada conjunto de estrategias se hizo una separación de los archivos en carpetas de features y en steps diferentes, concatenandose todo en un único archivo de steps para conseguir la adecuada ejecución de la suite de 60 pruebas.

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/3c40ce8b-bb69-4032-82a5-ded419ceacf0)
> Estructura de las pruebas en Kraken. Se observa el manejo separado por estrategia y el uso de POM de forma generalizada para la ejecución

# Estructura Cypress
Cypress usó una estructura muy similar a la de Kraken, con pruebas segmentadas por estrategia y una interfaz para la data generada por Mockaroo. La diferencia principal entre Cypress y Kraken es el manejo de las promesas en las funciones asíncronas. En Cypress se implementó para cada prueba dinámica el uso de la función cy.wrap, la cuál permitía el manejo de la promesa y por tanto el retorno de la respuesta de la API:

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/0e9f027b-2e29-4753-9f7e-bdc57a70dd1a)

Para los datos a priori si es posible hacer una importación síncrona y directa