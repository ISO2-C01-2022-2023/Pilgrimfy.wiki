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


# 4. VERSIONADO DE LOS ARCHIVOS EN VISUAL PARADIGM

Los archivos VPP, que contienen los diagramas UML del archivo, seguirán también Major.minor.patch. Así, cada vez que pase de iteración, cuando se incluyan los diagramas correspondientes a cada iteración, se incrementará el minor. La rama más actualizada contendrá todas las versiones hasta la correspondiente a esta, para poder realizar revisiones de cambio sin comprometer la trazabilidad del proyecto.

# 5. RELEASES




