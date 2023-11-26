## Consideraciones
En la ejecución de Las pruebas automatizadas con datos aleatorios se realizó la construcción de 120 escenarios de prueba, 60 construidos en Kraken y 60 construidos en Cypress, a partir de las funcionalidades que se han trabajado a lo largo del proyecto. La lista de funcionalidades pueden ser consultadas en el siguiente archivo de excel: 

Para la construcción de los datos priori y dinámicos se utilizó la herramienta Mockaroo, construyendo un conjunto de esquemas los cuales se exportaron como un archivo .json para las pruebas a priori; y usando una conexión directa a la API de los esquemas para hacer las pruebas dinámicas. Esto se hizo por medio de una interfaz común tanto a Kraken como a Cypress:

> Código base de la interfaz "de Mockaroo" al momento de la escritura de esta entrada. Se observa la forma de importación de los archivos almacenados 

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/f1905965-26b1-49e0-9910-b24d30bc0ebe)


> Enlaces de los esquemas importados por API

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/1bda6e5e-5373-4fde-af02-684d63a89bf0)


El código muestra como al inicio de una prueba se puede hacer la importación de los datos de acuerdo a la estrategia, ahorrando significativamente la carga de código a programar en las pruebas y facilitando la posibilidad de adicionar nuevos esquemas de manera sencilla

## Kraken
### Estructura
Para cada conjunto de estrategias se hizo una separación de los archivos en carpetas de features y en steps diferentes, concatenandose todo en un único archivo de steps para conseguir la adecuada ejecución de la suite de 60 pruebas.

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/3c40ce8b-bb69-4032-82a5-ded419ceacf0)
> Estructura de las pruebas en Kraken. Se observa el manejo separado por estrategia y el uso de POM de forma generalizada para la ejecución

Por otra parte, para las pruebas con datos priori y dinámicos, se construyó una interfaz entre los archivos .json y las API generadas por Mockaroo


### Generación aleatoria
La generación aleatoria de datos corresponde a las 20 pruebas construidas originalmente. Estos códigos se construyeron como pruebas positivas para garantizar el funcionamiento de las funcionalidades descritas en semanas anteriores. La estrategia de generación consistió en hacer uso de la integración de Kraken con Faker, empleando cadenas de texto en Gherkin que luego se integraban al conjunto de steps de la aplicación.