# Análisis
Realizado por Jorge y Alonso el lunes 12 de diciembre
El actor principal para este caso de uso será el peregrino, el cual a través de la funcionalidad podrá visualizar las diferentes etapas disponibles desde su ubicación.
El usuario podrá seleccionar la etapa mediante un listado dependiendo de sus intereses como: puntos de interés, alberges, restaurantes.
Por lo tanto el peregrino deberá tener la información:
* Posición actual
* Lista de puntos de interés

# Diseño
Realizado por Jorge y Alonso el lunes 12 de diciembre
Para el análisis se ha utilizado el patrón de diseño Modelo Vista controlador (MVC):
* Modelo: DA0_Etapa, el cual se usara para acceder a la base de datos, realizando las consultas y devolviendo los valores
* Controlador: control_Planificación etapas: Recibirá la petición de la interfaz y actuará en consecuencia.
* Vista: IU_planificarEtapa: Interfaz que mostrar la lista de etapas para el usuario.


