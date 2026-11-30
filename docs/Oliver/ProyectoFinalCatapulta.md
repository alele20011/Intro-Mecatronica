# Proyecto Final: Catapulta y Escaneo 3D del Equipo
**Asignatura:** Proyecto de Ingeniería I  
**Institución:** IBERO Puebla  
**Profesor:** Oliver Ochoa  
**Fecha:** 30 de Noviembre del 2026

---

## 1. Descripción del proyecto

El proyecto final tuvo dos partes que se complementan. La primera fue diseñar, imprimir y armar una **catapulta** que cumpliera con una regla de desempeño: lanzar un proyectil a una distancia **mínima de 12 m**. La segunda fue **escanear el rostro de los 9 integrantes del equipo**, colocarle a cada rostro un **cuerpo 3D** y **imprimir** las figuras resultantes.

```
 [ Diseño CAD ] --> [ Impresión ] --> [ Catapulta armada ] --> [ Pruebas de alcance ]

 [ Escaneo 3D ] --> [ Edición en PrusaSlicer ] --> [ Cuerpo 3D ] --> [ Impresión ]
```

### Objetivos

* Diseñar una catapulta modular cuyas piezas se pudieran fabricar por impresión 3D.
* Superar la distancia mínima solicitada de 12 m.
* Digitalizar el rostro de cada integrante con un escáner 3D y convertirlo en una pieza imprimible.
* Aplicar de punta a punta el flujo de manufactura aditiva: escaneo, edición de malla, laminado e impresión.

---

## 2. Parte 1: Catapulta

### 2.1 Diseño en SolidWorks

La catapulta se modeló en **SolidWorks** como un ensamble (`Catapulta.SLDASM`) formado por seis piezas independientes. Cada una se exportó a formato STL para imprimirla.

| Pieza | Función | Dimensiones aprox. (mm) |
| :--- | :--- | :--- |
| **Base** | Estructura principal que soporta todo el mecanismo | 241.8 x 200.0 x 100.0 |
| **Cucharón** | Brazo que recibe y lanza el proyectil | 260.0 x 40.0 x 50.0 |
| **Palodil** | Eje o varilla del mecanismo | 9.0 x 121.0 x 9.0 |
| **PiezaplanB** | Pieza de soporte y ajuste | 144.0 x 30.0 x 80.0 |
| **Seguro** | Se engancha con el extremo del cucharón para mantenerlo tensado y se libera para disparar | 20.0 x 20.0 x 140.0 |
| **Keycilindro** | Llave o tope cilíndrico de fijación | 20.0 x 30.0 x 4.5 |

*Las dimensiones corresponden a la caja envolvente (bounding box) de cada archivo STL.*

### 2.1.1 Funcionamiento del mecanismo

* **Ejes de aluminio:** El cucharón y el seguro giran sobre ejes de aluminio, que resisten mejor la carga que uno impreso.
* **Disparo:** El cucharón se jala hacia atrás y el seguro se atora con el final del cucharón. Al soltar el seguro, el cucharón queda libre y lanza el proyectil.
* **Tensión con ligas:** Se agregaron **4 ligas** al mecanismo para almacenar la energía del lanzamiento. Con esa tensión se logró llegar a los 12 m requeridos.

<!-- IMAGEN: captura del ensamble en SolidWorks -->
![Ensamble de la catapulta en SolidWorks](../imVS/catapulta_ensamble.png)

**Imagen del ensamble completo de la catapulta en SolidWorks**

### 2.2 Impresión

Las piezas se imprimieron en **PLA** en una **Prusa Core One** y se laminaron con **PrusaSlicer**. Los parámetros más importantes fueron:

| Parámetro | Valor | Motivo |
| :--- | :--- | :--- |
| **Material** | PLA | Rígido y fácil de imprimir |
| **Relleno** | 30 % con patrón **giroide** | Resiste la fuerza del disparo y la tensión de las 4 ligas en todas las direcciones |
| **Impresora** | Prusa Core One | Impresión de las piezas de la catapulta |

**Refuerzo de madera en la base:** Durante la impresión se notó que la parte frontal de la base empezaba a deformarse por la tensión de las ligas. Para evitarlo se colocó una **pieza de madera** en esa zona, de modo que la base impresa ya no soportara sola ese esfuerzo.

<!-- IMAGEN: piezas impresas / catapulta armada -->
![Catapulta armada](../imVS/catapulta_armada.jpeg)

**Imagen de la catapulta ya armada**

### 2.3 Resultados de las pruebas

La regla del proyecto exigía un alcance mínimo de **12 m**. Con la misma catapulta se hicieron varios tiros, cada uno con una tensión distinta en las ligas, y todos superaron esa marca:

| Tiro | Alcance | ¿Cumple (>= 12 m)? |
| :--- | :--- | :--- |
| Tiro con menor tensión | 18 m | Sí |
| Tiro con mayor tensión | **30 m** | Sí |

El mejor tiro llegó hasta **30 m**, es decir, **2.5 veces** la distancia mínima solicitada ($30 / 12 = 2.5$). Esto muestra que el alcance depende directamente de la tensión de las ligas: a más tensión, más energía almacenada y mayor distancia.

El equipo está diseñando otras dos catapultas, que se podrán comparar con esta cuando estén terminadas.

<!-- VIDEO: prueba de lanzamiento -->

---

## 3. Parte 2: Escaneo 3D del equipo

### 3.1 Proceso

El proceso se dividió en cuatro etapas:

1. **Escaneo:** Se escaneó el rostro de los **9 integrantes** del equipo con el escáner **Creality Ferret**.
2. **Edición de la malla:** En **PrusaSlicer**, con el **modo rostro**, se cerraron los huecos que dejó el escaneo y se editó la geometría de cada modelo.
3. **Cuerpo 3D:** A cada rostro se le colocó un cuerpo 3D para tener una figura completa.
4. **Impresión:** Se laminó en PrusaSlicer y se imprimió cada figura en PLA, con una altura máxima de **8 cm**, en una **Prusa MK4**.

### 3.2 Equipo utilizado

| Herramienta | Uso |
| :--- | :--- |
| **Creality Ferret** | Escáner 3D para capturar el rostro de cada integrante |
| **PrusaSlicer** | Cierre de huecos, edición de geometría y laminado |
| **Prusa MK4** | Impresión de las figuras del equipo (8 cm máximo) |
| **Prusa Core One** | Impresión de las piezas de la catapulta |

### 3.3 Dificultades y solución

Un escaneo de rostro casi nunca sale como una malla cerrada. Quedan huecos en zonas que el escáner no alcanza a ver, como debajo de la barbilla, detrás de las orejas y en el cabello. Una malla con huecos no es imprimible, porque el laminador no puede decidir qué es interior y qué es exterior. Por eso se cerraron los huecos y se corrigió la geometría directamente en PrusaSlicer antes de imprimir.

<!-- IMAGEN: escaneo en proceso con el Creality Ferret -->
![Escaneo con Creality Ferret](../imVS/escaneo_ferret.jpeg)

**Imagen del proceso de escaneo**

<!-- IMAGEN: modelo en PrusaSlicer con modo rostro -->
![Edición en PrusaSlicer](../imVS/escaneo_prusa.png)

**Imagen de la edición de un rostro en PrusaSlicer**

<!-- IMAGEN: figuras impresas del equipo -->
![Figuras impresas del equipo](../imVS/figuras_equipo.jpeg)

**Figuras impresas del equipo en PLA rojo, de 8 cm como máximo**

---

## 4. Conclusiones

* La catapulta cumplió y superó la regla del proyecto: el mínimo era de 12 m y el mejor tiro alcanzó **30 m**. Variar la tensión de las ligas cambió el alcance de 18 m a 30 m.
* Diseñar la catapulta como un ensamble de piezas separadas permitió imprimir cada una en la orientación más conveniente y reemplazar solo la pieza que fallara.
* La tensión de las ligas deformaba la base impresa. Reforzar la parte frontal con madera y usar relleno giroide al 30 % resolvió el problema, lo que muestra que a veces conviene combinar materiales en vez de depender solo de la impresión.
* El escaneo 3D es solo el primer paso. La parte que más trabajo lleva es limpiar la malla, cerrar huecos y verificar que sea un sólido imprimible.
* El proyecto reunió varias tecnologías del curso (CAD, escaneo 3D, laminado e impresión 3D) en un solo flujo de trabajo.

---

## 5. Archivos

[Descargar archivos de la catapulta (.zip)](../Archi/Catapulta.zip)
