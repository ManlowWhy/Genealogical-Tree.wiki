# Pruebas Unitarias

El proyecto incorpora un conjunto de pruebas unitarias diseñadas para validar el funcionamiento interno de las estructuras centrales de la aplicación. Estas pruebas garantizan que el árbol genealógico, el grafo familiar, el cálculo de distancias y las relaciones padre–hijo se mantengan coherentes incluso cuando el sistema crezca o se modifique en el futuro.

En total se implementaron **10 pruebas unitarias**, agrupadas en tres bloques principales:

**Bloque 1: Registro, cálculo de edad y lista global de personas**  
*(FormRegistroTests y DatosGlobalesTests) – 3 pruebas*

**Bloque 2: Grafo familiar y cálculos geográficos**  
*(GrafoFamiliarTests, FormMapaTests, FormMapaRelacionesTests) – 5 pruebas*

**Bloque 3: Relaciones familiares padre–hijo**  
*(RelacionesArbolTests) – 2 pruebas*

A continuación se detallan una por una, explicando qué hace cada prueba, qué se busca asegurar y qué parte del proyecto valida.

---

### 1. Pruebas sobre registro, edad y lista global  
*(FormRegistroTests.cs y DatosGlobalesTests.cs)*

**1. CalcularEdad_PersonaFallecida_UsaFechaDefuncion**  
**Valida:**  
Que, cuando una persona tiene registrada una fecha de fallecimiento, la edad se calcule usando esa fecha como referencia y no la fecha actual. Por ejemplo, si nació en 1980 y falleció en 2020, la edad resultante debe ser 40 años.

**Prueba el método:**  
`CalcularEdad` (método estático privado utilizado en el formulario de registro, recibiendo fecha de nacimiento y fecha de referencia).

**Importancia:**  
Garantiza que la aplicación muestre la **edad real al momento de fallecer**, que es información clave en un árbol genealógico. Sin esta prueba, un cambio en la lógica podría hacer que se calcule la edad como si la persona siguiera viva.

---

**2. ObtenerPadresSegunParentezco_Hijo_RegresaMadreYPadre**  
**Valida:**  
Que, al registrar a alguien con parentezco `"Hijo"`, el método interno devuelva exactamente la lista `["Madre", "Padre"]` como opciones válidas de progenitores.

**Prueba el método:**  
`ObtenerPadresSegunParentezco` (método privado del formulario de registro).

**Importancia:**  
Asegura que la lógica que propone posibles padres sea consistente con la estructura genealógica. Si aquí hubiera un error, el usuario podría asignar relaciones imposibles o incoherentes desde la interfaz.

---

**3. Familia_AlAgregarPersonas_SeIncrementaElConteo**  
**Valida:**  
Que la lista global `DatosGlobales.Familia` realmente almacene las personas añadidas y que el conteo refleje los elementos agregados.

**Prueba el método/estructura:**  
Colección estática `DatosGlobales.Familia`.

**Importancia:**  
Esta lista es el “repositorio central” que consumen varios formularios. Si aquí fallara, todo el resto de la aplicación (mapa, relaciones, búsquedas) trabajaría con datos incompletos o inconsistentes.

---

### 2. Pruebas del grafo familiar y cálculos geográficos  
*(GrafoFamiliarTests.cs, FormMapaTests.cs, FormMapaRelacionesTests.cs)*

**4. AgregarPersona_AgregaNodoConCedulaEnDiccionario**  
**Valida:**  
Que, al agregar una `Persona` al grafo mediante `AgregarPersona`, se cree un nodo interno y quede almacenado en el diccionario usando la **cédula** como clave. Además, se comprueba que el nodo referencia exactamente a la instancia de `Persona` que se pasó.

**Prueba el método/estructura:**  
`GrafoFamiliar.AgregarPersona` y el diccionario interno `GrafoFamiliar.Nodos`.

**Importancia:**  
Garantiza que el grafo familiar represente fielmente a las personas registradas y que las búsquedas por cédula funcionen correctamente. Si la persona no se guarda o se guarda con una clave errónea, el resto del sistema (relaciones, mapa, recorridos) no podría encontrarla.

---

**5. Conectar_CuandoAmbosExisten_LosVuelveVecinosBidireccionales**  
**Valida:**  
Que, cuando ya existen dos personas en el grafo, al llamar a `Conectar(cedulaA, cedulaB)` ambas queden registradas como vecinas una de la otra en sus respectivas listas de `Vecinos`.

**Prueba el método:**  
`GrafoFamiliar.Conectar`.

**Importancia:**  
Comprueba que el grafo no solo almacena nodos aislados, sino que también construye correctamente las conexiones entre ellos de forma **bidireccional**. Esto es clave para recorridos, cálculos de distancia y cualquier análisis de relaciones dentro del árbol genealógico.

---

**6. HaversineKm_UnGradoLatitudEnEcuador_Aprox111Km**  
**Valida:**  
Que la función de distancia geográfica `HaversineKm` devuelva aproximadamente **111 km** al medir entre dos puntos separados por 1° de latitud en el ecuador.

**Prueba el método:**  
`FormMapa.HaversineKm`.

**Importancia:**  
Confirma que las distancias mostradas en el mapa no son arbitrarias, sino que responden a una fórmula correcta. Esto es esencial para que el usuario confíe en los kilómetros que aparecen entre miembros de la familia.

---

**7. ToRad_180Grados_EsPiRadianes**  
**Valida:**  
Que la función de conversión de grados a radianes retorne exactamente π cuando se le pasa 180°.

**Prueba el método:**  
`FormMapa.ToRad`.

**Importancia:**  
Es una función auxiliar, pero crucial para que la fórmula de Haversine funcione correctamente. Un error aquí distorsionaría todas las distancias geográficas calculadas.

---

**8. RedibujarRelaciones_CreaUnaRutaYUnaEtiquetaPorRelacionValida**  
**Valida:**  
Que, al redibujar las relaciones en el mapa, por cada relación padre–hijo válida se trace una sola ruta en el overlay de rutas y se coloque una sola etiqueta con la distancia en el overlay de marcadores.

**Prueba el método:**  
`FormMapaRelaciones.RedibujarRelaciones`.

**Importancia:**  
Garantiza que lo que el usuario ve en el mapa corresponde exactamente a los datos almacenados: ni rutas duplicadas, ni relaciones omitidas. Es una prueba clave para la parte visual y geográfica del proyecto.

---

### 3. Pruebas de relaciones familiares padre–hijo  
*(RelacionesArbolTests.cs)*

**9. DefinirPadreHijo_NoCreaRelacionesDuplicadas**  
**Valida:**  
Que, si se intenta registrar dos veces la misma combinación de cédulas padre–hijo, solo se almacene una relación en la lista `RelacionesFamilia.Relaciones`.

**Prueba el método:**  
`RelacionesFamilia.DefinirPadreHijo`.

**Importancia:**  
Evita duplicados en la estructura de relaciones. Sin esta protección, el árbol genealógico podría mostrar varias líneas duplicadas entre las mismas personas y complicar el mantenimiento de los datos.

---

**10. EliminarRelacionesDePersona_EliminaTodasLasRelacionesDeLaPersona**  
**Valida:**  
Que, al llamar a `EliminarRelacionesDePersona` con una cédula específica, se eliminen todas las relaciones en las que esa persona aparece, tanto como padre como como hijo, de la lista `RelacionesFamilia.Relaciones`.

**Prueba el método:**  
`RelacionesFamilia.EliminarRelacionesDePersona`.

**Importancia:**  
Es esencial cuando se elimina o corrige un registro de persona. Garantiza que no queden “relaciones fantasma” vinculadas a una cédula que ya no debería participar en el árbol familiar, manteniendo el modelo de datos y el grafo limpios y consistentes.

---

### Conclusión

Las pruebas unitarias implementadas cubren las áreas que más impacto tienen en el funcionamiento de la aplicación:

- Integridad de los **datos personales** y del registro.  
- Consistencia de la **estructura del grafo** y de los **cálculos geográficos**.  
- Corrección de las **relaciones padre–hijo** y de las listas globales compartidas.

Gracias a estas 10 pruebas, cualquier cambio futuro en la lógica (nuevos formularios, mejoras en el mapa o en el grafo) puede verificarse rápidamente. Si una modificación rompe algo que antes funcionaba, las pruebas fallan de inmediato y señalan el problema, cumpliendo así con el requerimiento de calidad definido para el proyecto.

---

[Volver a Portada](./Home)