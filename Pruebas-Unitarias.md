# Pruebas Unitarias

El proyecto incorpora un conjunto de pruebas unitarias diseñadas para validar el funcionamiento interno de las principales estructuras y métodos de la aplicación. Estas pruebas garantizan que el árbol genealógico, el grafo familiar, el cálculo de edades y la lógica de parentescos funcionen correctamente aun cuando el proyecto crezca en complejidad.

El proyecto cuenta con **10 pruebas unitarias**, distribuidas en tres módulos principales:

- **EdadTests (3 pruebas)**
- **GrafoFamiliarTests (4 pruebas)**
- **RelacionesArbolTests (3 pruebas)**

A continuación, se detallan una por una, explicando qué hace cada prueba, qué se busca asegurar y qué parte del proyecto valida.

-------------------------

## 1. Pruebas del cálculo de edad (EdadTests.cs)

Estas pruebas verifican el funcionamiento del método interno CalcularEdad ubicado en **FormRegistro**, utilizando PrivateType para probar un método privado estático.

-------------------------

  **1. CalcularEdad_CuandoCumpleEsteAño_RegresaEdadCorrecta**
**Valida:**  
Que una persona que cumple años durante el año actual tenga la edad correcta incluso si aún no cumple su cumpleaños en la fecha de prueba.

**Prueba el método:**  
CalcularEdad.

**Importancia:**  
Evita errores cuando alguien está cerca de cumplir años.

-------------------------

 **2. CalcularEdad_CuandoCumplemanana_RegresaEdadCorrecta**
**Valida:**  
Que si el cumpleaños es al día siguiente, la edad regresada sea la correcta (sin adelantarse al cumpleaños).

**Prueba el método:**  
CalcularEdad

**Importancia:**  
Confirma que la aplicación no suma edad antes de tiempo.

-------------------------

 **3. CalcularEdad_FechaFutura_RegresaCero**
**Valida:**  
Que si el usuario ingresa accidentalmente una fecha futura, la edad calculada sea 0, evitando inconsistencias.

**Prueba el método:**  
CalcularEdad

**Importancia:**  
Evita edades negativas y mantiene integridad en el registro.

-------------------------

## 2. Pruebas del grafo familiar (GrafoFamiliarTests.cs)

Estas pruebas validan el funcionamiento de la clase GrafoFamiliar, que almacena nodos por parentezco y gestiona la red geográfica de miembros.
Cada prueba inicia con GrafoFamiliar.Nodos.Clear() para garantizar independencia.

-------------------------

  **4. AgregarNodo_ConPadre_CreaRelacionCorrecta**
**Valida:**  
Que al agregar un nodo con referencia a un padre, la relación entre ambos se cree correctamente en el grafo.

**Prueba el método:**  
GrafoFamiliar.AgregarNodo()

**Importancia:**  
Comprueba que las relaciones familiares se registran en la estructura del grafo.

-------------------------

 **5. AgregarNodo_InsertaConClaveCorrecta**
**Valida:**  
Que el nodo se agregue usando su parentezco como clave dentro del diccionario `Nodos`.

**Prueba el método:**  
AgregarNodo

**Importancia:**  
Evita claves incorrectas o inconsistentes en la estructura interna.

-------------------------
  **6. AgregarNodo_MismoParentezco_ReemplazaPorUltimoInsertado**
**Valida:**  
Que cuando dos personas tienen el mismo parentezco principal, el segundo nodo reemplace al primero en la clave correspondiente.

**Prueba el método:**  
AgregarNodo

**Importancia:**  
Evita duplicados y garantiza la actualización correcta del grafo.

-------------------------

 **7. AgregarNodo_PadreNoExiste_NoCreaRelacion**
**Valida:**  
Que si se intenta agregar un nodo hijo cuyo padre no existe en el grafo, no se cree una relación inválida.

**Prueba el método:**  
AgregarNodo

**Importancia:**  
Asegura integridad relacional dentro del grafo familiar.

-------------------------
## 3. Pruebas de relaciones familiares y niveles generacionales (RelacionesArbolTests.cs)

Estas pruebas validan la lógica que clasifica el parentezco por niveles generacionales, invocando el método privado ObtenerNivelGeneracional mediante PrivateObject.

-------------------------

 **8. ObtenerNivelGeneracional_ValidaCorrectamente**
**Valida:**  
Que el método privado ObtenerNivelGeneracional clasifique correctamente los niveles:

| Parentezco | Nivel |
|------------|--------|
| Abuela     | 0 |
| Madre      | 1 |
| Hija       | 2 |
| Primo      | 3 |

**Prueba el método:**  
ObtenerNivelGeneracional (método privado de FormRegistro invocado via `PrivateObject`)

**Importancia:**  
Define cómo se ordenarán visual o lógicamente los familiares en el árbol.

-------------------------

 **9. ObtenerPadresSegunParentezco_RegresaPadresCorrectos**
**Valida:**  
Que el sistema identifique correctamente quién es el padre/madre según el tipo de parentezco asignado al nodo ingresado.

**Prueba el método:**  
Un método interno manejado dentro de FormRegistro para determinar jerarquía.

**Importancia:**  
Controla la coherencia del árbol genealógico.

-------------------------

 **10. ObtenerPadresSegunParentezco_ParentescoInvalido_RegresaNulo**
**Valida:**  
Que si el parentezco ingresado no corresponde a ninguna relación padre-hijo válida, el sistema no asigne un padre erróneo.

**Prueba el método:**  
El mismo método de detección de padres que la prueba anterior.

**Importancia:**  
Evita relaciones inventadas o ciclos en el árbol.

-------------------------

# Conclusión

Las pruebas unitarias implementadas cubren todas las áreas críticas del proyecto:

- **Integridad de datos personales** 
- **Consistencia del grafo familiar**   
- **Corrección de la lógica genealógica**  

Estas pruebas no solo validan el comportamiento actual, sino que aseguran que futuras mejoras en la lógica del proyecto no rompan funcionalidades existentes, cumpliendo así con el requerimiento de calidad solicitado en la especificación oficial del Proyecto 2.

- [Principal](./Home)