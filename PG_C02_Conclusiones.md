## Conclusiones SonarCloud

Esta herramienta es la más completa de las 4 y con la que podemos ver más datos, pero eso conlleva sus inconvenientes, esta herramienta se debe de configurar correctamente o tendremos problemas de código no cargado, coverage no registrados o escaneos no realizados.
También la no existencia de videos auxiliares o de falta de manual por la propia herramienta ayuda a que sea dificil de entender para un primerizo en esta herramienta.
A pesar de ello como he comentado, es la herramienta que ofrece mayor contenido de analisis de código además de aplicar las características ISO 25000 lo cual me parece muy completo.
Recomendaría esta herramienta para alguien ya acostrumbrado a estas herramientas pero para un programador novato eligiría otra herramienta para la cobertura del código que es nuestro caso.


## Conclusiones Codebeat

Esta herramienta nos ayuda a revisar nuestro código de forma automática, tanto del uso de variables, problemas de seguridad o formato, errores de estilo, problemas de complejidad o dupliación. Otra ayuda extra que nos ofrece son las llamadas "Quick Wins", que son unas sugerencias que nos permite solucionar varios problemas de golpe haciendo un pequeño cambio. 
Codebeat ofrece además un seguimiento contínuo del código, lo cuan os permite ir actulizando el código sin tener que estar subiéndolo a la plataforma cada poco tiempo.
En definitiva, Codebeat es una herramienta muy útil, ya que nos sirve mantener nuestro código con buena calidad, con revisiones automáticas y que nos asegura que estemos realizando buenas prácticas.

## Conclusiones Codacy

Esta herramienta nos proporciona la capacidad de comprobar si nuestro codigo mantiene unos estandares, es decir no genera un gran numero de "issues, complejidad y duplicidad" respecto al codigo total.
Por otra parte nos muestra la capacidad de ver el coverage que tiene el codigo. Tambien podemos gestionar las dificultades que se nos crean a medida que realizamos commits ya que la propia herramienta te muestra los errores que disminuyes calidad al propio codigo.
Dicho esto es una herramienta sencilla de utilizar con una gran versatilidad teniendo como unica complejidad implementar el coverage del codigo, del cual no esta actualizada la documentacion con los ultimos cambios que ha tenido.


## Conclusiones Code Climate

Esta herramienta se basa en el análisis estático de código que ayuda a los equipos de desarrollo a mejorar la calidad de su código y a mantenerlo limpio y eficiente.
Además, entre sus funcionalidades mas útiles se encuentran, ofrecer métricas claras y ayudar a la detección automática de problemas en el código, integrándose sin problemas en flujos de trabajo de integración continua. 
Facilita revisiones eficientes del código, fomentando buenas prácticas de desarrollo y reduciendo costos al prevenir errores costosos.
Por todo esto es realmente útil, si fuese bien utilizado por el equipo de desarrollo.


## Conclusión de general 

Para este trabajo hemos aprendido la importancia del trabajo en grupo como de las dificultades que esto supone. Esto implica que tanto para el análisis de las métricas debíamos ponernos de acuerdo para definirlas como para realizar los commits de manera correcta. Pero también hemos trabajado individualmente para la evaluación de las herramientas, pidiéndonos ayuda entre nosotros para resoluciones de dudas prestándonos apoyo. Así, todos los elementos del grupo hemos podido aprender no solo de nuestra propia herramienta sino de las herramientas de nuestros compañeros y su desempeño.
Desde un puto de vista de análisis de las herramientas la que nos ha parecido más completa ha sido SonarCloud, esto es ya que nos propone un análisis de tanto la propia cobertura de nuestro codigo como de las métricas ISO 25000 mostrando una interfaz fácil e intuitiva para la comprensión de las características de nuestro código cuando ya le hemos importado. Pero como ya hemos comentado, la importación de esta herramienta ha tenido algunas complicaciones y para principiantes en estas herramientas si no se quieren complicar tanto a la hora de la configuración con el GitHub la herramienta de Codacy nos parece la más apropiada. En esta también se ofrece una interfaz bastante intuitiva además de que la importación de nuestro código solo debemos tener en cuenta vincularlo al repositorio de nuestro GitHub.