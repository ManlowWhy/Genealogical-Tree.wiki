# Aprendizajes del Proyecto

El desarrollo de este proyecto representó uno de los retos más importantes de nuestro primer año en el Tecnológico de Costa Rica. A lo largo del proceso, cada integrante del equipo fortaleció no solo sus conocimientos técnicos, sino también su capacidad para trabajar en equipo, resolver problemas, diseñar software y comprender la importancia de las estructuras de datos en la ingeniería.

Esta sección resume los aprendizajes más significativos que obtuvimos durante la construcción del árbol genealógico, el grafo de ubicaciones, la interfaz gráfica y las pruebas unitarias.

----------------------------------

## 1. Comprensión profunda de estructuras de datos

### **Árbol genealógico como estructura de datos real**
Al implementar clases como Persona y NodoFamiliar, aprendimos a representar un linaje mediante un árbol donde cada nodo conserva referencias coherentes a padres e hijos. Comprendimos mejor:

- Relaciones padre–hijo  
- Cómo evitar ciclos y relaciones inválidas  
- Cómo validar la coherencia de la información familiar  
- Cómo almacenar solo un árbol activo por sesión  

La construcción del árbol no solo reforzó la teoría vista en el curso, sino que nos permitió aplicarla para resolver un problema concreto y visual.

### **Implementación manual de un grafo**
El requerimiento del proyecto exigía crear un grafo desde cero. Esto nos obligó a:

- Implementar listas de adyacencia propias en la clase `GrafoFamiliar`  
- Gestionar nodos mediante coordenadas reales  
- Crear métodos para recorrer el grafo  
- Implementar cálculos de distancia geográfica entre nodos  

Este proceso nos ayudó a comprender cómo funcionan realmente los grafos más allá de la teoría: cómo se almacenan internamente, cómo se conectan los nodos y cómo se manipulan en la práctica.

### **Cálculo de distancias**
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

##  3. Representación gráfica en un mapa mundial

Uno de los módulos más retadores fue el mapa interactivo, pues implicó:

- Cargar una imagen de mapa mundial  
- Transformar coordenadas en posiciones manejables en la interfaz  
- Colocar las fotos de los familiares sobre esas posiciones  
- Detectar clics sobre cada foto  
- Activar el cálculo de distancias al seleccionar un nodo  

Esto nos enseñó a integrar lógica de estructuras de datos con elementos visuales, un desafío real del desarrollo de software.

----------------------------------

## 4. Creación de pruebas unitarias para garantizar calidad

El proyecto nos permitió escribir nuestras primeras pruebas unitarias reales mediante MSTest. Implementamos pruebas como:

- EdadTests para validar el cálculo correcto de la edad  
- RelacionesArbolTests para verificar coherencia estructural del árbol  
- GrafoFamiliarTests para validar nodos, conexiones y distancias  

Gracias a esto aprendimos:

- A identificar métodos que requieren pruebas  
- A validar casos límite (fechas futuras, coordenadas inválidas, nodos repetidos)  
- A estructurar proyectos de pruebas separados de la aplicación principal  
- A escribir pruebas reproducibles y confiables  

Esta experiencia fue fundamental, porque nos permitió entender la importancia de la calidad y estabilidad del código, especialmente en un proyecto que será evaluado en una defensa presencial.

----------------------------------

## 5. Manejo de errores y depuración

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

## 6. Trabajo colaborativo y distribución de responsabilidades

Este proyecto fue desarrollado por tres integrantes. Esto implicó aprender a trabajar como equipo en un entorno similar al de la ingeniería profesional:

- Repartir tareas según las habilidades de cada uno  
- Integrar código sin romper lo existente  
- Unificar estilos de programación  
- Discutir y proponer soluciones técnicas  
- Revisar y mejorar el código de otros compañeros  

También aprendimos que la comunicación es clave, especialmente al modificar clases comúnes como Persona, NodoFamiliar o GrafoFamiliar.

----------------------------------

## 7. Introducción al diseño de software

El proyecto nos permitió entender conceptos fundamentales como:

- Relaciones entre clases  
- Modularización  
- Separación entre lógica de negocio y lógica visual  
- Uso de clases estáticas para manejar datos globales 
- Construcción de modelos claros antes de escribir código  

Cada decisión de diseño nos acercó más a pensar como ingenieros, no solo como programadores.

----------------------------------

## 8. Lecciones personales de nuestro primer año

Además de lo técnico, este proyecto nos dejó aprendizajes personales como:

- La importancia de enfrentar proyectos que parecen grandes al inicio  
- Aprender a leer y entender especificaciones formales  
- Entender que escribir código no es suficiente: hay que justificarlo   
- Saber pedir y ofrecer ayuda dentro del equipo  
- Crecer en disciplina, orden y responsabilidad  
- Ver cómo lo aprendido en clase se convierte en algo tangible y funcional  

Este proyecto consolidó nuestro primer año en el TEC y nos mostró con claridad el tipo de retos que enfrentaremos como futuros ingenieros en computadores.

----------------------------------

## 9. Aprendizajes sobre GitHub, manejo de branches e integración de documentación en la Wiki

Uno de los aprendizajes más significativos durante el desarrollo de este proyecto fue el uso de GitHub como herramienta profesional para organizar, versionar y documentar nuestro trabajo.

### Uso de GitHub como repositorio principal 
 
Aprendimos a:
- Crear un repositorio desde cero e integrarlo con Visual Studio.  
- Subir un proyecto complejo con múltiples carpetas, recursos e imágenes.    
- Revisar el historial de cambios para identificar cuándo se introdujo un error.  
- Utilizar GitHub como un punto central donde todos los integrantes del equipo trabajan de manera coordinada. 

Comprendimos que esta metodología reduce errores y facilita la colaboración.

### Uso de la Wiki de GitHub como documento técnico externo  

La Wiki fue un componente esencial requerido oficialmente por el proyecto, por lo que dedicamos tiempo a aprender:
- Cómo crear páginas individuales para cada sección de la documentación  
- Cómo estructurar la Wiki para que funcione como si fuera un sitio web  
- Cómo agregar títulos, índices, secciones y enlaces internos    

Este aprendizaje nos permitió documentar el proyecto de forma profesional, clara y navegable, utilizando buenas prácticas de ingeniería como:
- Separación entre código y documentación  
- Organización jerárquica  

### Integración del trabajo de todos los integrantes
GitHub nos permitió trabajar simultáneamente sin perder información. 

Aprendimos a:
- Integrar cambios desde distintas ramas hacia main  
- Revisar y probar los cambios de compañeros antes de fusionarlos  
- Resolver conflictos cuando dos personas editaban el mismo archivo  

----------------------------------

## Conclusión

Desarrollar este proyecto no solo reforzó nuestros conocimientos técnicos, sino que también nos permitió crecer como equipo y como estudiantes. La creación del módulo árbol genealógico, grafo, interfaz gráfica, mapa interactivo y pruebas representó un aprendizaje significativo que nos prepara para proyectos más complejos en los siguientes años de la carrera.

Este documento resume nuestra evolución y el camino que recorrimos para construir una solución completa, coherente y funcional.
