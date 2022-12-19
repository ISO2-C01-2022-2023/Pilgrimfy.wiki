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

Realizado por Alonso Villamayor y Jorge López a día 19 de diciembre.

Se han añadido los siguientes componentes al sistema:
> Parte del cliente:
> > * Presentación: IU_EstadisticasGenerales.
> > * Dominio: control_EstadisticasGenerales, Negocio y Estadísticas.

> Parte del servidor:
> > * Persistencia: DAO_Estadisticas.








