**_Árbol Genealógico + Mapa Familiar_**

En este manual se explica cómo utilizar la aplicación para registrar miembros de la familia, posicionar sus ubicaciones en un mapa y visualizar las relaciones mediante un grafo y un árbol genealógico.

**1. Pantalla principal: Árbol Genealógico**

Al iniciar la aplicación verá la pantalla de inicio. La cual muestra instrucciones. Al presionar “Continuar”, se abrirá otra pantalla (Mapa interactivo).

<img width="921" height="397" alt="image" src="https://github.com/user-attachments/assets/0e861965-7bcd-4793-8573-5e6a00dfa82e" />

**2. Pantalla de gestión y visualización: Mapa Interactivo**

Es el centro de control del proyecto, donde podrá navegarse por el mapa, agregarse miembros familiares y visualizar sus conexiones.
Para navegar en el mapa:
* Mantener presionado el clic izquierdo y arrastrar el mouse.
* Con el botón de _scroll_ o con el touchpad puede acercar (_zoom in_) y alejar (_zoom out_).

<img width="921" height="496" alt="image" src="https://github.com/user-attachments/assets/0ed265b0-2925-43ec-8bab-ced9da30a885" />


**2.1. Registro de un nuevo familiar**

Para **añadir una persona** al sistema, debe asignarle primero una ubicación en el mapa.
Pasos:

1. Navegue hasta el lugar donde desea ubicar al familiar.
2. Haga clic derecho sobre el punto elegido del mapa.
3. Seleccione la opción "Nuevo miembro aquí".
4. Proceda a completar el “Formulario de Registro” en la ventana que se abrirá.

**2.2. Formulario Registro de datos**

<img width="921" height="624" alt="image" src="https://github.com/user-attachments/assets/ced28f6c-72da-4702-bfd0-4700528b00ee" />

Ingrese la información requerida del miembro familiar que quiere incorporar:
* Nombre
* Cédula
* Fecha de nacimiento (Esta calculará la edad y la mostrará en “Edad actual”). En caso de que la persona se encuentre fallecida, marque en la casilla al lado de “Fallecido”.
* Presione en “Buscar Foto” para incluir una imagen de la persona.

Una vez completado lo anterior, presione “Agregar familiar”. La aplicación le mostrará el mapa y en un ícono circula podrá visualizar la persona ingresada. Al situar el cursor sobre ese ícono obtendrá información de la persona.

Para agregar otro miembro, repita lo indicado en **_2.1. Registro de un nuevo familiar_**.
Conforme vaya agregando familiares, el panel derecho en el Registro de datos, le mostrará las personas agregadas.

<img width="955" height="621" alt="image" src="https://github.com/user-attachments/assets/03f94e61-ae9f-47d4-ba27-eb33b22966f8" />

**3. Establecer relaciones**

La aplicación modela las relaciones mediante un grafo. Una relación se establece entre dos personas.

**Proceso de Conexión:**

1. Seleccionar "Origen" (Persona A):
* Haga un solo clic izquierdo sobre el marcador de la primera persona (Madre/Padre).
* En la barra superior del mapa, se indicará "Mapa Interactivo - Origen:" más el nombre de la persona Origen

2. Seleccionar "Destino" (Persona B) y definir relación:
* Haga clic derecho sobre el marcador de la segunda persona (Hija/Hijo).
* Se abrirá un menú contextual con las opciones de relación, usando los nombres de las personas seleccionadas.
Puede además eliminar/editar miembros familiares.
También mostrar/ocultar la distancia que hay entre el miembro familiar elegido y el resto.

A continuación, un ejemplo: Se eligió "gabs" como persona "Origen" con clic izquierdo, entonces al hacer clic derecho sobre la persona "Destino", "raul", se muestra el menú con las opciones:

<img width="234" height="276" alt="image" src="https://github.com/user-attachments/assets/ef65000b-0d8b-479f-84ac-22e90d29283f" />


Al seleccionar una opción de relación, se crea una conexión bidireccional y se dibuja una línea en el mapa que une sus ubicaciones.
Una vez conectados los miembros familiares se muestra la distancia entre ellos en una etiqueta.
Además, la sección "Estadísticas" se visualizan los datos de cálculos de los pares más cercanos, más lejanos y el promedio de las distancias, como se muestra a continuación:

<img width="719" height="444" alt="image" src="https://github.com/user-attachments/assets/a77ffa83-bbc3-436b-bc16-0e0c0d37139f" />


**4. Visualización del Árbol Familiar**

Esta funcionalidad presenta una vista jerárquica de las relaciones “Padre-Hijo”.
Al presionar en el botón "Generar árbol" abre una ventana nueva denominada "Árbol genealógico construido".
Se muestra a los miembros ordenados por nivel generacional, con líneas que indican la **descendencia**:

<img width="796" height="493" alt="image" src="https://github.com/user-attachments/assets/c23b0004-a75f-403a-ae98-9ff1644b8ba2" />

Presionando el botón "Guardar imagen" puede exportar la visualización del árbol genealógico construido como un archivo de imagen


- [Volver a Portada](./Home)