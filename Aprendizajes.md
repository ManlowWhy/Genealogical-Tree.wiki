# Aprendizajes del Proyecto

El desarrollo de este proyecto representó uno de los retos más importantes de nuestro primer año en el Tecnológico de Costa Rica. A lo largo del proceso, cada integrante del equipo fortaleció no solo sus conocimientos técnicos, sino también su capacidad para trabajar en equipo, resolver problemas, diseñar software y comprender la importancia de las estructuras de datos en la ingeniería.

Esta sección resume los aprendizajes más significativos que obtuvimos durante la construcción del árbol genealógico, el grafo de ubicaciones, la interfaz gráfica y las pruebas unitarias.

----------------------------------

## 1. Comprensión profunda de estructuras de datos

 **Árbol genealógico como estructura de datos real**
Al implementar clases como Persona y NodoFamiliar, aprendimos a representar un linaje mediante un árbol donde cada nodo conserva referencias coherentes a padres e hijos. 
Comprendimos mejor:
- Relaciones padre–hijo  
- Cómo evitar ciclos y relaciones inválidas  
- Cómo validar la coherencia de la información familiar  
- Cómo almacenar solo un árbol activo por sesión  
La construcción del árbol no solo reforzó la teoría vista en el curso, sino que nos permitió aplicarla para resolver un problema concreto y visual.

 **Implementación manual de un grafo**
El requerimiento del proyecto exigía crear un grafo desde cero. 
Esto nos obligó a:
- Implementar listas de adyacencia propias en la clase `GrafoFamiliar`  
- Gestionar nodos mediante coordenadas reales  
- Crear métodos para recorrer el grafo  
- Implementar cálculos de distancia geográfica entre nodos  
Este proceso nos ayudó a comprender cómo funcionan realmente los grafos más allá de la teoría: cómo se almacenan internamente, cómo se conectan los nodos y cómo se manipulan en la práctica.

 **Cálculo de distancias**
Tuvimos que trabajar con fórmulas geográficas y manipular correctamente las coordenadas.
 Comprendimos:
- Fórmulas de distancia entre pares de puntos  
- Manejo de valores dobles y precisión numérica  
- Integración de estos cálculos dentro del grafo  

----------------------------------

##  2. Desarrollo de interfaces gráficas en C# con WinForms

Trabajar con WinForms fue uno de los aprendizajes más grandes porque involucró múltiples formularios y la necesidad de interconectarlos:

- **FormPrincipal:** menú de navegación y pantalla de inicio  
- **FormRegistro:** formulario completo con validaciones, campos obligatorios y selector de fecha  
- **FormMapa:** visualización dinámica del mapa y eventos de clic en imágenes  

Aprendimos a:

- Diseñar interfaces profesionales  
- Usar correctamente PictureBox, Label, Button y otros controles  
- Manejar eventos como Click, Load y actualización de formularios  
- Organizar lógicamente la navegación entre pantallas  
- Implementar botones de Volver al menú en cualquier sección  
- Trabajar con imágenes como nodos interactivos en un mapa mundial  

El uso del DateTimePicker fue especialmente importante, ya que pasamos de un campo de texto propenso a errores a una selección visual intuitiva, y además aprendimos a calcular la edad automáticamente desde ese control.

----------------------------------

## 3. Creación de pruebas unitarias para garantizar calidad

A partir de los aprendizajes adquiridos durante el desarrollo del proyecto, pudimos escribir nuestras primeras pruebas unitarias reales mediante MSTest, distribuidas en varias clases de prueba que cubren las partes más importantes de la aplicación:

- **FormRegistroTests y DatosGlobalesTests** para validar el cálculo correcto de la edad y el manejo de la lista global de personas.  
- **GrafoFamiliarTests** para verificar la inserción de personas en el grafo, las conexiones entre ellas y la consistencia del diccionario interno.  
- **FormMapaTests y FormMapaRelacionesTests** para comprobar los cálculos de distancia geográfica y el redibujado de rutas en el mapa.  
- **RelacionesArbolTests** para asegurar que las relaciones padre–hijo entre cédulas se gestionen sin duplicados ni “relaciones fantasma”.

En las pruebas relacionadas con el registro y los datos personales (**FormRegistroTests** y **DatosGlobalesTests**) trabajamos con casos límite de fechas y almacenamiento:

- Cuando una persona tiene fecha de defunción registrada, se verifica que la edad se calcule utilizando esa fecha (edad al fallecer) y no la fecha actual.  
- Se verifica que la lista global `Familia` realmente aumente su conteo cuando se agregan nuevas personas, asegurando que los formularios trabajen sobre los mismos datos.

En **GrafoFamiliarTests** nos enfocamos en el comportamiento del grafo cuando se agregan personas y se crean conexiones entre ellas:

- Cada persona se inserta usando su **cédula** como clave en el diccionario interno del grafo.  
- Se comprueba que, al llamar a `Conectar(cedulaA, cedulaB)`, ambas personas queden registradas como vecinas de forma **bidireccional** en sus listas de vecinos.

Además, al revisar y analizar los métodos del grafo (`AgregarPersona` y `Conectar`), comprendimos que:

- El uso de la cédula como clave permite identificar unívocamente a cada nodo y evita ambigüedades al buscar personas dentro del grafo.  
- Las conexiones bidireccionales facilitan los recorridos y aseguran que, si hay una relación entre dos personas, esta pueda recorrerse en ambos sentidos sin inconsistencias.

En las pruebas ligadas al mapa (**FormMapaTests** y **FormMapaRelacionesTests**) validamos la parte geográfica y visual:

- La función de distancia Haversine devuelve un valor coherente (por ejemplo, aproximadamente 111 km por cada grado de latitud).  
- La conversión de grados a radianes funciona correctamente, lo que es clave para que las distancias sean fiables.  
- Al redibujar las relaciones en el mapa se genera exactamente una ruta y una etiqueta de distancia por cada relación válida, evitando duplicados y omisiones.

Finalmente, en **RelacionesArbolTests** se verifican aspectos clave de la lógica genealógica a nivel de cédulas:

- Que el método que define relaciones padre–hijo no cree duplicados si se intenta registrar la misma combinación dos veces.  
- Que, al eliminar las relaciones asociadas a una persona, se borren todas las conexiones donde aparece como padre o como hijo, evitando que queden relaciones inconsistentes en memoria.

Gracias a estas pruebas, y al proceso de diseñarlas a partir de los conocimientos vistos en el curso, aprendimos a:

- Identificar qué métodos “internos” requerían pruebas unitarias (como `CalcularEdad`, las funciones del grafo, las funciones de distancia o las operaciones sobre relaciones).  
- Diseñar casos de prueba con fechas, parentezcos, distancias y combinaciones de cédulas que realmente ponen a prueba la lógica del sistema.  
- Separar el proyecto de pruebas de la aplicación principal y usarlo como herramienta de verificación cada vez que hicimos cambios importantes.  
- Escribir pruebas reproducibles que detectan rápidamente cuando una modificación rompe algo que antes funcionaba, aumentando la confianza en la calidad del proyecto.


----------------------------------

## 4. Manejo de errores y depuración

Durante el desarrollo nos enfrentamos a varios desafíos reales:

- Controles que no cargaban correctamente  
- Fotos que no aparecían en el mapa  
- Errores de indexación en el grafo  
- Pruebas unitarias que fallaban o pasaban dependiendo del orden  
- Variables globales que no se actualizaban correctamente  
- Manejo incorrecto del diseñador de formularios  

Cada error nos enseñó a:

- Utilizar el depurador de Visual Studio  
- Interpretar excepciones  
- Revisar y entender nuestro propio código  
- Mantener un flujo lógico entre formularios  
- Evitar código duplicado y mejorar la organización  
- Tener órden en el flujo de codigo

----------------------------------

## 5. Trabajo colaborativo y distribución de responsabilidades

Este proyecto fue desarrollado por tres integrantes. Esto implicó aprender a trabajar como equipo en un entorno similar al de la ingeniería profesional:

- Repartir tareas según las habilidades de cada uno  
- Integrar código sin romper lo existente  
- Unificar estilos de programación  
- Discutir y proponer soluciones técnicas  
- Revisar y mejorar el código de otros compañeros  

También aprendimos que la comunicación es clave, especialmente al modificar clases comúnes como Persona, NodoFamiliar o GrafoFamiliar.

----------------------------------

## 6. Introducción al diseño de software

El proyecto nos permitió entender conceptos fundamentales como:

- Relaciones entre clases  
- Modularización  
- Separación entre lógica de negocio y lógica visual  
- Uso de clases estáticas para manejar datos globales 
- Construcción de modelos claros antes de escribir código  

----------------------------------

## 7. Lecciones personales de nuestro primer año

Además de lo técnico, este proyecto nos dejó aprendizajes personales como:
- La importancia de enfrentar proyectos que parecen grandes al inicio  
- Aprender a leer y entender especificaciones formales  
- Entender que escribir código no es suficiente: hay que justificarlo   
- Saber pedir y ofrecer ayuda dentro del equipo  
- Crecer en disciplina, orden y responsabilidad  
- Ver cómo lo aprendido en clase se convierte en algo tangible y funcional  

Este proyecto nos mostró con claridad el tipo de retos que enfrentaremos como futuros ingenieros en computadores.

----------------------------------

## 8. Aprendizajes sobre GitHub, manejo de branches e integración de documentación en la Wiki

Uno de los aprendizajes más significativos durante el desarrollo de este proyecto fue el uso de GitHub como herramienta profesional para organizar, versionar y documentar nuestro trabajo.


 **Uso de GitHub como repositorio principal**

Aprendimos a:
- Crear un repositorio desde cero e integrarlo con Visual Studio.  
- Subir un proyecto complejo con múltiples carpetas, recursos e imágenes.    
- Revisar el historial de cambios para identificar cuándo se introdujo un error.  
- Utilizar GitHub como un punto central donde todos los integrantes del equipo trabajan de manera coordinada. 
Comprendimos que esta metodología reduce errores y facilita la colaboración.


 **Uso de la Wiki de GitHub como documento técnico externo**  
La Wiki fue un componente esencial requerido oficialmente por el proyecto, por lo que dedicamos tiempo a aprender:
- Cómo crear páginas individuales para cada sección de la documentación  
- Cómo estructurar la Wiki para que funcione como si fuera un sitio web  
- Cómo agregar títulos, índices, secciones y enlaces internos    
Este aprendizaje nos permitió documentar el proyecto de forma profesional, clara y navegable, utilizando buenas prácticas de ingeniería como:
- Separación entre código y documentación  
- Organización jerárquica  


 **Integración del trabajo de todos los integrantes**

GitHub nos permitió trabajar simultáneamente sin perder información. 

Aprendimos a:
- Integrar cambios desde distintas ramas hacia main  
- Revisar y probar los cambios de compañeros antes de fusionarlos  
- Resolver conflictos cuando dos personas editaban el mismo archivo  

----------------------------------

## Conclusión

Desarrollar este proyecto no solo reforzó nuestros conocimientos técnicos, sino que también nos permitió crecer como equipo y como estudiantes. La creación del módulo árbol genealógico, grafo, interfaz gráfica, mapa interactivo y pruebas representó un aprendizaje significativo que nos prepara para proyectos más complejos en los siguientes años de la carrera.

Este documento resume nuestra evolución y el camino que recorrimos para construir una solución completa, coherente y funcional.


- [Volver a Portada](./Home)
