# 1. EQUIPO

El equipo está compuesto de seis integrantes que no han trabajado anteriormente en ningún proyecto en común. Este equipo es multidisciplinar, lo que quiere decir que las tareas dentro de cada iteración, se turnarán, para no saturar a ninguno y que todos se puedan poner en la piel de sus compañeros. Esto fomenta la cohesión del grupo y mejora la empatía entre sus componentes. 

El equipo trabajará en parejas, formadas por afinidad, ya que algunas sí que habían trabajado juntas en otros proyectos. Las parejas son:

- Guillermo Santos Molero y Benedicto Tapetado Díaz

- Alonso Villamayor Moreno y Jorge López Villamayor

- Víctor Ortega Gómez y Carlos Romero Navarro

Con esto, cualquiera de cada miembro de la pareja de trabajo se hace responsable de lo subido durante cada incremento, siendo considerado como trabajo de ambos. 

De la misma forma, se votan y aprueban en acta, el responsable y secretario del equipo de trabajo. Estos son:

- Responsable del proyecto - Guillermo Santos Molero: Encargado de aceptar los pull request y realizar los merge a la rama main. También tiene el deber de tomar decisiones para el proyecto, cuando el equipo no se ponga de acuerdo, nunca por su cuenta. Por último, es la persona de contacto con el cliente. 

- Secretario - Carlos Romero Navarro: Encargado de realizar la documentación general y las actas de las reuniones, así como revisar la documentación subida a la wiki en busca de errores que no cumplan la trazabilidad del proyecto.

# 2. REQUISITOS FUNCIONALES

Tras el análisis exhaustivo de la documentación aportada por el cliente, el equipo decide trabajar con requisitos funcionales que trabajen áreas generales del sistema. De esta forma, en cada requisito se podrá expandir en diversas funcionalidades, siempre en el marco de cumplimiento de este. Para mayor organización, los requisitos se han dividido en tres secciones, dependiendo al actor que las vaya a usar/necesitar. 
Así, los requisitos son:

- Uso general:
	- RF1: Login
	
- Para los dueños de negocios:
	- RF2: Gestión de reservas
	- RF3: Gestión de negocios

- Para los peregrinos:
	- RF4: Informarse sobre los caminos
	- RF5: Planificar las etapas
	- RF6: Filtrar los recursos del destino o de la ubicación que está
	- RF7: Mostrar la información de la etapa en curso y sobre las etapas en curso
	
- Para la administración:
	- RF8: Gestión de estadísticas

**Actualización**
Tras la reunión   , se decide reducir el número de requisitos, con el objetivo de disminuir el número de iteraciones y llegar a tiempo a la fecha de entrega. Con esto, se hace un análisis con el cliente y se decide eliminar el RF6 "Filtrar los recursos del destino o de la ubicación que está", que no considera importante para una primera release del sistema y la lista queda de la siguiente forma:

- Uso general:
	- RF1: Login
	
- Para los dueños de negocios:
	- RF2: Gestión de reservas
	- RF3: Gestión de negocios

- Para los peregrinos:
	- RF4: Informarse sobre los caminos
	- RF5: Planificar las etapas
	- RF6: Mostrar la información de la etapa en curso y sobre las etapas en curso
	
- Para la administración:
	- RF7: Gestión de estadísticas


# 3. ARQUITECTURA DEL SISTEMA

Teniendo en cuenta la naturaleza del sistema, donde tendremos diferentes usuarios que se conectarán de forma al remota al sistema (ya que es una página web la que ofrece el servicio) creemos que la forma más natural de realizarlo es una arquitectura cliente-servidor. Así, los distintos tipos de clientes que accederán, podrán tener un sólo sitio para todos, que se diversificará dependiendo de su rol. Aparte, podremos separar la vista de los controladores y la base de datos, que residirán en el servidor. 

# 4. CASOS DE USO E ITERACIONES

Para la gestión de los casos de uso y sus correspondientes iteraciones, el cliente nos pidió expresamente que trabajásemos en un solo CDU por iteración. De esta forma, cada caso de uso está unido a una iteración. A cada una de las iteraciones se ha asignado una prioridad en vista de su nivel de necesidad en el proyecto. Así, las prioridades han quedado:

- **Prioridad 1:**
	- RF1 (Login): Este tiene la mayor prioridad porque es esencial para el funcionamiento del sistema. Sin login nos podríamos acceder a ninguna de las demás funcionalidades. Además, el sistema de roles no podría implementarse sin esto, ya que es básico para el desempeño de su función. 

- **Prioridad 2:**	
	- RF2 (Gestión de reservas)
	- RF3 (Gestión de negocios)
	Se eligen estos dos casos, relacionados con los negocios, para poder tener una base sobre la que en un futuro el actor peregrino podrá interactuar, ya que será estos negocios los que podrá visitar durante su viaje.

- **Prioridad 3:**
	- RF4 (Informarse sobre los caminos)
	- RF5 (Planificar las etapas)
	- RF6 (Mostrar la información de la etapa en curso y sobre las etapas en curso)
	Se eligen esta serie de casos en esta prioridad porque es la siguiente fase del sistema, ya que los peregrinos ya tendrían una base sobre la que viajar, que se ha desarrollado en la prioridad anterior.


- **Prioridad 4:**
	- RF7 (Gestión de estadísticas): Por último, se desarrolla la gestión de estadísticas del administrador, que pese a ser algo importante para la gestionar todo el sistema, no se puede implementar hasta no tener el resto del sistema terminado, ya que esta parte trabaja recogiendo datos del resto del sistema. 

En resumen, podemos ver las prioridades en la siguiente tabla:

| RF | CDU | ITERACIÓN | PRIORIDAD | FUNCIÓN | 
| :---:| :----:|:-----------:|:-----------:|:---------:|
| RF1 | CDU1 | It1 | 1 | Login |
| RF2 | CDU2 | It2 | 2 | Gestión de reservas |
| RF3 | CDU3 | It3 | 2 | Gestión de negocios |
| RF4 | CDU4 | It4 | 3 | Informarse sobre los caminos |
| RF5 | CDU5 | It5 | 3 | Planificar las etapas |
| RF6 | CDU6 | It6 | 3 | Mostrar la información de la etapa en curso y sobre las etapas en curso |
| RF7 | CDU7 | It7 | 4 | Gestión de estadísticas |

# 5. DIAGRAMA DE CASOS DE USO GENERAL

Los diagramas de casos de uso generales fueron creados y aprobados en acta a día 3/11/2022, en la 5ª reunión del equipo. Estos son los siguientes:

**Diagrama general Aplicación servidor**
![image](https://user-images.githubusercontent.com/92088673/208236716-84235531-fe66-4a2d-b070-6d081b87a2e2.png)

**Diagrama general negocio**
![image](https://user-images.githubusercontent.com/92088673/208236729-067e69f3-d97d-4e55-8629-d63c24cbd279.png)

**Diagrama general peregrino**
![image](https://user-images.githubusercontent.com/92088673/208236741-4f80ec9a-c729-45ec-b7f9-cebfb5b651ea.png)

**Diagrama general administrador**
![image](https://user-images.githubusercontent.com/92088673/208236752-e0ba61d7-2646-49ce-b32c-9bec3b57cc38.png)

# 6. ESTIMACIÓN DEL TIEMPO DEL PROYECTO

Esta se crea en el marco del PDU y teniendo en cuenta la jornada semanal de 40h/persona. Cada una de las fases trabajadas por una de las parejas en cada iteración, se dividirán las horas totales entre dos, por lo que se verá a continuación es el tiempo total de trabajo. El tiempo ha sido estimado en función de lo que le ha llevado a los miembros del equipo en otros proyectos similares:

_Estimación Cliente_
|RF|CDU|PRIORIDAD|REQUISITOS|ANÁLISIS|DISEÑO|IMPLEMENTACIÓN|PRUEBAS|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|RF1|CDU1|1|3h|6h|8h|12h|5h|
|RF2|CDU2|2|3h|4h|7h|8h|7h|
|RF3|CDU3|2|2h|4h|7h|8h|7h|
|RF4|CDU4|3|2h|2h|6h|12h|5h|
|RF5|CDU5|3|1h|2h|5h|8h|5h|
|RF6|CDU6|3|1h|2h|6h|6h|4h|
|RF7|CDU7|4|1h|2h|4h|5h|3h|

_Estimación Servidor_
|RF|CDU|PRIORIDAD|REQUISITOS|ANÁLISIS|DISEÑO|IMPLEMENTACIÓN|PRUEBAS|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|RF1|CDU1|1|5h|9h|10h|21h|10h|
|RF2|CDU2|2|2h|6h|7h|12h|7h|
|RF3|CDU3|2|4h|6h|9h|12h|7h|
|RF4|CDU4|3|2h|4h|4h|8h|3h|
|RF5|CDU5|3|1h|4h|7h|10h|5h|
|RF6|CDU6|3|1h|2h|2h|4h|4h|
|RF7|CDU7|4|1h|4h|8h|11h|7h|

El tiempo total estimado, con estos tiempos, sería de 705h, o lo que es lo mismo, 28 jornadas de trabajo. Esto se ha calculado con el esfuerzo de todo el equipo. Sabiendo esto, la iteración 7 debería terminar el día 16 de diciembre. Si asumimos 5 días más para la iteración n, tendría una duración de 745h. En la siguiente imagen se puede apreciar el reparto, dentro del marco de la planificación general del proyecto.

![image](https://user-images.githubusercontent.com/92088673/208290907-069980cf-be2c-4d6c-9ddb-572794411006.png)

**NOTA ACLARATORIA:** Como se puede ver en la imagen, los días 8, 9 y 10 de noviembre, el proyecto se quedó parado. Esto es debido a que la dirección se percató de que la formación del equipo era escasa. Por ello, se impartió un curso exprés sobre testing, para poder desarrollar las pruebas con efectividad.

# 7. ESTIMACIÓN DEL COSTE DEL PROYECTO

La estimación del coste del proyecto se genera teniendo en cuenta el coste de la hora por persona, que según la 2ª reunión, es de 25€/persona. Por ello, teniendo en cuenta el total de horas (745h, como se muestra en el apartado anterior), el coste total del proyecto se estima en 9825€, incluyendo sólo las fases 1-7. Los costes asociados a la iteración 0 y n se estiman aparte, ya que se calculan como costes fijos.

# 8. CONCLUSIONES
_¿Cuánto tiempo nos llevará terminar el proyecto?_

Como vimos en el punto 6, el tiempo total de proyecto, de forma estimada y sin tener en cuenta retrasos o problemas en el desarrollo, debería de durar 28 días laborables. Esto, como dicta el calendario de planificación, empezaría el 7 de noviembre y, terminaría el 16 de diciembre.

_¿Cuánto costará el proyecto?_

El coste del proyecto base es de 9825€. A esto hay que añadirle los costes de mantenimiento
