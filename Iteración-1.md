En esta iteración tratamos el primer caso de uso correspondiente al requisito funcional 1 (Login). Trataremos tanto el inicio de sesión como el registro.

## Requisitos

Realizado por Benedicto Tapetado y Guillermo Santos a 7 de noviembre.

En primer lugar debemos recordar que contamos con tres actores en nuestro sistemas (Peregrino, Negocio y administrador).

Dispondremos de la opción de registro para los nuevos usuarios de la aplicación, solo se podrán registrar peregrinos y negocios, ya que los usuarios y contraseña para el rol de administrador los suministraremos la empresa desarrolladora. Los datos que se requieren para el registro variarán dependiendo 
de si el cliente de la aplicación se quiere registrar como empresa o como peregrino.

El usuario podrá validar sus datos a través de un formulario, que cotejará los datos introducidos con los existentes en el sistema. Los datos a introducir por el cliente de aplicación serán su email y la contraseña.

## Análisis

Realizado por Benedicto Tapetado y Guillermo Santos a 8 de noviembre.

Para el análisis utilizaremos el patrón modelo-vista-controlador (MVC):
* Modelo: Dispondremos de un objeto de acceso a datos (DAO) llamado DAO_Cliente que estará conectado con la tabla correspondiente de nuestra base de datos.
* Vista: IU_ClienteLogin, en esta interfaz el usuario podrá rellenar el formulario y enviar la petición submit.
* Controlador: Contralador_ClienteLogin que recibirá la petición de la interfaz y actuará en consecuencia.

El diagrama de clase referente a este caso de uso con el patrón MVC sería el siguiente:



![](https://user-images.githubusercontent.com/115094288/200190623-7018b3a4-a884-4c9d-8ad5-c5184af0feaf.png)



