# Requisitos

Realizado por Jorge y Alonso (10 de noviembre)

La iteración 2 corresponde al caso de uso 2 y el requisito funcional 2. 
Se han descrito como "Gestión de Reservas", lo que significa que el sistema debe ser capaz de gestionar toda la información relacionada con una reserva.

El pelegrino será el usuario encargado de realizar una reserva.

El pelegrino debe ser capaz de:

- Visualizar la lista de albergues disponibles para su reserva
- Insertar una nueva reserva
- Modificar información de una reserva
- Eliminar una reserva

# Análisis 

Realizado por Jorge y Alonso (10 de noviembre).
Para la fase de análisis seguimos el modelo vista-controlador:

*Vista: Employee_IU, una clase que interactuará con el empleado.

*Control: controlador_InfoReserva_empleado y controlador_InfoReserva_servidor. 
		Estas dos clases configurarán las funcionalidades de este caso de uso.

*Entidad: Reserva, que implicará la persistencia.

A continuación se muestran los diagramas correspondientes:

- Añadir un nuevo perfil de negocio, que representa un negocio
![image](https://user-images.githubusercontent.com/115094288/205633355-1496e70f-c08c-460f-a4be-e931a1d9f89b.jpeg)
)
- Editar la información de un perfil de negocio
![image](https://user-images.githubusercontent.com/115094288/205633512-d5c70965-1e5d-4b74-b883-a649c9936baa.jpeg)

