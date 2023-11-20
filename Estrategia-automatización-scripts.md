Debido a la gran cantidad de código escrita en la semana 5, uno de los retos era hacer la actualización de los códigos para darles la capacidad de tomar screenshots con nombres fijos, de manera de poder armar el set-up para las pruebas de regresión. Para ello se optó por construir un script simple en python, compuesto de 2 funciones, 1 para Kraken y otro para Cypress. 

## Set-up
Se organizaron las features construidas en carpetas, separando los features originales en una carpeta de backup para tomar siempre el mismo origen y realizar las debidas modificaciones. Adicionalmente, debido a que se realizó la migración de Ghost a un servidor de pruebas en la nube, se hizo la migración masiva de todo el código que conteniera la URL original en localhost

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/559adfa6-933b-4b27-ac2d-aad9fa8b3030)

## Kraken
Para Kraken se construyó una función que busca específicamente los prefijos "Given, When, Then y And". De esta manera se inserta un texto que llama a la función en la versión específicada de Ghost. 

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/2292f2d5-6b12-4e51-9249-f30d209605de)

## Cypress
Para Cypress la diferencia radica en la llamada a partir de las funciones utilizadas en los scripts, de esta manera se garantiza que en cada línea dónde se haga el llamado, se inserte la función cypress.screenshot() con la ruta y nombre específicado

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/1bca12b3-6aa3-4bbf-aae8-d8fce10fb3f8)

## Backstop
Debido a que backstop requiere de hacer una comparación masiva de más de 100 imágenes, se automatizó un script para poder cargar al archivo backstop.json que implementa en la URL de referencia la ruta original de Ghost 3 y en la URL la parte de Ghost 5. 

![imagen](https://github.com/jprodriguez22/MISW4103-2023-Grupo13/assets/142239371/513ab47c-b9bd-4ece-92c4-4d0ac767ffed)

