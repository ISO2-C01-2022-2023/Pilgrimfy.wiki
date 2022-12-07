En esta iteración tratamos el primer caso de uso correspondiente al requisito funcional 4 (Información sobre los caminos).

## Requisitos

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de diciembre.

El actor de este caso de uso será el peregrino, el cuál podrá acceder a esta funcionalidad para recibir información acerca de los caminos predefinidos.

El usuario podrá seleccionar un camino de un listado, el cual tendrá que cumplir con los requisitos marcados por el peregrino, como pueden ser los kilómetros máximos, kilómetros mínimos y origen.

## Análisis

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de diciembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):
* Modelo: Dispondremos de un objeto DAO_Camino el cuál utilizaremos para acceder a nuestra base de datos.
* Vista: IU_PeregrinoInfoCaminos, en esta interfaz el peregrino podrá filtrar a través de un formulario. Tras presionar el botón de buscar caminos se mostrará por la interfaz los caminos posibles. Después de que el peregrino seleccione un camino se mostrará información del mismo.
* Controlador: Contralador_PeregrinoInfoCaminos que recibirá la petición de la interfaz y actuará en consecuencia.

El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:


![image](https://user-images.githubusercontent.com/115094288/206280399-44c1c0f2-46a4-4ce6-94bc-340b11338195.png)
