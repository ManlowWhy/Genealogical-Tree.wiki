# Pruebas Unitarias

El proyecto incorpora un conjunto de pruebas unitarias diseñadas para validar el funcionamiento interno de las principales estructuras y métodos de la aplicación. Estas pruebas garantizan que el árbol genealógico, el grafo familiar, el cálculo de edades y la lógica de parentescos funcionen correctamente aun cuando el proyecto crezca en complejidad.

Las pruebas se desarrollaron utilizando **MSTest** y se agrupan en tres archivos principales:

- EdadTests.cs
- GrafoFamiliarTests.cs
- RelacionesArbolTests.cs

A continuación, se detallan una por una, explicando qué hace cada prueba, qué se busca asegurar y qué parte del proyecto valida.

---

## 1. Pruebas del cálculo de edad (EdadTests.cs)

Estas pruebas verifican el funcionamiento del método interno CalcularEdad ubicado en **FormRegistro**, utilizando PrivateType para probar un método privado estático.

### **1.1 CalcularEdad_FechaCorrecta_RegresaEdadReal**
**Objetivo:**  
Verifica que cuando se ingresa una fecha válida de nacimiento, el método devuelve la edad correcta.

**Qué valida:**  
- Cálculo correcto basado en `DateTime.Today`
- Diferencias de años según si la persona ya cumplió años o no
- Comportamiento normal del método

**Relevancia en el proyecto:**  
Garantiza que el campo "Edad" en el formulario siempre muestre el valor correcto.

---

### **1.2 CalcularEdad_FechaFutura_RegresaCero**
**Objetivo:**  
Verificar que si el usuario selecciona por error una fecha futura, la aplicación devuelva 0 años.

**Qué valida:**  
- Manejo de fechas incorrectas  
- Protección contra datos inválidos  
- Comportamiento esperado cuando el input viola la lógica del proyecto  

**Relevancia:**  
Evita edades negativas y asegura integridad en el formulario de registro.

---

## 2. Pruebas del grafo familiar (GrafoFamiliarTests.cs)

Estas pruebas validan el funcionamiento de la clase GrafoFamiliar, que almacena nodos por parentezco y gestiona la red geográfica de miembros.

Cada prueba inicia con GrafoFamiliar.Nodos.Clear() para garantizar independencia.

---

### **2.1 AgregarNodo_AgregaCorrectamente_NuevoNodo**
**Objetivo:**  
Garantizar que al añadir un nodo familiar nuevo, este se agrega correctamente al diccionario de nodos.

**Qué valida:**  
- Que la clave del parentezco exista después de la inserción  
- Que el objeto almacenado sea exactamente el nodo añadido  
- Integridad del diccionario de nodos

**Relevancia:**  
Asegura que el grafo registre todos los nodos necesarios para el mapa.

-----------------------------

### **2.2 AgregarNodo_MismoParentezco_ReemplazaPorUltimoInsertado**
**Objetivo:**  
Verificar qué ocurre si dos personas se registran con el mismo parentezco primaria (Madre, Padre, etc.).

**Qué valida:**  
- Que el grafo siempre conserve el nodo más reciente para un parentezco duplicado  
- Que no existan claves repetidas  
- Comportamiento consistente del registro de nodos

**Relevancia:**  
Evita errores en la visualización del mapa, donde cada parentezco funciona como una clave única.

---

## 3. Pruebas de relaciones familiares y niveles generacionales (RelacionesArbolTests.cs)

Estas pruebas validan la lógica que clasifica el parentezco por niveles generacionales, invocando el método privado ObtenerNivelGeneracional mediante PrivateObject.

El método se encuentra dentro de **FormRegistro**.

---

### **3.1 ObtenerNivelGeneracional_ClasificaCorrectamente_Parentescos**
**Objetivo:**  
Verificar que cada tipo de parentezco sea asignado al nivel generacional correcto.

Se prueban los siguientes casos:

| Parentezco | Nivel esperado |
|------------|----------------|
| Abuela     | 0 |
| Madre      | 1 |
| Hija       | 2 |
| Primo      | 3 |

**Qué valida:**

- Que el método interno reconoce palabras clave en el parentezco  
- Que cada clasificación se mapea al nivel correcto  
- Que el algoritmo funciona aun cuando no existe una categoría directa  
- Que el método no depende de la interfaz ni de formularios

**Relevancia:**  
Esta lógica es fundamental para la organización del árbol y para futuros módulos donde se podrían mostrar diagramas o agrupaciones familiares.

---

### **3.2 Limpieza del grafo después de las pruebas**
La clase incluye un método `Limpiar()` que restablece `GrafoFamiliar.Nodos`.  
Forma parte de la preparación del entorno y demuestra buenas prácticas de aislamiento entre pruebas.

---

# Conclusión

Las pruebas unitarias implementadas cubren todas las áreas críticas del proyecto:

- **Integridad de datos personales** 
- **Consistencia del grafo familiar**   
- **Corrección de la lógica genealógica**  

Estas pruebas no solo validan el comportamiento actual, sino que aseguran que futuras mejoras en la lógica del proyecto no rompan funcionalidades existentes, cumpliendo así con el requerimiento de calidad solicitado en la especificación oficial del Proyecto 2.

- [Principal](./Home)