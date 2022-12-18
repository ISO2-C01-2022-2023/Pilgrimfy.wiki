En esta iteración tratamos el primer caso de uso correspondiente al requisito funcional 4 (Información sobre los caminos).

# Requisitos

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de diciembre.

El actor de este caso de uso será el peregrino, el cuál podrá acceder a esta funcionalidad para recibir información acerca de los caminos predefinidos.

El usuario podrá seleccionar un camino de un listado, el cual tendrá que cumplir con los requisitos marcados por el peregrino, como pueden ser los kilómetros máximos, kilómetros mínimos y origen.

# Análisis

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de diciembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):
* Modelo: Dispondremos de un objeto DAO_Camino el cuál utilizaremos para acceder a nuestra base de datos.
* Vista: IU_PeregrinoInfoCaminos, en esta interfaz el peregrino podrá filtrar a través de un formulario. Tras presionar el botón de buscar caminos se mostrará por la interfaz los caminos posibles. Después de que el peregrino seleccione un camino se mostrará información del mismo.
* Controlador: Contralador_PeregrinoInfoCaminos que recibirá la petición de la interfaz y actuará en consecuencia.

El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:

![image](https://user-images.githubusercontent.com/115094288/206280399-44c1c0f2-46a4-4ce6-94bc-340b11338195.png)

# Diseño
Realizado por Jorge López y Alonso Villamayor a 9 de diciembre.

![image](https://user-images.githubusercontent.com/115094288/208316508-2537e4b5-08d3-4072-85fb-9c03e8088ef3.png)

# Implementación

Realizado por Jorge López y Alonso Villamayor a 9 de diciembre.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
### Capa de Presentación
* IU_PeregrinoInfoCaminos

## Servidor
### Capa de Dominio
* Controlador_PeregrinoInfoCaminos
* Cliente
### Capa de Persistencia
* DAO_Camino

## Pruebas

Realizadas por Víctor Ortega Gómez y Carlos Romero Navarro a 10 de diciembre.

Para las pruebas del sistema de información sobre los caminos, se plantean 4 clases de pruebas, una por cada clase actora en el CDU.
Las clases serían las siguientes:

`IU_PeregrinoInfoCaminosTest: Para el comprobar el funcionamiento de la interfaz`

`controladorPeregrinoInfoCaminosTest: Para comprobar el gestor del dominio `

`DAO_CaminoTest: Para comprobar el acceso a base de datos`

`ClienteTest: Para comprobar los cambios del cliente`