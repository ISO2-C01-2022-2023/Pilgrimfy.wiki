# Requisitos

Realizado por Benedicto Tapetado y Guillermo Santos a 18 de diciembre.

Este caso de uso se centrará en la gestión de estadísiticas útiles que generan los peregrinos o dueños de los
negocios durante el uso de la aplicación. El actor interessado en este tipo de información serán los propios
dueños de Pilmgrimfy, que utilizarán dicha información para tareas de mantnimiento.

Los dueños de Pilmgrimfy podrán ver la cantidad de negocios y peregrinos registrados en la aplicación,
pudiendo filtrar entre ellos mediante diferentes parámetros. 
Además, podrán seguir y analizar las reseñas de los peregrinos sobre los diferentes servicios que se
le ofrecen.

Entre estos servicios se encuentra el grado de conformidad que han tenido los clientes con los negocios
que han visitado. De esta forma los dueños de Pilgrimfy podrán promocionar los negocios con mejores
resultados.

# Análisis

Realizado por Benedicto Tapetado y Guillermo Santos a 18 de diciembre.

Seguimos utilizando el modelo vista-controlador (MVC):

* Modelo: Mediante el objeto DAO_Estadisticas obtendremos la información requerida en la base de datos.
* Vista: Con la interfaz IU_EstadisticasGenerales cualquiera de los dueños de Pilgrimfy podrá acceder a los datos
que necesite, filtrando por tipo y localización de los negocios, por usuarios totales y usuarios activos
en el caso de los peregrinos y por nota en el caso de los comentarios de los peregrinos.
* Controlador: Controlador_EstadisticasGenerales mostrará la información solicitada.

![Análisis_it7](https://user-images.githubusercontent.com/115094288/208312976-c409d4ee-5e90-4637-8f9d-09e5ad5dd36d.PNG)

# Diséño
Realizado por Alonso Villamayor y Jorge López a día 19 de diciembre
![Captura de pantalla 2022-12-19 095929](https://user-images.githubusercontent.com/114908143/208399218-5f1693b8-b092-4531-a08b-cfe09e5e70f0.png)

# Implementación
Realizado por Alonso Villamayor y Jorge López a 19 de Diciembre.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:
## Cliente
### Capa de Presentación
* IU_EstadisticasGenerales
## Servidor
### Capa de Dominio
* Negocio
* Estadísticas
* control_EstadisticasGenerales

### Capa de Persistencia
* DAO_Estadisticas

# Pruebas

Realizadas a 19 de diciembre por Víctor Ortega Gómez y Carlos Romero Navarro

Para las pruebas del sistema de estadísticas del administrador, se plantean 6 clases de pruebas, una por cada clase actora en el CDU.
Las clases serían las siguientes:

`IU_EstadísticasGeneralesTest : Para el comprobar el funcionamiento de la interfaz`

`control_EstadisticasGeneralesTest: Para comprobar el gestor del dominio `

`DAO_EstadísticasTest: Para comprobar el acceso a base de datos`

`ClienteTest : Para comprobar los cambios del cliente`

`EstadísticaTest: Para comprobar el funcionamiento de esta nueva clase `

`NegocioTest: Para comprobar el funcionamiento de la clase` 




