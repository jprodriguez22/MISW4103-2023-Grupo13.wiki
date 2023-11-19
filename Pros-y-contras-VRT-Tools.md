<table class="tg">
<thead>
  <tr>
    <th class="tg-lnkr" colspan="3"><strong>ResembleJS</strong></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-9wq8" rowspan="2"><img src="https://camo.githubusercontent.com/c084a4c3fc5feca7b9bc6211cd11bd0c0a7c10f71b48765dd666778fd5c757b9/68747470733a2f2f7261772e6769746875622e636f6d2f72736d626c2f526573656d626c652e6a732f6d61737465722f64656d6f6173736574732f726573656d626c652e706e67" alt="Logo Resemble.js" height="200"></td>
    <td class="tg-ux68">Pros</td>
    <td class="tg-0pky">* Permite la comparación directas de imágenes ya creadas <br><br> 
      * Se puede integrar en códigos compuestos con cualquier programa de testeo E2E como Kraken, Cypress, Pupeteer o Playwright <br><br>
      * La comparación de imágenes solo requiere la invocación de un método ya incluido con la librería, haciendo que los códigos sean de muy baja complejidad <br><br>
      * Es altamente configurable ya que permite ignorar variaciones en el color, el antialiasing o ajustar la tolerancia, entre otros parámetros.
    </td>
  </tr>
  <tr>
    <td class="tg-ux68">Contras</td>
    <td class="tg-0pky">* La comparación extrae únicamente una imagen con las diferencias, por lo que se requiere construir el código para generar un reporte<br><br>
* Aunque su curva de aprendizaje es baja, requiere conocimientos en programación con alguna plataforma de pruebas E2E</td>
  </tr>
  <tr>
    <th class="tg-lnkr" colspan="3"><strong>BackstopJS</strong></th>
  </tr>
  <tr>
    <td class="tg-9wq8" rowspan="2"><img src="https://garris.github.io/BackstopJS/assets/lemurFace.png" width="300"></td>
    <td class="tg-ux68">Pros</td>
    <td class="tg-0pky">* Cuenta con integración directa con Playwright, haciendo que no sea necesaria la ejecución de pruebas separadas<br><br> 
* Tiene la capacidad de entregar un reporte html que muestra las imagenes en ambas versiones y la comparación de manera integral<br><br>
* El reporte HTML automáticamente muestra si la prueba de regresión pasa o no, según los parámetros de configuración escogidos<br><br>
* Tiene funciones avanzadas integradas como la importación de cookies para construir escenarios de prueba específicos
    </td>
  </tr>
  <tr>
    <td class="tg-ux68">Contras</td>
    <td class="tg-0pky">* Debido a su estructura de pruebas por medio de archivos de configuración, Backstop tiene una curva de aprendizaje más alta con respecto a Resemble<br><br>* Solo permite la ejecución de pruebas en Chrome<br><br>Aunque tiene integración con playwright, no cuenta con integración en otras librerías de prueba E2E, haciendo su implementación más compleja
    </td>
  </tr>
</tbody>
</table>