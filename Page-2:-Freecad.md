# Free-CAD

## Índice
* [Primeros pasos](#primeros-pasos)
* [Tutorial freeCAD 1](#tutorial-freecad-1)
* [Tutorial freeCAD 2](#tutorial-freecad-2)
* [Atajos](#atajos)

---
---


## Primeros pasos
Primero, configuramos nuestro entorno en FreeCAD. En mi caso, ajusté la navegación para que fuera similar a Blender, ya que estoy familiarizado con el entorno debido a la asignatura de modelado del año pasado. Comenzamos con la combinación de formas geométricas básicas. Por ejemplo, el castillo se creó utilizando operaciones booleanas de unión y corte. El anillo se hizo de manera similar, y también tomamos las dimensiones de un anillo estándar para crearlo a medida.

Al diseñar la pieza con medidas, se hizo en base a cálculos geométricos. Las medidas se verificaron utilizando la herramienta de regla, lo que permitió aprender de una manera más técnica y práctica cómo crear piezas para robots o mecanismos.

<div align="center">
<img height=200px src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/anillo.png" alt="explode">
<img height=200px src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/castillo.png" alt="explode">
<img height=200px src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/piezaFreeCAD.png" alt="explode">
</div>


---
---


## Tutorial freeCAD 1
Siguiendo la [lista de reproducción de YouTube](https://www.youtube.com/playlist?list=PLmnz0JqIMEzXThALT6gTUH1rlW1gS-GzU) para aprender en FreeCAD, se realizaron los siguientes ejercicios:

* **Tutorial 9: Cilindros y Pacman**

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/pacman.png" alt="explode"></a>
</div>

---

* **Tutorial 10: Arrays de repeticiones**

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/estructuraArray.png" alt="explode"></a>
</div>

---

* **Tutorial 12: Redondeos, chaflanes y refuerzos**

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/chaflanes.png" alt="explode"></a>
</div>

---

* **Tutorial 17: Extrusiones y vaciados de bocetos**

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/trazos-vaciado.png" alt="explode"></a>
</div>

---

* **Tutorial 18+19: Aplicando restricciones:** En este caso, nos pareció interesante hacer el ejercicio del taburete.

</div>
<div align="center">
<img height=300px src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/taburete2.png" alt="explode">
<img height=300px src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/taburete1.png" alt="explode">
</a>
</div>

---

* **Tutorial 21: Arcos** Primero se creó el perfil de la pieza en XZ y posteriormente se hicieron los taladros con croquis y la herramienta de vaciado.

<div align="center">
<img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/piezaArcos.png" alt="explode"></a>
</div>

---

* **Tutorial 23: Redondeo 2D**

<div align="center">
<img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/redondeo2D.png" alt="explode"></a>
</div>

---

* **Tutorial 26:** Se crea el camino en el eje XZ y en el eje YZ la sección, o viceversa, y con la herramienta de crear barrido conseguiremos hacer una extrusión por trayectoria.

<div align="center">
<img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/tubería.png" alt="explode"></a>
</div>

---

* **Tutorial 27**: Con la herramienta crear proyección, podemos interpolar secciones.

<div align="center">
<img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/jarron.png" alt="explode"></a>
</div>

---

* **Tutorial 28: Hélices y roscas**

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/roscas.png" alt="explode"></a>
</div>

---

* **Tutorial 29:** Extrusión con torsión de 90° 

<div align="center">
<img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/extrusion_torsion.png" alt="explode"></a>
</div>

---


* **Tutorial 30: Repeticiones y bocetos.** Podemos utilizar esta herramienta parecida a los arrays.

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/restricciones.png" alt="explode"></a>
</div>

---

* **Tutorial 31: Simetrías de espejo.** Podemos crear figuras haciendo el boceto de 1/4 o la 1/2.

---

* **Tutorial 32: Offset.** Nos permite agrandar todo el perímetro de la figura y, por defecto, se nos redondean todas las aristas. En "joint type" podemos cambiar. Para hacer piezas encajables, es más recomendado el offset, ya que en las impresoras siempre habrá cierto error y habrá que limar.

<div align="center">
<img width=40% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/offset.png" alt="explode"></a>
</div>

---

* **Tutorial 33: Herramienta "thickness"**. Crea recipientes automáticamente permitiéndonos cambiar el grosor de las paredes. Al igual que con offset, podemos cambiar el "join type". Si ponemos el espesor negativo, las paredes crecerán hacia dentro. Usamos la figura que hicimos con extrusión con torsión para probar esta herramienta.

<div align="center">
<img width=40% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/thikness.png" alt="explode"></a>
</div>

---

* **Tutorial 37: "Drawing"** para generar planos 2D. A la hora de utilizarlo en la nueva versión, "Drawing" está obsoleto y se utilizó "TechDraw".

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/planos.png" alt="explode"></a>
</div>

---
* **Tutorial 38:** Se intentaron importar figuras más artísticas, pero tardaba mucho a la hora de generar el cuerpo a partir de la malla. Haciéndonos ver que para el diseño de piezas, FreeCAD es muy útil, pero en cuanto se refiere a aspecto artístico, otras herramientas como Blender están mejor optimizadas.


---
---

## Tutorial FreeCAD 2

[Lista de reproducción](https://www.youtube.com/playlist?list=PLmnz0JqIMEzUqEM-nxqhZoDaqszVXijOb)

* **Tutorial 7: Alineación** 
    Primero seleccionamos el objeto fijo y luego el que moveremos. Seleccionamos los puntos del objeto móvil en sentido horario y los de la base en sentido antihorario.

---

* **Tutorial 8: Creación a partir de aristas**
    <div align="center">
    <img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/aristas.png" alt="explode"></a>
    </div>

---

* **Tutorial 10: Posicionamiento con Draft**
    Forma sencilla de mover objetos a vértices con la herramienta Draft.

---

* **Tutorial 13: Plano de trabajo y rejilla**
    Aprendemos a desplazar formas por el plano de trabajo y cómo cambiar el plano de trabajo.

---

* **Tutorial 15: Copiado y clonado:**
    Hay varios tipos distintos de duplicado:
    1. Duplicado de árbol de dependencias: Podremos cambiar partes del objeto.
    2. Copia simple: Exactamente igual que el original sin dependencias, por ejemplo tornillos.
    3. Clones: Dependen del árbol original, si modificamos el original, modificamos el clon.

---

* **Tutorial 16: Rotando piezas:**
    Seleccionamos el centro de rotación, el vértice de referencia y, por último, el ángulo.

---

* **Tutorial 17: Multilíneas:**
    Se presenta una forma bastante interesante para presentar la documentación.

---

* **Tutorial 19: Restricción de pertenencia a plano**
    Útil para trazar rectas perpendiculares al plano o mover elementos por el plano.

---

* **Tutorial 22: Cotización**
    También es muy útil para la documentación.

--- 

* **Tutorial 28: Miscelánea en modo Draft:**
    - Offset
    - Proyección 
    - Draft a sketch
    - Sketch a draft

---

* **Tutorial 29: Agrupación**
    Primero asegurarse de hacer copias simples de cada fuente, click derecho, make compound y una vez tengamos el compuesto podemos hacer una copia simple para tener nuestra pieza simplificada.

---

* **Tutorial 31: Haciendo engranajes:**
    2 engranajes tienen que tener el mismo módulo y mismo ángulo de presión, pero pueden tener distintos dientes.


    <div align="center">
    <img width=35% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag2-FreeCAD/engranaje.png" alt="explode"></a>
    </div>

---

* **Tutorial 32: Biblioteca de piezas de FreeCAD:**
    [Repositorio github](https://github.com/FreeCAD/FreeCAD-library)

---
---

## Atajos
* G + R: Desactivar/activar grid
* Al tirar líneas
    - Shif: Restricción en el eje que nos movamos
    - X,Y,Z: Restricción de su respectivo plano
    - L (Lock): Fijamos el ángulo

