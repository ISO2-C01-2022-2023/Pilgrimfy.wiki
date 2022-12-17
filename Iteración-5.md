# Requisitos
Realizado por Jorge y Alonso (12 de diciembre)

El actor principal para este caso de uso será el peregrino, el cual a través de la funcionalidad podrá visualizar las diferentes etapas disponibles desde su ubicación.
El usuario podrá seleccionar la etapa mediante un listado dependiendo de sus intereses como: puntos de interés, alberges, restaurantes.
Por lo tanto el peregrino deberá tener la información:
* Posición actual
* Lista de puntos de interés

# Análisis
Realizado por Jorge y Alonso (12 de Diciembre)

Para el análisis se ha utilizado el patrón de diseño Modelo Vista controlador (MVC):
* Modelo: DA0_Etapa, el cual se usara para acceder a la base de datos, realizando las consultas y devolviendo los valores
* Controlador: control_Planificación etapas: Recibirá la petición de la interfaz y actuará en consecuencia.
* Vista: IU_planificarEtapa: Interfaz que mostrar la lista de etapas para el usuario.



![Captura de pantalla 2022-12-12 155531](https://user-images.githubusercontent.com/114908143/207077272-6d2d7a81-83e2-4db3-ab1c-217b8d0df166.png)

# Implementación
Realizado por Carlos y Víctor (15 de Diciembre)

Se han creado e integrado en el proyecto, a partir del diagrama de diseño, las siguientes clases:

## Capa de Presentación
* IU_PlanificarEtapa

## Capa de Dominio
* Cliente
* GestorPlanificacion
* PuntoInteres

## Capa de Persistencia
* DAO_Cliente