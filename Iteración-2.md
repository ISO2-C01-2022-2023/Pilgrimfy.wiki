# Requisitos

Realizado por Jorge y Alonso (22 de noviembre)

La iteración 2 corresponde al caso de uso 2 y el requisito funcional 2. 
Se han descrito como "Gestión de Reservas", lo que significa que el sistema debe ser capaz de gestionar toda la información relacionada con una reserva.

El peregrino será el usuario encargado de realizar una reserva.

El peregrino debe ser capaz de:

- Visualizar la lista de albergues disponibles para su reserva
- Insertar una nueva reserva
- Modificar información de una reserva
- Eliminar una reserva

# Análisis 

Realizado por Jorge y Alonso (22 de noviembre).

Para la fase de análisis seguimos el modelo vista-controlador:

* Vista: Employee_IU, una clase que interactuará con el empleado.

* Control: controlador_InfoReserva_empleado y controlador_InfoReserva_servidor. 
		Estas dos clases configurarán las funcionalidades de este caso de uso.

* Entidad: Reserva, que implicará la persistencia.

A continuación se muestran los diagramas correspondientes:

- El siguiente diagrama corresponde al análisis de la Iteración 2

![image](https://user-images.githubusercontent.com/115094288/205634273-ff8561ca-c14e-4827-b80e-b04475cbaa97.jpeg)

# Diseño
Realizado por Carlos y Víctor (25 de Noviembre)

![WhatsApp Image 2022-12-07 at 21 16 54](https://user-images.githubusercontent.com/92174955/206286786-0202a856-0409-45fd-9acc-3008593518db.jpeg)

# Implementación

Realizado por Carlos y Víctor (1 de Diciembre)

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:
## Cliente
### Capa de Presentación
* IU_AddReserva
* IU_BorrarReserva
* IU_ModificarReserva
* IU_MostrarInfoReservas

## Servidor
### Capa de Dominio
* GestorReserva
* Negocio 
* Reserva 
* Usuario 
### Capa de Persistencia
* DAO_Negocio
* DAO_Reserva
* DAO_Usuario

# Pruebas

Realizado por Benedicto Tapetado y Guillermo Santos a 4 de diciembre.

Se ha realizado un informe de pruebas en el constan: los parámetros analizados, los posibles valores de entrada, la cobertura elegida y los casos de prueba.
Se adjuntan fragmentos del documento agregado a la carpeta test del módulo It2:
![image](https://user-images.githubusercontent.com/115094288/208315740-4cdf7572-3256-4f72-9fe1-548bb4bd4b5f.png)
![image](https://user-images.githubusercontent.com/115094288/208315755-fa09974a-c014-416c-9ace-42df2fac9da4.png)
![image](https://user-images.githubusercontent.com/115094288/208315766-b6b989f2-9658-4fba-98e1-9131c0b55c02.png)



