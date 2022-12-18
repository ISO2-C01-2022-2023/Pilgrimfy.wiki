# Requisitos

Realizado por Víctor Ortega Gómez y Carlos Romero Navarro a 13 de diciembre.

Tras analizar el caso de uso que nos preocupa en esta iteración (CDU 6 - Mostrar la información de la etapa en curso y sobre las etapas en curso), llegamos a la conclusión de que los requisitos de este serán los siguientes:

- Saber los datos sobre la posición, duración y dirección de la etapa.
- Que los datos mencionados anteriormente se actualicen de forma automática. 

# Análisis

Realizado por Víctor Ortega Gómez y Carlos Romero Navarro a 13 de diciembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):

Vista: IU_InfoEtapaEnCurso en esta interfaz el peregrino podrá visualizar datos sobre la etapa que está realizando. Se le mostrará un panel con los distintos datos como la posición, el camino en el que está, el tiempo de etapa... Además, la información se actualizará en tiempo real, sin necesidad de refrescar la página.
Controlador: Contralador_PeregrinoInfoCaminos que recibirá la petición de la interfaz y actuará en consecuencia.
El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:
Modelo: Dispondremos de un objeto DAO_Etapa el cuál utilizaremos para acceder a nuestra base de datos.

![image](https://user-images.githubusercontent.com/92088673/208315996-7fc9e141-4ab6-4318-9ce4-2af08d8f2b2f.png)
