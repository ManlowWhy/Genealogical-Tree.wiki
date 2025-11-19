----------------------------------
# Proyecto 2 – Árbol Genealógico  
CE1103 – Algoritmos y Estructuras de Datos 1  
Escuela de Ingeniería en Computadores - Tecnológico de Costa Rica  
Profesor
**Leonardo Araya Martínez**
II Semestre 2025

## Integrantes del equipo

- **Olman Alonso Sibaja Ramos**  
  *Carnet: ______________________*

- **Gabriel Morales Orozco**  
  *Carnet: ______________________*

- **Gabs Chaves León**  
  *Carnet: ______________________*



----------------------------------

## Descripción General del Proyecto

Este proyecto consiste en el desarrollo de una aplicación en C# capaz de construir, administrar y visualizar un árbol genealógico completo mediante estructuras de datos avanzadas.  
La aplicación integra conceptos de árboles, grafos y visualización interactiva para permitir al usuario:

- Crear miembros de una familia con atributos relevantes.  
- Ubicarlos geográficamente en un mapa mundial.  
- Mostrar distancias entre familiares utilizando un grafo construido desde cero.  
- Consultar estadísticas de proximidad, distancias promedio y relaciones espaciales entre nodos.  

El objetivo principal es aplicar los conocimientos de estructuras de datos para resolver un problema real mediante una interfaz intuitiva, estable y profesional.

## Integración de Requerimientos del Proyecto

A continuación, se presenta el como los **requerimientos oficiales** del Proyecto 2 se integran dentro de esta aplicación, describiendo tanto su intención como el estado actual de implementación dentro del sistema.

### **1. Crear una aplicación en C# para ingresar datos y formar un único árbol genealógico.**
El proyecto implementa un formulario para registrar cada miembro de la familia. El sistema maneja un único árbol genealógico activo por sesión, cumpliendo con la especificación solicitada en el documento oficial.

### **2. Permitir crear familiares y agregarlos al árbol siguiendo un linaje coherente.**
Cada persona se registra con sus datos y se inserta como nodo dentro del árbol. El modelo maneja padres, hijos y relaciones coherentes según la estructura definida en las clases del proyecto.

### **3. Permitir añadir la información obligatoria:**
- **Fotografía facial** – El formulario permite cargar y visualizar una imagen.  
- **Número de cédula** – Campo obligatorio dentro del registro.  
- **Coordenadas exactas de residencia** – Se ingresa como par de valores que brinda el Gmap (latitud y longitud).  
- **Fecha de nacimiento** – Se implementó un selector visual con DateTimePicker.  
- **Edad actual** – Se calcula automáticamente usando la fecha seleccionada. En caso de estar fallecida, se usa la edad al fallecer.

### **4. Crear un grafo desde cero para almacenar ubicaciones.**
El proyecto implementa un grafo construido manualmente mediante listas de adyacencia. Este grafo enlaza las ubicaciones geográficas de cada persona para permitir cálculos y recorridos posteriores. No se utiliza ninguna biblioteca externa.

### **5. Crear y mostrar un mapa mundial con las ubicaciones del árbol genealógico.**
La aplicación carga un mapa y coloca sobre él las fotografías en sus respectivas coordenadas. Este componente ya está integrado en la interfaz.

### **6. Permitir hacer clic en una foto para ver distancias respecto a los demás miembros.**
Al seleccionar cualquier nodo en el mapa, la aplicación calcula y muestra las distancias hacia cada uno de los demás familiares utilizando información del grafo y fórmulas geográficas.

### **7. Incluir una sección de estadísticas que muestre:**
- El par de familiares más lejanos.  
- El par de familiares más cercanos.  
- La distancia promedio entre todos los miembros.  

Este módulo forma parte del flujo previsto y se integra directamente con los cálculos del grafo.

### **8. Crear al menos 10 pruebas unitarias.**
El proyecto ya incluye pruebas unitarias integradas, enfocadas en:
- Operaciones del grafo.  
- Cálculo de distancias.  
- Manejo de nodos en el árbol.  
- Validaciones de registro.  
- Comportamiento de algunas funciones principales.

Estas pruebas aseguran la calidad y estabilidad del proyecto según los lineamientos oficiales.

---

## Conclusión de la Introducción

Este proyecto no es únicamente una herramienta visual pues tambien representa una integración sólida de estructuras de datos, diseño de software y prácticas de ingeniería. Cada módulo, árbol, grafo, mapa, registro, interfaz y pruebas contribuye a una aplicación robusta, interactiva y alineada con las especificaciones oficiales del curso.


----------------------------------

## Contenidos del Wiki

- [Introducción](./Introducción)
- [Diagramas](./Diagramas)
- [Aprendizajes del Proyecto](./Aprendizajes)
- [Manual de Usuario](./Manual-de-Usuario)
- [Pruebas Unitarias](./Pruebas-Unitarias)

----------------------------------

