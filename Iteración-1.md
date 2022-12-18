En esta iteración tratamos el primer caso de uso correspondiente al requisito funcional 1 (Login). Trataremos tanto el inicio de sesión como el registro.

# Requisitos

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de noviembre.

En primer lugar debemos recordar que contamos con tres actores en nuestro sistemas (Peregrino, Negocio y administrador).

Dispondremos de la opción de registro para los nuevos usuarios de la aplicación, solo se podrán registrar peregrinos y negocios, ya que los usuarios y contraseña para el rol de administrador los suministraremos la empresa desarrolladora. Los datos que se requieren para el registro variarán dependiendo 
de si el cliente de la aplicación se quiere registrar como empresa o como peregrino.

El usuario podrá validar sus datos a través de un formulario, que cotejará los datos introducidos con los existentes en el sistema. Los datos a introducir por el cliente de aplicación serán su email y la contraseña.

# Análisis

Realizado por Benedicto Tapetado y Guillermo Santos a 8 de noviembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):
* Modelo: Dispondremos de un objeto de acceso a datos (DAO) llamado DAO_Cliente que estará conectado con la tabla correspondiente de nuestra base de datos.
* Vista: IU_ClienteLogin, en esta interfaz el usuario podrá rellenar el formulario y enviar la petición submit.
* Controlador: Contralador_ClienteLogin que recibirá la petición de la interfaz y actuará en consecuencia.

El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:

![](https://user-images.githubusercontent.com/115094288/200190623-7018b3a4-a884-4c9d-8ad5-c5184af0feaf.png)

# Diseño
Realizado por Jorge López y Alonso Villamayor a 10 de noviembre.

![image](https://user-images.githubusercontent.com/115094288/206285319-306c140a-632f-4322-9604-bebde258b3e0.png)
![image](https://user-images.githubusercontent.com/115094288/206285401-ec980b43-f2bc-44b5-97c6-502b8b6d0131.png)
![image](https://user-images.githubusercontent.com/115094288/206285480-2b9be087-1b16-4ce6-a1ee-8cff4a33534a.png)

# Implementación

Realizado por Jorge López y Alonso Villamayor a 17 de noviembre.

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Cliente
### Capa de Presentación
* IU_ClienteLogin

## Servidor
### Capa de Dominio
* Cliente
* Servidor
* Controlador_Cliente
### Capa de Persistencia
* DAO_Cliente

# Pruebas

Realizadas por Víctor Ortega Gómez y Carlos Romero Navarro a 21 de noviembre

Las pruebas de la primera iteración fueron realizadas después de la formación en testing, que hizo que el equipo generase en primer momento un informe de pruebas, en el que se incluyen los parámetros analizados, los posibles valores de entrada, la cobertura elegida y los casos de prueba.
A continuación, se muestran extractos del archivo que muestran este informe:


![image](https://user-images.githubusercontent.com/92088673/208314597-058bac54-ae12-42c1-90d9-b3d630a87427.png)


![image](https://user-images.githubusercontent.com/92088673/208314609-4e79724c-faf5-4aa1-8ed0-a6cd8a48a297.png)

![image](https://user-images.githubusercontent.com/92088673/208314618-d4c8f22b-d001-4b05-857b-8eca6c4fbb26.png)
![image](https://user-images.githubusercontent.com/92088673/208314632-f5cdacf3-d42e-48ba-b412-b67a1cd67c2e.png)