**Lenguaje:**

Scala 3.3.1 fue seleccionado por su capacidad de expresar patrones de diseño de manera concisa y funcional. La interoperabilidad con Java facilita la conexión con la base de datos y la manipulación de datos.

**1. Conexión a la Base de Datos:**

La implementación se basó en la utilización de la biblioteca Slick para la conexión a la base de datos NorthWind. Slick proporciona un conjunto de abstracciones para interactuar con bases de datos relacionales de manera funcional en Scala. Se estableció una conexión segura y eficiente, garantizando la integridad y seguridad de la información.

![image](https://github.com/Paulespi24/FundamentosBD/assets/116134041/6db54dc0-029d-4f4e-be5e-e9bbbc834879)

Declaramos un objeto con nombre : DatabaseExample, este extenderá de App que es una clase padre, gracias a App podemos importar ConfigFactory.load, este nos permite enlazar con nuestra base de datos, La línea de código 11, nos permite hacer la configuración de nuestra base de datos, slick.db; este nombre hace referencia:

![image](https://github.com/Paulespi24/FundamentosBD/assets/116134041/5d0514c7-ddcd-4543-b6e6-4178ee6f5969)

**2. Listado de Datos de Entidades:**

Se realizaron consultas para listar datos de las diferentes entidades presentes en la base de datos NorthWind. En la siguiente imagen realizamos una consulta general de todas las entidades presentes en la base de datos.

![image](https://github.com/Paulespi24/FundamentosBD/assets/116134041/39575852-cbab-47a9-9b07-946a7d091ef9)

[Home](https://github.com/Paulespi24/FundamentosBD/wiki)

[Acerca del Prototipo](https://github.com/Paulespi24/FundamentosBD/wiki/Base-de-Datos-Prototipo-0.1)
