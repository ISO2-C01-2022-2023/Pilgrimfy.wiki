# Requisitos

Realizado por Víctor Ortega Gómez y Carlos Romero Navarro a 15 de diciembre.

Tras analizar el caso de uso que nos preocupa en esta iteración (CDU 6 - Mostrar la información de la etapa en curso y sobre las etapas en curso), llegamos a la conclusión de que los requisitos de este serán los siguientes:

- Saber los datos sobre la posición, duración y dirección de la etapa.
- Que los datos mencionados anteriormente se actualicen de forma automática. 

# Análisis

Realizado por Víctor Ortega Gómez y Carlos Romero Navarro a 15 de diciembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):

Vista: IU_InfoEtapaEnCurso en esta interfaz el peregrino podrá visualizar datos sobre la etapa que está realizando. Se le mostrará un panel con los distintos datos como la posición, el camino en el que está, el tiempo de etapa... Además, la información se actualizará en tiempo real, sin necesidad de refrescar la página.
Controlador: Contralador_PeregrinoInfoCaminos que recibirá la petición de la interfaz y actuará en consecuencia.
El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:
Modelo: Dispondremos de un objeto DAO_Etapa el cuál utilizaremos para acceder a nuestra base de datos.

![image](https://user-images.githubusercontent.com/92088673/208315996-7fc9e141-4ab6-4318-9ce4-2af08d8f2b2f.png)

# Diseño
Realizado por Benedicto Tapetado y Guillermo Santos a 16 de diciembre.

![image](https://user-images.githubusercontent.com/115094288/208471602-f3cfd4ba-8a2a-41f0-9588-a186953628ad.png)

# Implementación
Realizado por Benedicto Tapetado y Guillermo Santos a 17 de Diciembre.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:
## Cliente
### Capa de Presentación
* IU_añadirReserva
* IU_borrarReserva
* IU_InfoEtapaEnCurso
* IU_modificarReserva
* IU_PlanificarEtapa
## Servidor
### Capa de Dominio
* Cliente
* Etapa
* PuntoInteres
* GestorPlanificacion
* controlReserva
* control_GestionInfoEtapa
### Capa de Persistencia
* DAO_Cliente
* DAO_Etapa
* DAO_Reserva
* Servidor

# Pruebas

Realizadas por Jorge López y Alonso Villamayor a 18 de diciembre.

Se plantean 6 clases de pruebas:

`AppTest: Para las pruebas de la clase 1` 

`AppTest2: Para las pruebas de la clase 2`

`AppTest3: Para las pruebas de la clase 3`

`AppTest4: Para las pruebas de la clase 4`

`AppTest5: Para las pruebas de la clase 5`

`AppTest6: Para las pruebas de la clase 5`