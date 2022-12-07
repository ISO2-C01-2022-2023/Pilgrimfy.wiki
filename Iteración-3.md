# Requisitos

Realizado por Carlos Romero y Víctor Ortega a día 27 de noviembre. 

En esta iteración se gestionarán cuestiones relacionadas con la gestión del perfil de un Negocio.
Por lo tanto, los requisitos detectados son:
- Añadir un nuevo perfil de negocio, que representa un negocio
- Editar la información de un perfil de negocio
- Borrar el perfil del negocio
- Mostrar la información del perfil de negocio

# Análisis 

Realizado por Carlos Romero y Víctor Ortega a día 28 de noviembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):

* Modelo: Dispondremos de un objeto de acceso a datos (DAO) llamado DAO_Negocio que estará conectado con la tabla correspondiente de nuestra base de datos.
* Vista: En cuanto a esta característica, tendremos 4 interfaces diferentes, correspondientes a cada uno de los requisitos. Estas son: 
* Controlador: En cuanto a los controladores, hay 6, 3 correspondientes al requisito **Mostrar la información del perfil de negocio**, ya que este necesita más acciones dentro de su utilidad.

A continuación se muestran los diagramas correspondientes:

- Añadir un nuevo perfil de negocio, que representa un negocio
![image](https://user-images.githubusercontent.com/92088673/201171278-904df1cc-f576-4a6c-81c8-fa3ddbc05733.png)

- Editar la información de un perfil de negocio
![image](https://user-images.githubusercontent.com/92088673/201171385-41018558-ff7b-4983-b0d0-e3b633e03ea4.png)

- Borrar el perfil del negocio
![image](https://user-images.githubusercontent.com/92088673/201171461-c48de647-9558-4191-9be4-c978d806297d.png)

- Mostrar la información del perfil de negocio
![image](https://user-images.githubusercontent.com/92088673/201171171-5abf90bf-0504-4173-8ec6-22735a0b2422.png)

# Diseño

![image](https://user-images.githubusercontent.com/115094288/206285694-ed0fd21c-4dab-4b2b-aff1-c640b41f53e2.png)
![image](https://user-images.githubusercontent.com/115094288/206285751-c1e1c619-7390-42b2-828a-3b00fdfeb336.png)
![image](https://user-images.githubusercontent.com/115094288/206285822-1192d896-4c6a-4123-9054-3299808e43d7.png)


