En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


**Defectos dentro de clases- Medibles**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Long Method           | clase          | BitBoard.java, initializeLeftDiagonals()            | [343 - 473](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)         | PMD CheckCode                        | Podemos ver que en el sourcemeter su valor es de 7 en CLOC.                   |
| Comments           | clase          | Move.java, execute()            | [394](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)         | PMD, CheckCode                        | Se puede ver el comentario explicando de más.                   |
| Long Class           | clase          | Move.java            | [1-580](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)        | PMD, CheckCode                        | Consideramos una clase superior a 300 lineas una clase de excesiva longitud.                   |
| Long Parameter List           | clase          | BitBoardV2.java            | [44](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoardV2.java)         |   PMD, CheckCode                      |  Esta variable tiene demasiadas variables pasadas por parametro.                  |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

**Defectos dentro de clases- Complejidad innecesaria**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Speculative Generality           | clase          | BitBoard.java, initializeLeftDiagonals()            | [343 - 473](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)         | PMD, CheckCode                        | Podemos ver que este metodo tiene una flexibilidad innecesaria, uso de LEFT_DIAGONAL_1,_2, etc.                   |
| Dead Code           | clase          | AlphaBetaWithMoveOrdering.java             | [116-117](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/ai/AlphaBetaWithMoveOrdering.java)         | PMD, CheckCode                        | Estas lineas de codigo no se utilizan.                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Duplicación**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Alternative Classes           | clase          | BitBoard.java           | [11-16](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)         | PMD, CheckCode                        | Podemos ver que esta clase inicializa las variables siempre de la misma forma y con la misma funcionalidad.                   |
| Duplicated Code           | clase          | BitBoard.java, initializeLeftDiagonals()            | [343 - 473](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)         | PMD, CheckCode                        | Podemos ver que este metodo usa siempre el mismo set para lo mismo pero con diferentes variables.                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



**Defectos dentro de clases -  Lógica condicional**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Switch Statement           | clase          | ChessBitSet.java, shift()            | [43-66](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/ChessBitSet.java)         | PMD, CheckCode                        | Podemos ver que se reitera el uso de if-else.                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases - Datos**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Primitive Obsession           | clase          | Move.java            | [1-580](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Move.java)        | PMD, CheckCode                        | Podemos ver que esta clase esta creada para un tipo determinado, y este tipo se usara en otras variables como por ejemplo en [79](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/ai/AlphaBetaWithMoveOrdering.java)                  |
| Data Clump           | clase          | AlphaBetaWithMoveOrdering.java, execute()            | [94-95](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/ai/AlphaBetaWithMoveOrdering.java)        | PMD, CheckCode                        | Podemos ver que los datos de ambas lineas son los mismos pero para calcular diferentes cosas.                   |
| Temporary Field           | clase          | AlphaBetaWithMoveOrdering.java, execute()            |  [79](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/player/ai/AlphaBetaWithMoveOrdering.java)        | PMD, CheckCode                        |  En esta linea podemos ver que esta variable es utilizada unicamente para actualizar la instancia y solo sera en determinadas ocasiones y solo esta parte de la instancia.                  |
| Data Class           | clase          | BitBoard.java, initializeLeftDiagonals()            | [343 - 473](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/bitboards/BitBoard.java)         | PMD, CheckCode                        | Podemos ver que este metodo siempre usa el metodo set().                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Herencia**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases – Responsabilidad**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
| Feature Envy           | clase          | Board.java            | [1-201](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Board.java)        | PMD, CheckCode                        | En todo el codigo de esta clase se estan usando reiteradamente las funciones de otras clases.                   |
|  Message Chains          |   clase          | Board.java, Board()             | [34](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Board.java)         |  PMD, CheckCode                       |   En esta linea podemos ver que se aplica la ley de demeter, asociado a este defecto.                  |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Adecuación al cambio**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|   Change Divergent          | clase           |  BitBoard.java, BitBoard()            | [111-112](https://github.com/amir650/BlackWidow-Chess/blob/master/src/com/chess/engine/classic/board/Board.java)            |   PMD, CheckCode                      | Se cambian todo el rato el estado de las variables, instanciando nuevos valores. No solo es en estas dos lineas sino en muchas mas.                   |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


**Defectos entre clases- Biblioteca de clases**

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
