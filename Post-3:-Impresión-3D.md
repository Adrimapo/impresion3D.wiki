# Elegoo Neptune 4

<div align="center">
<img width=60% src="https://github.com/madinabeip/Mecatronica-2023-2024/blob/main/wiki/fig-page3/impresora.jpg" alt="explode"></a>
</div>

## Índice
* [Configurando la impresora](#configurando-la-impresora)
    * [Configuración del material](#configuración-del-material)
    * [Configuración general](#configuración-general)
* [Mantenimiento](#mantenimiento)
* [TPU transparente](#tpu-transparente)
* [Materiales](#materiales)
* [Definiciones](#definiciones)


--- 
---

## Configurando la impresora
Información extraída de: [the3dprinterbee](https://the3dprinterbee.com/elegoo-neptune-4-cura-settings/)

### Configuración del material
#### Mejor temperatura del extrusor:
* PLA: 225 ºC
* PETG: 250-270 ºC

#### Mejor temperatura de la cama:
* PLA: 60 ºC
* PETG: 70-75 ºC

#### Mejor velocidad:
* Velocidad máxima de impresión: 500 mm/s
* PLA: 250 mm/s
* PETG: 200 mm/s

---

### Configuración general
#### Altura de capa:

* Objetos decorativos: 0.1 mm
* Estándar: 0.2 mm
* Objetos ásperos o impresiones rápidas: 0.3 mm o más

#### Flujo de material
* El extrusor tiene una relación de reducción de 5.2:1
* Estándar: 100%
* Sobrextrusión: 90% a 99%
* Subextrusión: 101% a 110%

#### Retracción
* PLA: 0.5 mm a 45 mm/s
* PETG: 0.5 mm a 40 mm/s

#### Densidad de relleno
* Objetos decorativos: 0-15%
* Objetos estándar: 15-50%
* Objetos estables: 50-100%

#### Primera capa
* Altura de capa: Ajustar al 100-200% para mejorar la adherencia a la cama
* Grosor de línea: De 100-200% más que la línea inicial para una mejor adherencia
* Temperatura de impresión: 5-10 ºC más
* Velocidad de impresión: 50% de la normal
* Flujo de material: Ajustar al 100-110%


---
---

## Mantenimiento
### Limpieza de cama metálica
El método más utilizado para limpiar camas metálicas es calentar la cama a 10 ºC más de la temperatura del material utilizado, con un trapo quitar los restos y limpiar con alcohol después cuando se enfríe.


---
---
## TPU transparente
Al adquirir este material, enfrenté serios problemas al imprimirlo, ya que el filamento se atascaba constantemente. Después de investigar en varios lugares y realizar diversas comprobaciones, como cambiar la boquilla de extrusión, descubrí que este material presenta dificultades significativas con las retracciones.

Al analizar el filamento, se determinó que el problema surgía cuando el plástico se endurecía o se realizaba una retracción, lo que provocaba que el material se deformara, impidiendo su paso a través de la boquilla de extrusión. Ajustando adecuadamente las temperaturas, la velocidad de impresión, los ventiladores y eliminando por completo las retracciones, logré imprimir este material de manera satisfactoria.


---
---

## Definiciones

- **Altura de capa:**
  Distancia entre capas consecutivas de un material.

- **Flujo de material:**
  Tasa de extrusión, es la cantidad de filamento que se extruye y se deposita en cada capa.

- **Retracción:**
  Se refiere al proceso mediante el cual el cabezal de impresión de una impresora 3D tira ligeramente del filamento hacia atrás entre movimientos o desplazamientos, con el fin de evitar que el material gotee o deje marcas no deseadas durante los desplazamientos entre diferentes partes del modelo a imprimir.

### Problemas
- **Pata de elefante:**
  La pata de elefante ocurre cuando las capas base de tu impresión se expanden hacia afuera, distorsionando la forma. Evitar este problema requiere un equilibrio delicado. Si bien las altas temperaturas aumentan la adherencia, es crucial no superar los máximos recomendados anteriormente.

- **Ringing o ghosting:**
  El ringing o ghosting ocurre cuando el movimiento de la impresora causa vibraciones. Cuanto más rápido se mueve la impresora, más intensas se vuelven estas vibraciones. Al ser conscientes de esto, es esencial mantener las velocidades de impresión dentro de los límites recomendados para evitar tales problemas y garantizar una calidad de impresión óptima.

- **Stringing:**
  Cuando se generan hilos no deseados entre las partes impresas.
