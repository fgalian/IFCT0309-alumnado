# Simulación de la práctica P02

Estos archivos permiten realizar la práctica P02 sin instrumentos físicos. Se abren con
**CircuitJS** (Falstad) para las señales y con **Logisim Evolution** para la lógica. Los dos
simuladores son software libre, funcionan sin registro y no requieren instalar nada en el
sistema: CircuitJS se ejecuta en el navegador y Logisim Evolution se descarga como archivo
`.jar` portable.

## Herramientas

| Herramienta | Uso en P02 | Versión probada | Licencia | Dónde se obtiene |
| --- | --- | --- | --- | --- |
| CircuitJS (Falstad) | lógica y señales | versión web de 2026 | GPL-2.0 | <https://www.falstad.com/circuit/circuitjs.html> |
| Logisim Evolution | lógica (escenario A) | 5.1.0 (`logisim-evolution-5.1.0-all.jar`) | GPL-3.0 | <https://github.com/logisim-evolution/logisim-evolution> |

CircuitJS se ejecuta en el navegador. Si el centro no permite el acceso a Internet, el
profesorado puede guardar una copia local autorizada de la página y de sus archivos; en ese
caso se abre el archivo `circuitjs.html` con el navegador, sin conexión.

Logisim Evolution 5.1.0 necesita **Java 21 o superior**. Se descarga el `.jar` desde la página
oficial del proyecto, se comprueba `java -version` y se ejecuta con doble clic o con
`java -jar logisim-evolution-5.1.0-all.jar`. No requiere registro ni instalación. Si el
equipo no tiene Java, se trabaja con el escenario B (CircuitJS) y se anota en la hoja de
resultados.

## Archivos incluidos

CircuitJS (se abren con **File → Open File…**):

- `p02_logica_circuitjs.txt`: circuito S = (A · B) + C con tres entradas, una puerta AND, una
  puerta OR, un LED y su resistencia de 330 Ω. Las entradas empiezan en nivel bajo.
- `p02_senal_circuitjs.txt`: fuente de onda cuadrada de 1 kHz y 2 V de pico a pico (amplitud
  ±1 V), con una resistencia de carga de 100 Ω y su masa.

Logisim Evolution (se abren con **File → Open…** o con doble clic si el `.jar` está asociado):

- `logisim/p02_logica_inicial.circ`: **punto de partida del alumnado**. Contiene las tres
  entradas A, B y C, una puerta AND, una puerta OR y el pin de salida S, pero **sin cablear**:
  el alumnado debe unir A y B a la AND, la salida de la AND y C a la OR, y la salida de la OR
  al pin S. Guardar como `P02_logica_APELLIDOS.circ`.
- `logisim/p02_logica_prueba.txt`: vector de prueba del archivo inicial. La salida se marca
  como `<DC>` (no importa su valor) porque el circuito se completa en clase; sirve para
  comprobar que el proyecto abre y que las entradas responden.

La solución cableada y su vector de prueba no se distribuyen: se conservan en el material
del profesorado.

Los archivos `.circ` son XML de texto plano: se pueden revisar y comparar sin abrir el
programa.

## Cómo abrirlos en CircuitJS

1. Abre <https://www.falstad.com/circuit/circuitjs.html>.
2. Menú **File → Open File…** y selecciona el archivo `.txt`.
3. Comprueba que la simulación está en marcha (botón de marcha de la barra superior).
4. Para ver la señal, haz clic derecho sobre la resistencia o sobre el cable de salida y elige
   **View in Scope** (Añadir al osciloscopio). El osciloscopio aparece en la parte inferior y
   muestra la tensión entre los dos extremos del elemento elegido sobre su propia cuadrícula;
   la escala vertical se lee en el propio osciloscopio. En este circuito, la tensión de la
   resistencia coincide con la de la fuente, así que sirve para medir la señal de 1 kHz y 2 Vpp.
5. Guarda el circuito modificado con **File → Save As…** en la carpeta de trabajo.

Cambiar una entrada lógica: sitúa el puntero sobre ella y pulsa el botón de modo **Edit** o
haz clic para conmutarla según la versión. En los archivos `.txt` de esta práctica, el campo
de posición de la entrada (`L`) usa `0` para el **nivel bajo (0 V)** y `1` para el **nivel
alto (5 V)**. Se ha optado por el número para evitar la ambigüedad del formato booleano
antiguo, en el que `true` se interpretaba como posición 0 (nivel bajo) y `false` como
posición 1 (nivel alto).

## Cómo abrirlos y comprobarlos en Logisim Evolution

1. Comprueba Java: `java -version` debe responder 21 o superior.
2. Abre el `.jar` y, dentro, **File → Open…** → `p02_logica_inicial.circ`.
3. Alambre el circuito y guárdalo como `P02_logica_APELLIDOS.circ`.
4. Si se quiere comprobar el archivo inicial tal cual se entrega:

   ```text
   java -jar logisim-evolution-5.1.0-all.jar --test-vector main p02_logica_prueba.txt p02_logica_inicial.circ
   ```

   Resultado: **8 vectores, 8 correctos, 0 fallidos**. Este resultado solo acredita que el
   proyecto abre, que las entradas responden y que el vector se ejecuta: la salida está marcada
   como `<DC>` (no importa su valor) porque el circuito está sin cablear. No es una validación
   de la solución cableada; esa se comprueba con la solución del profesorado.

## Cómo reconstruirlos si el archivo no abre

El formato de CircuitJS es texto plano. Cada línea describe un elemento:

- `L x1 y1 x2 y2 flags posición momento hiV loV`: entrada lógica (posición `0` = nivel bajo,
  `1` = nivel alto; el formato booleano antiguo `true`/`false` se interpreta al revés y por eso
  no se usa en estos archivos).
- `150/151/152/153/154 x1 y1 x2 y2 flags entradas`: puerta AND, NAND, OR, NOR y XOR.
- `162 x1 y1 x2 y2 flags r g b brillo`: LED.
- `r x1 y1 x2 y2 flags resistencia`: resistencia.
- `v x1 y1 x2 y2 flags forma frecuencia amplitud polarización fase ciclo`: fuente.
  La forma `2` es cuadrada; la amplitud es el valor de pico, así que 1 V de amplitud son 2 V
  de pico a pico.
- `w x1 y1 x2 y2 flag`: cable.
- `g x1 y1 x2 y2 flag`: masa.

## Verificación realizada

La comprobación no es solo de sintaxis: los dos circuitos de CircuitJS se abrieron en el
simulador y se conmutaron sus entradas, y los dos proyectos de Logisim se cargaron en Logisim
Evolution 5.1.0 y se ejecutaron con un vector de prueba.

- **Lógica en CircuitJS** (`p02_logica_circuitjs.txt`): 20 elementos; se recorrieron las ocho
  combinaciones de A, B y C y el LED solo quedó apagado en 000, 010 y 100, que es exactamente
  S = C + (A · B). Con la salida a 5 V y 330 Ω, el LED conduce 9,5 mA.
- **Señal en CircuitJS** (`p02_senal_circuitjs.txt`): 6 elementos; la fuente es cuadrada a
  1 kHz (T = 1 ms) y ±1 V (2 Vpp), la carga es de 100 Ω y la corriente va de −10 mA a +10 mA.
  El archivo exportado confirma `wf=2 fr=1000 maxv=1`.
- **Lógica en Logisim** (solución del profesorado): se cargó en Logisim Evolution 5.1.0 y se
  ejecutó el vector con las ocho filas de S = (A · B) + C: **8/8 correctos**.
- **Archivo inicial en Logisim** (`p02_logica_inicial.circ`): se cargó y se ejecutó con la
  salida marcada como `<DC>`: **8/8 correctos**. El archivo tiene las seis piezas y ningún
  cable, como corresponde a un punto de partida. Ese 8/8 solo acredita la carga del proyecto y
  la respuesta de las entradas; no valida la función cableada.

## Limitaciones

- La simulación acredita el razonamiento y la medida simulada, no la destreza manual de
  montaje y manejo del instrumento. El escenario C es el único que permite acreditar esa
  destreza, y solo si el material está revisado (decisión pedagógica registrada).
- Los archivos no reproducen ruido, tolerancias ni defectos reales. Una simulación correcta
  no garantiza un montaje correcto.
- La versión de Logisim Evolution condiciona el formato del `.circ`. Los archivos se han
  generado y probado con la 5.1.0; con versiones muy anteriores pueden no abrir. En ese caso
  se usa el archivo de CircuitJS, que no depende de la versión.
- La solución de P02 no se distribuye con los recursos del alumnado.

## Atribución

CircuitJS es software libre de Paul Falstad y colaboradores, distribuido con licencia
GPL-2.0. Logisim Evolution es software libre distribuido con licencia GPL-3.0. Este material
no modifica ni redistribuye su código: solo indica cómo obtenerlo y utilizarlo. Los archivos
`.circ` y `.txt` son de elaboración propia.
