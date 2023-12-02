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
    <td class="tg-0pky">* La herramienta de Kraken está construida de tal modo que pueda escalar y ser compatible con múltiples plataformas. Adicionalmente, puede adaptarse a ambientes tecnológicos distintos, permitiendo la realización de pruebas en variados contextos.
<br /><br />
*La herramienta de Kraken implementa un protocolo de señalización que facilita la coordinación óptima de la comunicación entre múltiples dispositivos. 
<br /><br />
* Esta estrategia es primordiall para validar escenarios complejos que involucran la interacción y colaboración .
<br /><br />
* La herramienta de Kraken se desempeña con un enfoque de caja negra, lo cual vislumbra la no necesidad de acceder al código fuente de la aplicación que se requiere probar. Con lo cual se obtiene flexibilidad e independencia del acceso al código.
<br /><br />
*La herramienta de Kraken trabaja en ambientes que gestionan comunicaciones entre usuarios, versiones diferentes de una aplicación. Adicionalmente, permite la verificación de todas las posibles interacciones.</td>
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