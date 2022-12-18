# 1. DEFINICIÓN DE LAS RAMAS DE TRABAJO

La división de las ramas de trabajo, aprobada en acta en la reunión 6ª, sería la siguiente:

- Rama main, donde estará la versión más actual en cada momento, aprobada por el responsable del proyecto. 

- 7 ramas, una por iteración. Cada una de estas ramas, se generará con el contenido del main en el momento en de su nacimiento, para poder usar los contenidos ya generados.

- Rama master, donde se subirán las releases cuando estén listas.
 
# 2. VERSIONADO

La nomenclatura que usaremos es Mayor.minor.patch. Así, empezando por la 0.0.0, se incrementaría el minor por cada iteración, aumento a su vez el patch cuando hubiese cambios dentro de la misma iteración que afectasen a los componentes. 

Todo esto se decidió en la 6ª reunión del equipo.

Teniendo en cuenta lo anterior, las versiones, con sus fases correspondientes serían las siguientes:

**Iteración 1: v0.0.0 -> v.0.1.x**

**Iteración 2: v0.1.x -> v.0.2.x**

**Iteración 3: v0.2.x-> v.0.3.x**

**Iteración 4: v0.3.x -> v.0.4.x**

**Iteración 5: v0.4.x -> v.0.5.x**

**Iteración 6: v0.5.x -> v.0.6.x**

**Iteración 7: v0.6.x-> v.0.7.x**


# 3. TRANSICIÓN ENTRE RAMAS

Los merges entre ramas con la rama main, se realizarán de la siguiente forma:

1. 21 de noviembre: Para la iteración 1, se generarán todos los componentes en la rama It1 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con el Login.

2. 25 de noviembre: Para la iteración 2, se generarán todos los componentes en la rama It2 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Gestión de reservas.

3. 2 de diciembre: Para la iteración 3, se generarán todos los componentes en la rama It3 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Gestión de negocios.

4. 6 de diciembre: Para la iteración 4, se generarán todos los componentes en la rama It4 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Información sobre los caminos.

5. 9 de diciembre: Para la iteración 5, se generarán todos los componentes en la rama It5 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Planificación de la etapa.

6. 13 de diciembre: Para la iteración 6, se generarán todos los componentes en la rama It6 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Muestra de información de la etapa en curso.

7. 16 de diciembre: Para la iteración 7, se generarán todos los componentes en la rama It7 y se combinarán con el main mediante un pull request. Así, quedará en main la funcionalidad y documentación relacionadas con la Gestión de estadísticas del administrador.

8. 22 de diciembre: Para la iteración n, se generarán todos los componentes en la rama main y se pasarán a master mediante un pull request. Así, quedará en master el producto final, la versión 1.0.0.


# 4. VERSIONADO DE LOS ARCHIVOS EN VISUAL PARADIGM

Los archivos VPP, que contienen los diagramas UML del archivo, seguirán también Major.minor.patch. Así, cada vez que pase de iteración, cuando se incluyan los diagramas correspondientes a cada iteración, se incrementará el minor. La rama más actualizada contendrá todas las versiones hasta la correspondiente a esta, para poder realizar revisiones de cambio sin comprometer la trazabilidad del proyecto.

# 5. RELEASES




