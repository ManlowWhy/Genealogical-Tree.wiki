# Introducción

## Contexto del proyecto

Este documento describe la solución implementada para el **Proyecto 2 – Árbol Genealógico**

El objetivo general del proyecto es desarrollar una aplicación en C# capaz de construir, administrar y visualizar un árbol genealógico único, aprovechando estructuras de datos avanzadas (árboles y grafos) y una interfaz gráfica que permita interactuar con la información de forma intuitiva.

La solución propuesta se centra en:

- Modelar a cada persona como un nodo con datos personales, fotografía y ubicación geográfica.  
- Construir un grafo propio, implementado desde cero, que conecta las ubicaciones de los miembros de la familia.  
- Mostrar a los familiares sobre un mapa mundial y calcular distancias entre ellos.  
- Mantener la consistencia de las relaciones padre–hijo y la integridad de la lista global de personas.  
- Integrar pruebas unitarias (MSTest) que validan el comportamiento interno del sistema.

---

## Descripción general de la solución

La aplicación está desarrollada en **C#** utilizando **Windows Forms**. Desde el punto de vista del usuario, la solución permite:

- Registrar miembros de la familia mediante un formulario dedicado.  
- Cargar y visualizar una **fotografía facial** para cada persona.  
- Ingresar la **cédula** (campo obligatorio) y los datos básicos (nombre, fecha de nacimiento, etc.).  
- Seleccionar la ubicación en el **mapa mundial**, obteniendo coordenadas precisas de latitud y longitud.  
- Calcular la **edad** automáticamente:
  - Edad actual si la persona está viva.
  - Edad al momento de fallecer, si se registra una fecha de defunción.  
- Visualizar a todos los miembros en un mapa, con sus fotos posicionadas en el lugar correspondiente.  
- Consultar las **distancias** entre un familiar seleccionado y el resto de miembros, utilizando un grafo construido desde cero y la fórmula de Haversine.

Internamente, la aplicación organiza los datos en:

- Una lista global `DatosGlobales.Familia` que almacena todas las personas registradas.  
- Un **grafo familiar** (`GrafoFamiliar`) implementado con un diccionario indexado por cédula y listas de vecinos, que modela las conexiones entre ubicaciones.  
- Una estructura de relaciones `RelacionesFamilia` que administra las combinaciones padre–hijo a nivel de cédulas.

---

## Relación con los requerimientos oficiales

La solución fue diseñada para cumplir con los requerimientos del documento oficial del Proyecto 2, entre ellos:

1. **Aplicación en C# para un único árbol genealógico**  
   Se implementa una aplicación de escritorio en C# que maneja un único árbol genealógico activo por sesión. Todos los formularios trabajan sobre la misma lista global de personas y el mismo grafo familiar.

2. **Creación de familiares y linaje coherente**  
   Cada persona se registra como una instancia de `Persona` y se puede asociar con sus padres/hijos mediante las estructuras de relaciones y el grafo. Esto garantiza que el linaje se mantenga coherente con la información de cédulas registrada.

3. **Información obligatoria**  
   El formulario de registro contempla los campos requeridos:
   - Fotografía facial (carga y visualización de imagen).  
   - Número de cédula (campo obligatorio).  
   - Coordenadas de residencia (latitud y longitud obtenidas desde el mapa).  
   - Fecha de nacimiento (con selector `DateTimePicker`).  
   - Edad calculada automáticamente, considerando la fecha de defunción cuando aplica.

4. **Grafo de ubicaciones creado desde cero**  
   El proyecto incluye una implementación propia de `GrafoFamiliar`, basada en un diccionario de nodos y listas de vecinos (listas de adyacencia). No se utilizan bibliotecas externas de grafos; toda la lógica de inserción y conexión se programa manualmente.

5. **Mapa mundial con ubicaciones del árbol**  
   La aplicación muestra un mapa mundial donde se colocan las fotografías de cada persona según sus coordenadas. El mapa permite identificar visualmente la distribución geográfica de la familia.

6. **Cálculo de distancias entre familiares**  
   Al seleccionar un familiar en el mapa, la aplicación utiliza los datos del grafo y funciones de distancia geográfica (Haversine, conversión a radianes) para calcular y mostrar las distancias hacia los demás miembros.

7. **Pruebas unitarias**  
   Se desarrolló un proyecto separado de pruebas (`ArbolGen.Tests`) con **10 pruebas unitarias** usando MSTest, que cubren:
   - Cálculo de edad (incluyendo personas fallecidas).  
   - Manejo de la lista global de personas.  
   - Inserción de personas en el grafo y conexiones bidireccionales entre cédulas.  
   - Cálculo de distancias geográficas (Haversine y conversión a radianes).  
   - Redibujado de relaciones en el mapa.  
   - Gestión de relaciones padre–hijo sin duplicados y eliminación de relaciones inconsistentes.

---

## Objetivo de esta documentación

La documentación asociada a esta solución tiene como propósito:

- Explicar cómo se estructuran las clases y módulos que conforman el árbol genealógico.  
- Mostrar los diagramas de arquitectura y de clases que sustentan el diseño.  
- Detallar el funcionamiento del grafo familiar y de los cálculos de distancia.  
- Describir las pruebas unitarias realizadas y los aprendizajes obtenidos durante su diseño.  

En conjunto, la aplicación y la documentación reflejan una solución que busca no solo cumplir el enunciado del Proyecto 2, sino también aplicar buenas prácticas de estructuras de datos, diseño de software y aseguramiento de la calidad.

---

[Ir a Aprendizajes](./Aprendizajes) · [Ir a Diagramas](./Diagramas) · [Ir a Pruebas Unitarias](./Pruebas-Unitarias) · [Ir a Manual de Usuario](./Manual-de-Usuario)

[Volver a la Portada](./Home)
