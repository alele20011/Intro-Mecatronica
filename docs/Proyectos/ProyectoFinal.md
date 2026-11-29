---
title: "Proyecto Final: Carro Miranda"
---

<style>
/* Estilos de la pagina del Proyecto Final: Carro Miranda */

.cm-hero {
  position: relative;
  border-radius: 18px;
  overflow: hidden;
  margin: 0 0 2rem 0;
  min-height: 340px;
  display: flex;
  align-items: flex-end;
  background: #1b0b0b url("../../imVS/carsemi.jpg") center 62% / cover no-repeat;
  box-shadow: 0 18px 40px rgba(120, 10, 10, .28);
}
.cm-hero::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(20, 0, 0, .05) 0%, rgba(30, 0, 0, .55) 55%, rgba(25, 0, 0, .92) 100%);
}
.cm-hero__texto {
  position: relative;
  padding: 2.2rem 2.4rem 2rem;
  color: #fff;
}
.cm-hero__etiqueta {
  display: inline-block;
  font-size: .68rem;
  font-weight: 700;
  letter-spacing: .14em;
  text-transform: uppercase;
  background: #ffcf33;
  color: #3a0000;
  padding: .25rem .7rem;
  border-radius: 99px;
  margin-bottom: .8rem;
}
.md-typeset .cm-hero h1 {
  color: #fff;
  font-weight: 800;
  font-size: 2.6rem;
  line-height: 1.05;
  margin: 0 0 .5rem 0;
  letter-spacing: -.02em;
}
.cm-hero p {
  margin: 0;
  max-width: 36rem;
  font-size: .95rem;
  opacity: .92;
}

/* Numeros grandes */
.cm-stats {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: .7rem;
  margin: 1.2rem 0 1.4rem;
}
.cm-stat {
  border-radius: 14px;
  padding: .85rem .8rem;
  background: var(--md-code-bg-color);
  border-left: 4px solid #d32f2f;
  transition: transform .2s ease, box-shadow .2s ease;
}
.cm-stat:hover { transform: translateY(-3px); box-shadow: 0 10px 24px rgba(0, 0, 0, .12); }
.cm-stat b {
  display: block;
  font-size: 1.45rem;
  line-height: 1.15;
  color: #d32f2f;
  font-weight: 800;
  white-space: nowrap;
  margin-bottom: .25rem;
}
.cm-stat span { font-size: .66rem; line-height: 1.35; display: block; opacity: .85; }

/* Equipo */
.cm-equipo {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin: 1rem 0 2rem;
}
.cm-persona {
  border-radius: 16px;
  padding: 1.2rem;
  background: var(--md-code-bg-color);
  text-align: center;
  border-top: 4px solid #d32f2f;
}
.cm-persona .cm-avatar {
  width: 64px;
  height: 64px;
  margin: 0 auto .6rem;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  color: #fff;
  background: linear-gradient(135deg, #e53935, #8e0000);
}
.cm-persona strong { display: block; font-size: .82rem; }
.cm-persona em {
  display: block;
  font-style: normal;
  font-size: .68rem;
  font-weight: 700;
  color: #d32f2f;
  margin: .25rem 0 .5rem;
  text-transform: uppercase;
  letter-spacing: .06em;
}
.cm-persona p { font-size: .7rem; margin: 0; opacity: .9; }

/* Secuencia de una jugada */
.cm-jugada {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: .8rem;
  margin: 1rem 0 1.5rem;
}
.cm-jugada figure { margin: 0; }
.cm-jugada img { border-radius: 12px; box-shadow: 0 6px 16px rgba(0, 0, 0, .15); }
.cm-jugada figcaption { font-size: .7rem; margin-top: .35rem; }
.cm-jugada figcaption b { color: #d32f2f; }

/* Videos */
.cm-videos {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.1rem;
  margin: 1rem 0 2rem;
}
.cm-video {
  border-radius: 14px;
  overflow: hidden;
  background: var(--md-code-bg-color);
  box-shadow: 0 6px 18px rgba(0, 0, 0, .1);
}
.cm-video video { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: cover; background: #000; }
.cm-video div { padding: .7rem .9rem .9rem; }
.cm-video b { font-size: .78rem; }
.cm-video p { font-size: .68rem; margin: .25rem 0 0; opacity: .88; }

/* Linea de tiempo */
.cm-tiempo { position: relative; margin: 1.5rem 0 2rem; padding-left: 1.6rem; }
.cm-tiempo::before {
  content: "";
  position: absolute;
  left: .45rem;
  top: .3rem;
  bottom: .3rem;
  width: 3px;
  border-radius: 3px;
  background: linear-gradient(#ffcf33, #d32f2f 40%, #6d0000);
}
.cm-hito { position: relative; margin-bottom: 1.1rem; }
.cm-hito::before {
  content: "";
  position: absolute;
  left: -1.42rem;
  top: .3rem;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: #fff;
  border: 3px solid #d32f2f;
}
.cm-hito small {
  font-weight: 700;
  color: #d32f2f;
  font-size: .66rem;
  text-transform: uppercase;
  letter-spacing: .08em;
}
.cm-hito b { display: block; font-size: .82rem; }
.cm-hito p { margin: .15rem 0 0; font-size: .72rem; opacity: .9; }

/* Barras de comparacion */
.cm-barras { margin: 1rem 0 1.6rem; }
.cm-barra { display: grid; grid-template-columns: 7.5rem 1fr 3.2rem; align-items: center; gap: .6rem; margin: .45rem 0; font-size: .72rem; }
.cm-barra .cm-pista { height: 16px; border-radius: 99px; background: var(--md-code-bg-color); overflow: hidden; }
.cm-barra .cm-lleno { height: 100%; border-radius: 99px; background: linear-gradient(90deg, #ff8a65, #d32f2f); }
.cm-barra .cm-lleno.cm-bien { background: linear-gradient(90deg, #66bb6a, #2e7d32); }
.cm-barra b { text-align: right; }

/* Galeria */
.cm-galeria {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
  gap: .7rem;
  margin: 1rem 0 2rem;
}
.cm-galeria figure { margin: 0; }
.cm-galeria img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 12px;
  transition: transform .25s ease;
}
.cm-galeria img:hover { transform: scale(1.03); }
.cm-galeria figcaption { font-size: .66rem; text-align: center; margin-top: .3rem; opacity: .85; }

/* Ficha del proyecto */
.cm-ficha {
  display: flex;
  flex-wrap: wrap;
  gap: .5rem;
  margin: 0 0 1.2rem;
}
.cm-ficha span {
  font-size: .7rem;
  padding: .35rem .75rem;
  border-radius: 99px;
  background: var(--md-code-bg-color);
}
.cm-ficha span b { color: #d32f2f; }

@media screen and (max-width: 900px) {
  .cm-stats { grid-template-columns: repeat(2, 1fr); }
}
@media screen and (max-width: 600px) {
  .cm-equipo { grid-template-columns: 1fr; }
  .md-typeset .cm-hero h1 { font-size: 1.8rem; }
  .cm-hero__texto { padding: 1.4rem; }
}
</style>

<div class="cm-hero" markdown>
<div class="cm-hero__texto" markdown>
<span class="cm-hero__etiqueta">Proyecto Final · Fútbol de robots</span>

# Carro Miranda

Un carro con ESP32 que juega fútbol solo: una cámara lo ve desde arriba, una computadora decide la jugada y el carro encaja la pelota en su V y la lleva hasta la portería.
</div>
</div>

<div class="cm-stats" markdown>
<div class="cm-stat"><b>4.2 s</b><span>de gol en pista con la versión final (antes 16.9 s)</span></div>
<div class="cm-stat"><b>45</b><span>versiones del programa en 14 días</span></div>
<div class="cm-stat"><b>0.13 s</b><span>de retraso de cámara + Bluetooth compensado</span></div>
<div class="cm-stat"><b>80/80</b><span>goles en el simulador con el carro de V corta</span></div>
<div class="cm-stat"><b>$560</b><span>MXN aprox. de costo total del proyecto</span></div>
</div>

<div class="cm-ficha">
<span><b>Curso</b> Introducción a la Mecatrónica</span>
<span><b>Universidad</b> Iberoamericana Puebla</span>
<span><b>Profesor</b> Miranda</span>
<span><b>Semestre</b> Otoño 2026</span>
<span><b>Torneo</b> 27 de noviembre</span>
<span><b>Versión final</b> llegar_pelota_v45.py</span>
</div>

[<i class="fa-solid fa-download"></i> Descargar el código](../Archi/Carro_Miranda_codigo.zip){ .md-button .md-button--primary }
[Ver los videos](#8-videos){ .md-button }

---

## 1. El equipo

<div class="cm-equipo">
<div class="cm-persona">
  <div class="cm-avatar"><i class="fa-solid fa-code"></i></div>
  <strong>Roberto Alejandro Cruz Ortiz</strong>
  <em>Líder técnico · Software</em>
  <p>Programa de visión y control en Python con OpenCV, firmware del ESP32, simulador, integración y pruebas en pista.</p>
</div>
<div class="cm-persona">
  <div class="cm-avatar"><i class="fa-solid fa-cube"></i></div>
  <strong>Alejandra Aguirre Beirana</strong>
  <em>Diseño mecánico</em>
  <p>Chasis en SolidWorks, pinza en V del frente, montaje de motores y servo, y medidas del carro.</p>
</div>
<div class="cm-persona">
  <div class="cm-avatar"><i class="fa-solid fa-video"></i></div>
  <strong>Paola Ana Gómez Jaramillo</strong>
  <em>Pruebas y cancha</em>
  <p>Armado de la cancha y las porterías, soporte de la cámara, iluminación y grabación de las pruebas.</p>
</div>
<div class="cm-persona">
  <div class="cm-avatar"><i class="fa-solid fa-bolt"></i></div>
  <strong>Belem Mixcoatl Palestino</strong>
  <em>Electrónica y documentación</em>
  <p>Soldadura y cableado, alimentación con pilas LiPo, interruptor, bitácora y portafolio en GitHub.</p>
</div>
</div>

---

## 2. Objetivo

Que el carro **encuentre la pelota, la encaje en la V del frente, la conduzca hasta la portería rival y anote**, lo más rápido posible y sin ayuda humana.

| Nivel | Reto | Estado |
|---|---|---|
| N1 | Llegar a un objetivo marcado con ArUco | Hecho: `llegar_objetivo_N1_estable.py` |
| N2 | Llegar a la pelota | Hecho: `llegar_pelota_N2_final.py` |
| N3 | Llevar la pelota y meter gol | Hecho: v12 a v45 |
| N4 | Partido 1 contra 1 en el torneo | Rivales detectados por su ArUco y esquivados |

!!! info "Reglas que cambiaron todo el diseño"
    - La cámara del torneo es de los organizadores: el tamaño en píxeles de todo puede cambiar.
    - No se sabe antes el color del piso ni de la pelota.
    - La portería es un rectángulo y solo vale el gol que entra por la boca.
    - El número ArUco del carro se asigna el mismo día.

    Por eso el programa **mide todo en L** (el lado del cuadro negro del ArUco, medido en vivo) y **se calibra con clics** al inicio.

---

## 3. Cómo funciona

```mermaid
flowchart LR
    A[Cámara cenital 30 fps] --> B[ArUco: posición, rumbo y tamaño L]
    B --> C[Predicción: dónde estará en 0.13 s]
    A --> D[Máscara de color de la pelota]
    B --> D
    D --> E[Pelota: picos de la transformada de distancia]
    E --> F[Seguimiento entre cuadros]
    C --> G{Estrategia}
    F --> G
    G --> H[Control P en ángulo, D en giro]
    H --> I[Seguro NO BARRER]
    I --> J[Suavizador de PWM]
    J --> K[Bluetooth: M,izq,der]
    K --> L((ESP32 y motores))
```

=== "Visión"

    | Paso | Qué hace |
    |---|---|
    | ArUco DICT_4X4_50 | Posición y rumbo del carro, y el tamaño **L** en píxeles |
    | Silueta del carro | Polígonos del cuerpo y los brazos medidos por color (tecla ++v++) para no confundir el carro con la pelota |
    | Color de la pelota | Clic en la pelota: rango HSV con corrimiento de matiz; se ajusta solo para no tomar piso ni carro |
    | Detección | Picos de la transformada de distancia: encuentra la pelota aunque esté medio tapada |
    | Seguimiento | Compuerta de distancia, prioridad a la pelota en la V, memoria de 1 s |

=== "Control"

    | Pieza | Detalle |
    |---|---|
    | Predicción | Aplica las órdenes ya enviadas que la cámara todavía no ve |
    | Aprendizaje | Cada cuadro estima cuánto avanza (`k_v`) y gira (`k_w`) por PWM |
    | Ganancia | `kp = BANDA_GIRO / k_w`: misma agilidad con pila llena o gastada |
    | Suavizador | Máximo 170 de PWM de cambio por cuadro: sin tirones |

=== "Firmware"

    | Comando | Acción |
    |---|---|
    | `M,izq,der` | Velocidad de cada rueda de -255 a 255 |
    | `K` | Tiro con el servo (90° por 180 ms, recarga de 400 ms) |
    | `S` | Alto inmediato |
    | Failsafe | Sin `M` en 500 ms se detienen los motores |

    PWM de 20 kHz y 8 bits, zona muerta compensada (`PWM_MINIMO = 60`), freno corto al parar.

### Anatomía de un gol (prueba real del 27 de noviembre)

<div class="cm-jugada" markdown>
<figure markdown>
![Rodea](../imVS/carro_vision/jugada_1.jpg)
<figcaption><b>1 · ATACAR (rodea)</b>: el carro está del lado equivocado; rodea la pelota sin tocarla.</figcaption>
</figure>
<figure markdown>
![Embiste](../imVS/carro_vision/jugada_2.jpg)
<figcaption><b>2 · EMBESTIR</b>: ya alineado con el gol, va directo a encajarla en la V.</figcaption>
</figure>
<figure markdown>
![Lleva](../imVS/carro_vision/jugada_3.jpg)
<figcaption><b>3 · LLEVAR</b>: pelota "en la V"; la conduce a fondo hacia la boca.</figcaption>
</figure>
<figure markdown>
![Gol](../imVS/carro_vision/jugada_4.jpg)
<figcaption><b>4 · GOL en 4.2 s</b>: la pelota cruza la boca de la portería y el carro se detiene.</figcaption>
</figure>
</div>

---

## 4. Estrategia de juego

```mermaid
stateDiagram-v2
    [*] --> BUSCAR
    BUSCAR --> ATACAR: ve la pelota
    ATACAR --> EMBESTIR: alineado a menos de 30°
    EMBESTIR --> ATACAR: se desalinea más de 40°
    EMBESTIR --> LLEVAR: pelota en la V
    LLEVAR --> SUELTA: mira a nuestra portería
    SUELTA --> ATACAR
    LLEVAR --> GOL: cruza la boca
    ATACAR --> BUSCAR: la pierde
    GOL --> [*]
```

| Modo | Cuándo | Qué hace |
|---|---|---|
| **BUSCAR** | No ve la pelota | Gira hacia donde la vio por última vez (2.5 rad/s reales) |
| **ATACAR** | No está alineado | Va a un punto detrás de la pelota, en línea con el gol |
| **ATACAR (rodea)** | Está del lado del gol | Rodea a medio ancho del carro + pelota + 0.8 L; primero se hace a un lado |
| **ATACAR (apunta)** | Llegó al punto de ataque | Se pone de frente a la pelota, despacio |
| **EMBESTIR** | Carro, pelota y gol en línea | Va directo a 7 L/s reales para encajarla |
| **LLEVAR** | Pelota en la V | La conduce hasta la boca de la portería |
| **SUELTA** | La lleva mirando a nuestra portería | Reversa recta y la rodea (anti-autogol) |
| **ACOMODA** | Un giro la barrería con el costado | Se aleja en línea recta y luego gira |
| **DESATASCAR** | Pide movimiento y no se mueve | Maniobra corta según el espacio libre |

??? tip "Los cuatro seguros"
    - **Anti-autogol:** a menos de 8 L de nuestra portería nunca empuja hacia ella.
    - **NO BARRER:** con la pelota al alcance y fuera de la V no gira fuerte en su lugar.
    - **Atascos en ataque:** cerca de la pelota espera 1.2 s más antes de declarar atasco.
    - **Paredes invisibles:** donde se atora aprende un segmento de pared por 5 s, nunca junto a la pelota.

---

## 5. Hardware

<div class="cm-galeria" markdown>
<figure markdown>
![Carro terminado](../imVS/carsemi.jpg)
<figcaption>Carro terminado con la pinza en V</figcaption>
</figure>
<figure markdown>
![Carro de lado](../imVS/Carfin.jpg)
<figcaption>Vista lateral</figcaption>
</figure>
<figure markdown>
![Diseño SolidWorks](../imVS/carsld.jpg)
<figcaption>Base diseñada en SolidWorks</figcaption>
</figure>
<figure markdown>
![Base impresa](../imVS/carhoyo.jpg)
<figcaption>Base impresa en 3D</figcaption>
</figure>
<figure markdown>
![Electrónica](../imVS/solcar.jpg)
<figcaption>Motores TT, servo y cableado soldado</figcaption>
</figure>
<figure markdown>
![Servo](../imVS/servito.jpg)
<figcaption>Servo SG90 del tiro</figcaption>
</figure>
<figure markdown>
![Llanta](../imVS/llanm.jpg)
<figcaption>Medición de la llanta con vernier</figcaption>
</figure>
</div>

=== "Componentes"

    | Componente | Modelo | Uso |
    |---|---|---|
    | Microcontrolador | ESP32 DevKit V1 (Bluetooth `CARRO_VISION`) | Recibe órdenes y mueve motores y servo |
    | Driver | TB6612FNG | Dos motores DC |
    | Motores | 2 motores TT con caja reductora | Tracción diferencial |
    | Servo | SG90 | Palanca de tiro tipo pinball |
    | Alimentación | 2 pilas LiPo de 3.7 V | Motores y lógica, GND común |
    | Marcador | ArUco DICT_4X4_50 (ID 1 en pruebas) | Lo ve la cámara |
    | Cámara | Celular por USB con Camo (1280x720, 30 fps) | Vista cenital |

=== "Medidas"

    | Medida | Valor |
    |---|---|
    | Huella del carro | 20 x 15 cm (límite del torneo: 20 x 20 cm) |
    | Pelota | 8 cm de diámetro |
    | Lado del marcador (L) | ≈ 5.3 cm |
    | Carro en L | ≈ 3.8 L de largo por 2.8 L de ancho |
    | Punta de la V | 2.5 L delante del marcador |
    | Radio de la pelota | 0.75 L (16.7 px con la cámara actual) |

=== "Pines del ESP32"

    | Señal | Pin |
    |---|---|
    | PWMA (motor izquierdo) | 14 |
    | AIN1 / AIN2 | 27 / 26 |
    | BIN1 / BIN2 | 25 / 33 |
    | PWMB (motor derecho) | 32 |
    | STBY | 4 |
    | Servo de tiro | 13 |

=== "Costo"

    | Concepto | Costo (MXN) |
    |---|---|
    | Soporte de celular para la cámara cenital | 150 |
    | Pelota verde de 8 cm y repuesto | 40 |
    | Impresión 3D de la pinza en V (PLA) | 45 |
    | Marcadores ArUco impresos y enmicados | 25 |
    | Cables, jumpers, termofit y cinta doble cara | 40 |
    | **Subtotal del proyecto de visión** | **300** |
    | 2 pilas LiPo 3.7 V 1200 mAh | 220 |
    | Cargador TP4056 | 40 |
    | **Total** | **≈ 560** |

    El ESP32, el driver, los motores, el servo y el chasis se reutilizaron del [Proyecto 1](Proyecto1.md).

---

## 6. Del primer intento a la versión 45

<div class="cm-tiempo">
<div class="cm-hito"><small>14 nov</small><b>N1: llegar a un ArUco</b><p>Control PID hacia un marcador objetivo. Primera conexión con la cámara del celular.</p></div>
<div class="cm-hito"><small>14 nov</small><b>N2: llegar a la pelota</b><p>Pelota naranja por color HSV (rangos con <code>ajustar_hsv.py</code>). v2 más precisa, v3 se alinea antes de llegar.</p></div>
<div class="cm-hito"><small>16 nov</small><b>Calibración con un clic</b><p>El color de la pelota ya no se escribe a mano. v6 y v7 agregan el tiro con el servo y la patada automática.</p></div>
<div class="cm-hito"><small>16 nov</small><b>v12 a v14: primer gol (N3)</b><p>Gol en portería vacía, rescate cuando la pelota queda bajo el carro, detección de atascos, esquivar otros carros.</p></div>
<div class="cm-hito"><small>16 a 18 nov</small><b>v22 a v30: crece y se complica</b><p>Cancha, liberar la pelota del borde, rutas fijas. El código llega a 1,490 líneas y se vuelve difícil de ajustar.</p></div>
<div class="cm-hito"><small>18 nov</small><b>v31: simplificar</b><p>Se reduce a lo que sirve para anotar rápido (716 líneas). v34 agrega seguimiento entre cuadros inspirado en RoboCup.</p></div>
<div class="cm-hito"><small>19 nov</small><b>v36: reescritura desde cero</b><p>Todo en L, silueta real del carro, pelota por transformada de distancia.</p></div>
<div class="cm-hito"><small>20 nov</small><b>v37 a v42: pulir con videos</b><p>Prioridad a la pelota en la V, atascos inteligentes, portería con boca, pelota verde y anti-autogol.</p></div>
<div class="cm-hito"><small>21 nov</small><b>v43 y v44: el retraso y la V corta</b><p>Predicción de 0.13 s, ganancia automática, solo embiste alineado y seguro NO BARRER.</p></div>
<div class="cm-hito"><small>24 a 27 nov</small><b>v45: versión de torneo</b><p>Rodea sin tocar la pelota, busca la cámara sola, no se encierra con sus propias paredes.</p></div>
</div>

---

## 7. Problemas y cómo se resolvieron

??? failure "El carro oscilaba y se creía atorado"
    **Causa:** entre que la cámara ve y el carro obedece pasan 0.13 s; con la pila nueva giraba tan rápido que se pasaba.
    **Solución (v43):** decidir con la posición futura y ajustar la ganancia de giro a lo que el carro realmente gira.

??? failure "Autogol: llevaba la pelota hacia nuestra portería"
    **Causa:** al recentrar la pelota en la V la perseguía aunque fuera hacia nuestro lado.
    **Solución (v42, v43):** solo recentra mirando al gol rival; modo SUELTA si la trae mirando a nuestra portería.

??? failure "Le pegaba a la pelota de lado y la sacaba"
    **Causa:** embestía con hasta 90° de error y la V del carro es corta.
    **Solución (v44):** solo embiste alineado a 30°; antes se pone detrás de la pelota.

??? failure "Barría la pelota al girar en su lugar"
    **Causa:** la pelota pegada al costado y un giro fuerte.
    **Solución (v44):** seguro NO BARRER: primero se aleja en línea recta.

??? failure "La sacaba al rodearla (1 de cada 5 veces)"
    **Causa:** rodeaba a 2.2 L fijos y el carro mide hasta 2.2 L de lado.
    **Solución (v45):** rodea a medio ancho real + pelota + 0.8 L, haciéndose primero a un lado.

??? failure "No veía la pelota verde opaca"
    **Causa:** la calibración exigía saturación de 70 o más; la pelota nueva tiene 45 a 70.
    **Solución:** saturación mínima que se ajusta a la pelota, desde 25.

??? failure "La cámara dejaba de mandar imagen"
    **Causa:** Windows cambiaba el número de la cámara.
    **Solución (v45):** prueba las cámaras 0 a 3 de tres formas y usa la que da imagen real.

??? failure "Se encerraba junto al tripié"
    **Causa:** aprendía paredes adelante y atrás y se quedaba en ACOMODA sin poder moverse.
    **Solución (v45):** ACOMODA se cancela si no avanza; las paredes duran 5 s y nunca junto a la pelota.

---

## 8. Videos

<div class="cm-videos">
<div class="cm-video">
  <video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/gol_v45_poster.jpg" src="../../imVS/carro_vision/gol_v45.mp4"></video>
  <div><b>Gol en 4.2 s · v45</b><p>Rodea, embiste, lleva y anota (27 nov).</p></div>
</div>
<div class="cm-video">
  <video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/n3_primer_gol_poster.jpg" src="../../imVS/carro_vision/n3_primer_gol.mp4"></video>
  <div><b>Primeros goles · v40</b><p>Gol en 16.9 s con la portería de un solo punto (20 nov).</p></div>
</div>
<div class="cm-video">
  <video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/n1_llegar_objetivo_poster.jpg" src="../../imVS/carro_vision/n1_llegar_objetivo.mp4"></video>
  <div><b>Nivel 1 · llegar a un ArUco</b><p>La primera prueba de control con la cámara (14 nov).</p></div>
</div>
<div class="cm-video">
  <video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/depuracion_autogol_poster.jpg" src="../../imVS/carro_vision/depuracion_autogol.mp4"></video>
  <div><b>Depuración del autogol</b><p>Programa y terminal lado a lado (20 nov).</p></div>
</div>
<div class="cm-video">
  <video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/tripie_atasco_poster.jpg" src="../../imVS/carro_vision/tripie_atasco.mp4"></video>
  <div><b>El tripié como obstáculo</b><p>Las líneas rojas son paredes aprendidas al atorarse (27 nov).</p></div>
</div>
</div>

---

## 9. Pruebas en el simulador

Para probar cientos de jugadas sin gastar pila se programó un simulador con la geometría real del carro (de `carro.json`), el rebote de la pelota, las porterías con boca y el retraso de la cámara.

![Simulador](../imVS/carro_vision/simulador.jpg){ width="480" }

**Tiempo de gol en la pista real** (menos es mejor):

<div class="cm-barras">
<div class="cm-barra"><span>v40 (20 nov)</span><div class="cm-pista"><div class="cm-lleno" style="width:100%"></div></div><b>16.9 s</b></div>
<div class="cm-barra"><span>v45 (27 nov)</span><div class="cm-pista"><div class="cm-lleno cm-bien" style="width:25%"></div></div><b>4.2 s</b></div>
</div>

**Veces que la pelota salió de la cancha en 80 partidos simulados** (menos es mejor):

<div class="cm-barras">
<div class="cm-barra"><span>v43</span><div class="cm-pista"><div class="cm-lleno" style="width:100%"></div></div><b>421</b></div>
<div class="cm-barra"><span>v44</span><div class="cm-pista"><div class="cm-lleno cm-bien" style="width:23%"></div></div><b>97</b></div>
</div>

| Prueba | v43 | v44 |
|---|---|---|
| Goles | 71/80 | **80/80** |
| Goles entrando por la boca | 70 | **76** |
| Tiempo típico (mediana) | 7.3 s | **6.5 s** |
| Autogoles | 3 | **1** |
| Pelota pegada al costado | 18.8 s, 10 salidas | **6.1 s, 0 salidas** |

Con el carro medido el 24 de noviembre (40 partidos):

| Prueba | v44 | v45 |
|---|---|---|
| Goles | 18/40 | **31/40** |
| Pelota afuera | 467 | **240** |
| Carro de V corta | | **40/40, 29 salidas** |

!!! note "Una lección del simulador"
    La primera versión del simulador tenía una V enorme que atrapaba la pelota desde cualquier ángulo, así que todo se veía bien ahí y fallaba en la pista. Hasta que el simulador copió el carro real se pudieron reproducir y corregir los errores de los videos.

---

## 10. Manual de uso

```bash
cd ~/carro_vision
python llegar_pelota_v45.py
```

1. Clic izquierdo en el centro de la pelota (en la ventana Máscara debe salir un círculo blanco).
2. Revisar que la flecha verde apunte al frente del carro (++1++ y ++2++).
3. ++f++ y 4 clics en las esquinas de la cancha.
4. Portería rival: 3 clics derechos (poste, poste, adentro).
5. ++l++ y lo mismo para nuestra portería.
6. Pelota lejos del carro y ++g++ para medir el carro y arrancar.

| Tecla | Acción | Tecla | Acción |
|---|---|---|---|
| ++g++ | Arrancar | ++x++ / ++space++ | Parar |
| ++v++ | Medir el carro | ++c++ | Caja del carro |
| ++f++ | Marcar la cancha | ++l++ | Cambiar portería |
| ++k++ | Patada | ++a++ | Patada automática |
| ++m++ | Ver máscara | ++q++ | Salir |

??? question "Si algo falla"
    | Síntoma | Qué hacer |
    |---|---|
    | La cámara no abre | `python diagnostico_camara2.py` |
    | El carro no se mueve | `python prueba_motores.py` (busca el carro por su MAC) |
    | Aviso "carro chueco" | Enderezar la cámara, quitar sombras y presionar ++v++ |
    | No ve la pelota | Volver a dar clic en su centro |

---

## 11. Resultados del torneo

| Partido | Rival | Marcador | Notas |
|---|---|---|---|
| 1 | | | |
| 2 | | | |

!!! warning "Por completar"
    Llenar con los resultados del torneo del 27 de noviembre.

---

## 12. Conclusiones

- **Medir antes de ajustar.** Muchas fallas que parecían "de la estrategia" venían de la medición: el carro medido más ancho de un lado, la cámara de lado o la pelota opaca.
- **El retraso importa.** 0.13 s parecen poco, pero con un carro rápido bastan para que oscile. Predecir la posición fue la mejora más grande del control.
- **Simplificar también es avanzar.** En la v30 el código tenía casi 1,500 líneas y nadie podía ajustarlo. Reescribirlo con unidades claras (L) y modos bien separados hizo posible todo lo demás.
- **Un simulador solo sirve si se parece a la realidad.** Cuando copió el carro real, los errores del simulador fueron los mismos que los de la pista.
- **Trabajo futuro:** brazos de la V más largos (1.5 a 2 L) para sostener la pelota al girar, cámara bien vertical y un modo de defensa.

---

## 13. Referencias

Bradski, G. (2000). The OpenCV library. *Dr. Dobb's Journal of Software Tools, 25*(11), 120-125.

Espressif Systems. (2023). *ESP32 series datasheet*. https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf

Garrido-Jurado, S., Muñoz-Salinas, R., Madrid-Cuevas, F. J., & Marín-Jiménez, M. J. (2014). Automatic generation and detection of highly reliable fiducial markers under occlusion. *Pattern Recognition, 47*(6), 2280-2292. https://doi.org/10.1016/j.patcog.2014.01.005

OpenCV. (s. f.). *Detection of ArUco markers*. https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html

pySerial. (s. f.). *pySerial documentation*. https://pyserial.readthedocs.io/

Toshiba. (s. f.). *TB6612FNG driver IC for dual DC motor* [Hoja de datos]. Toshiba Electronic Devices & Storage Corporation.
