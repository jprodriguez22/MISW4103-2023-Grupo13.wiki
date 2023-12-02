<table class="tg">
<thead>
  <tr>
    <th class="tg-lnkr" colspan="3"><strong>Kraken</strong></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-9wq8" rowspan="2"><img src="https://raw.githubusercontent.com/TheSoftwareDesignLab/Kraken/master/reporter/assets/images/kraken.png" alt="Image" height="250"></td>
    <td class="tg-ux68">Pros</td>
    <td class="tg-0pky">* Al estar integrado con , permite crear pruebas por medio del lenguaje Gherkin, que sirven como la base para la construcción de la lógica de las pruebas, haciendo más orgánica la filosofía de TDD<br><br>* Por su integración con WebdriverIO, Kraken permite ejecutar pruebas con comandos por teclado como tab, enter, escape, entre otros; y la selección compuesta de atributos en distintos elementos<br><br>* Probablemente la ventaja más poderosa de Kraken es la posibilidad de ejecutar pruebas en paralelo en diferentes navegadores y dispositivos que se pueden comunicar entre sí<br><br>* Genera reportes automáticos e interactivos en formato .html que muestran el paso a paso de la prueba<br><br>* Debido a la forma en la que opera, es compatible con prácticamente cualquier librería que simplifique la escritura de la lógica de las pruebas<br><br>* Tiene una integración orgánica con Faker para textos simples, sin embargo, también permite la importación de Faker para escritura compleja como Lorems, fechas o imágenes</td>
  </tr>
  <tr>
    <td class="tg-ux68">Contras</td>
    <td class="tg-0pky">* El último commit de Kraken, a día de hoy, fue el 7 de abril de 2022. Esto provoca que Kraken tenga interacciones extrañas con librerías más actualizadas y la versión más reciente de Node.JS<br><br>* Debido a su desactualización, no es posible ejecutar una secuencia de features sin usar un script externo que haga las pruebas. Esta funcionalidad está integrada en Kraken, sin embargo, no funciona con la versión 16 de Node.JS<br><br>* La construcción de las pruebas lógicas tiene una curva de aprendizaje más alta ya que se tiene que realizar en 2 lenguajes diferentes (Gherkin para los features, Javascript para la lógica y POM)</td>
  </tr>
  <tr>
    <th class="tg-lnkr" colspan="3"><strong>Cypress</strong></th>
  </tr>
  <tr>
    <td class="tg-9wq8" rowspan="2"><img src="https://images.g2crowd.com/uploads/product/image/large_detail/large_detail_10f53e90961b98df0191922f13efd135/cypress.png" width="300"></td>
    <td class="tg-ux68">Pros</td>
    <td class="tg-0pky">* Es una librería moderna con una comunidad grande, por lo que tiene ejemplos claros y diferentes casos documentados<br><br>* Permite la generación de imágenes a demanda en la prueba y de  de cada prueba<br><br>* Reduce significativamente la curva de aprendizaje al simplificar y unificar las funciones utilizadas en el lenguaje de la librería<br><br>* Permite la programación de pruebas comunes a diferentes casos de validación. Por ejemplo, hacer que el login se haga siempre antes de una ejecución<br><br>* Cuenta con funciones y atributos que simplifican la selección de elementos en páginas ya que cuenta con recursión integrada y filtros, al estilo de un query</td>
  </tr>
  <tr>
    <td class="tg-ux68">Contras</td>
    <td class="tg-0pky">* Cypress&nbsp;&nbsp;permite la integración completa de POM debido a su filosofía, de manera que no es posible separar completamente la semántica y la lógica de la prueba<br><br>* La función de escritura de funciones especiales es limitada. Por ejemplo,&nbsp;&nbsp;es posible usar tab sin instalar un&nbsp;&nbsp;externo<br><br>* La integración de librerías como Faker de forma directa no es posible, por lo que toca recurrir a Lodash para generar texto automático<br><br>* La instalación de plugins requiere de la manipulación de diferentes archivos<br><br>* No permite seleccionar elementos usando la ruta xPath</td>
  </tr>
</tbody>
</table>