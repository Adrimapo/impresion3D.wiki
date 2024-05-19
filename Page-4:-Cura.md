# Cura

## Índice
* [Configuración de la impresora](#configuración-de-la-impresora)
* [Menú izquierdo](#menú-izquierdo)
* [Menú derecho](#menú-derecho)
    * [Calidad](#calidad)
    * [Paredes](#paredes)
    * [Superior-inferior](#superior-inferior)
    * [Relleno](#relleno)
    * [Velocidad](#velocidad)
    * [Soportes](#soportes)
    * [Adherencia de la placa de impresión](#adherencia-de-la-placa-de-impresión)
    * [Refrigeración](#refrigeración)
    * [Modos especiales](#modos-especiales)
* [Slicer](#slicer)
* [Formato de archivos](#formato-de-archivos)
* [Links útiles](#links-útiles)

---
---

## Configuración de la impresora:
Como nuestro modelo de impresora [Elegoo Neptune 4](https://www.elegoo.com/en-es/products/elegoo-neptune-4-fdm-3d-printer) no estaba en la lista de configuraciones de Cura, así que tuve que añadir la impresora en la sección 'Custom FFF printer'. Los pasos los seguí del siguiente [tutorial](https://the3dprinterbee.com/elegoo-neptune-4-cura-settings/). Posteriormente se introdujeron los datos de la impresora y la configuración de los materiales que vamos a usar. Aunque más adelante se comprobarán las temperaturas de impresión idóneas, se usarán las que se especifican en la página, ya que deberían ser las óptimas para nuestro modelo de impresora.

<div align="center">
<img width=70% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag4/configImpresora.png" alt="explode"></a>
</div>

Aquí introduciremos datos como el área de impresión y la información del cabezal de impresión.

---
---

## Menú izquierdo

Aquí encontraremos herramientas para mover, escalar y rotar nuestro modelo. En el caso de la herramienta de rotación, podemos seleccionar la cara del modelo que queremos alinear con la capa de impresión.

## Menú derecho
### Calidad
* Altura de capa: Se sugiere el 50% del diámetro de la boquilla; a menor altura, mayor calidad pero menor velocidad.
* Altura de capa inicial: Depende de la nivelación, pero si la hoja de papel se siente justa, se recomienda 0.2 mm.

### Paredes
* Recuento de líneas de pared: A partir de 2, se puede transparentar el relleno; con más paredes, se logra mayor rigidez y solidez. Se recomienda un mínimo de 5 para resistencia mecánica.
* Alineación de costuras en z: Para disimular las costuras, por ejemplo, la costura posterior se colocará en la parte trasera.

### Superior-inferior
Opera de manera similar a las paredes. Se debe tener cuidado con las capas superiores; para cerrarlas bien, se pueden agregar capas adicionales.

* Habilitar alisado: Se agrega una trayectoria extra en la capa superior para suavizar. La boquilla pasa nuevamente, proporcionando calor y obteniendo un resultado más liso.

### Relleno
* Cantidad de relleno: Se sugiere un mínimo del 8%.

### Velocidad
* Velocidad de desplazamiento: Cuando la impresora no está imprimiendo.
* Velocidad de capa inicial: Siempre baja, se recomienda 20 mm/s.
* Velocidad de pared: Normalmente más baja para agregar robustez.

### Soportes
* Suelo de soporte: Donde hace contacto con la figura.
* Densidad de soporte: Recomendado 33%.
* Patrón de soporte: Se recomienda rejilla.
* Borde de soporte: Se recomienda un recuento de borde de soporte de 5.
* Distancia Z al soporte = Altura de capa de impresión.
* Para añadir soportes en Z, tener la prioridad de distancias de soporte a Z sobre XY.
* Densidad del soporte recomendada al 3%.

### Adherencia de la placa de impresión
* Falda: Un círculo alrededor de la pieza original, se utiliza para purgar el material de la boquilla y comprobar la adherencia del filamento.
* Borde: Rodea la figura y ayuda a estabilizarla.
* Refrigeración
* Velocidad del ventilador: Para PLA, 100%; para PETG, 50% o 30% recomendado.

### Modos especiales
* Secuencia de impresión: Permite cambiar la secuencia al imprimir varias piezas.
* Espiralizar contorno: La trayectoria será en forma de espiral para dibujar la pieza.
* Fuzzy Skin: Deja un acabado difuminado en vez del típico por líneas

---
---

## Slicer
Su función es laminar el modelo 3D y generar un documento de instrucciones para la impresora. Aquí podemos ver las capas interiores de nuestro modelo. Además, reproduce las instrucciones que se enviarán a la impresora.

<div align="center">
<img width=30% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-pag4/slicer.png" alt="explode"></a>
</div>

---
---

## Formato de archivos
Los modelos .stl son los que modificaremos, y los archivos .gcode son los que imprimiraremos.





