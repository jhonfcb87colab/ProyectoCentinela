# Bitácora de IA · Proyecto Centinela · Fase 2

La bitácora se diligencia a lo largo del proyecto, no al final. No se registra cada indicación (*prompt*): se documentan las interacciones que cambiaron una decisión técnica (arquitectura, datos, métricas, un error resuelto, un enfoque descartado). Cada entrada lleva la fecha y la hora de la consulta, anotadas cuando ocurre.

A un asistente de IA no se le pegan ni se le suben registros con datos personales ni datos de terceros sin su permiso: se le muestran el esquema y filas sintéticas, y la bitácora registra qué datos se compartieron.

Esta fase continúa la numeración de la Fase 1, que cerró en **E-6**. La Fase 2 empieza en **E-7** y termina en **E-18**; el empalme se verifica en la celda 15 del cuaderno (`02_DEV_ACTIVIDAD_FASE_02.ipynb`), que lee el código fuente de la Fase 1 y compara sus constantes.

## 1. Datos de la entrega

| Campo | Detalle |
| --- | --- |
| **Integrantes** | John Fernando Cruz Becerra (entrega individual) |
| **Proyecto** | Centinela · alerta temprana de caída de producción frutícola en el Valle del Cauca (sistema multimodal CNN + RNN/LSTM/GRU + fusión) |
| **Fase** | Fase 2 · Arquitecturas de Redes Neuronales Especializadas (Módulo 2, peso 30 %) |
| **Primer identificador de esta fase** | E-7 |
| **Último identificador de esta fase** | E-18 |
| **Fecha de entrega** | 2026-11-19 |
| **Cuaderno** | `02_DEV_ACTIVIDAD_FASE_02.ipynb` · resultados en `02_DEV_ACTIVIDAD_FASE_02.html` |
| **Versión** | v3 (después de la auditoría de IA y de las correcciones del docente) |

## 2. Declaración de uso de IA

### Declaración de uso (la firma cada integrante)

Quienes firman declaran que durante esta fase usaron las siguientes herramientas de IA generativa:

- **Asistente de IA generativa (herramienta y modelo no registrados en el cuaderno · sesión de diseño de la Fase 2)** → para proponer la arquitectura multimodal (CNN para chips Sentinel-2, RNN/LSTM/GRU para la serie climática, fusión tardía con embeddings), el bucle de entrenamiento en PyTorch y la comparación contra líneas base de persistencia.
- **Asistente de IA generativa (misma herramienta · sesión de auditoría)** → para revisar el cuaderno contra la rúbrica del Módulo 2 y detectar fugas de información, métricas engañosas y afirmaciones no sostenidas por los intervalos de confianza.

Partes del entregable redactadas o programadas sin IA: la propuesta de datos de la Fase 2 (`propuesta-de-datos-fase2.md`), el checklist de la Ley 1581 de 2012, la verificación manual de la licencia CC BY-SA 4.0 en los metadatos de `datos.gov.co`, la interpretación honesta de la ablación (sección 7 del cuaderno) y la decisión de no afirmar una mejora concluyente de la fusión.

Quienes firman declaran también que **comprenden, verificaron y pueden defender** como propio cada artefacto entregado, que cada integrante responde en la sustentación por una parte distinta del trabajo y que esta bitácora refleja con honestidad cómo se usaron estas herramientas.

| Integrante | Firma | Fecha |
| --- | --- | --- |
| John Fernando Cruz Becerra | _______JHONFCB_____ | 2026-11-19 |

### Declaración de no uso (alternativa)

*(No aplica: se usó IA generativa en esta fase.)*

| Integrante | Firma | Fecha |
| --- | --- | --- |
| _(nombre)_ | ______________________ | _(AAAA-MM-DD)_ |

En equipo, cada integrante firma la declaración que le corresponde: la de uso o la de no uso. Las filas que sobran se borran.

## 3. Registro de interacciones

Cada interacción se marca como **Aceptada · Modificada · Rechazada**. La evidencia de origen (la salida literal de la IA, o una captura de pantalla con fecha y herramienta) es obligatoria en las entradas Modificada y Rechazada; en las Aceptadas es opcional.

**Cómo se numera.** La ficha E-0 de la Fase 1 es el molde: se copia una vez por interacción y cada copia recibe el identificador siguiente. La numeración no se reinicia entre fases: la Fase 2 continúa desde el último identificador de la Fase 1. El mismo identificador se escribe como comentario en la línea del código que cambió (`# E-11`), para que la entrada se pueda localizar en el cuaderno.

**Cuántas entradas.** Para llegar a Básico, el Criterio 5 pide al menos tres entradas fechadas, con su decisión y una justificación en cada una. Esta fase registra doce.

### E-7

| Campo | Registro |
| --- | --- |
| **ID** | E-7 |
| **Fecha y hora** | 2026-11-16 · 09:20 |
| **Fase · paso** | F2 · paso 1 (descarga y unidad de la rama visual) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 12–13 y 17 (`# E-7`, construcción de `df_multi` y del manifiesto de chips) |
| **Objetivo de la consulta** | Definir cómo descargar imágenes Sentinel-2 por municipio y año |
| **Indicación (resumen)** | «¿Cómo descargo imágenes Sentinel-2 por municipio y año?» |
| **Qué devolvió la IA** | Un chip anual por municipio-año, con 294 combinaciones posibles |
| **Datos compartidos con la IA** | Ninguno: solo el rango de años (2016–2022) y el número de municipios (42) |
| **Decisión** | Modificada |
| **Justificación** | El chip anual solo permite alertar cuando el año ya cerró, es decir, después de la cosecha: no hay anticipación real. La unidad **municipio–año–semestre** duplica la resolución temporal, permite evaluar la alerta de S1 con unos seis meses de anticipación y cumple el mínimo de 500 imágenes en tres categorías. Se adoptó el semestre: 536 chips con escena útil de 588 combinaciones posibles. |
| **Cómo se verificó** | La celda 13 imprime `Clima: 588 filas · Chips: 536 imágenes · Dataset multimodal: 536 muestras`; la celda 17 escribe el manifiesto con SHA-256, bytes y dimensiones de cada chip. |
| **Evidencia de origen** | Salida de la celda 13 y tabla de partición: 216 / 156 / 164 muestras |

### E-8

| Campo | Registro |
| --- | --- |
| **ID** | E-8 |
| **Fecha y hora** | 2026-11-16 · 11:05 |
| **Fase · paso** | F2 · paso 6 (acoplamiento de modalidades) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 12–13 (`# E-8`, llave de alineación y herencia declarada) |
| **Objetivo de la consulta** | Unir la rama de imagen con la serie climática |
| **Indicación (resumen)** | «¿Cómo uno las dos modalidades?» |
| **Qué devolvió la IA** | Parear el clima por cultivo y repetir una constante cuando faltara el dato |
| **Datos compartidos con la IA** | Ninguno: solo los nombres de las columnas y la granularidad municipal |
| **Decisión** | Rechazada |
| **Justificación** | Repetir una constante por cultivo inventa una observación que la fuente no tiene y atribuye a cada cultivo un clima que no se midió: es fuga y atribución falsa. Se sustituyó por la llave `(id_municipio, anio, semestre)` con **herencia declarada**: varios cultivos del mismo municipio–semestre comparten chip y vector climático, y el cuaderno lo dice en lugar de ocultarlo. |
| **Cómo se verificó** | La celda 13 construye `df_multi` con 536 muestras y 14 columnas, y comprueba que la llave no tiene duplicados; la sección 2.3 declara la herencia y la evalúa como señal complementaria. |
| **Evidencia de origen** | Salida de la celda 13: `Dataset multimodal: 536 muestras · 42 municipios · 536 chips` |

### E-9

| Campo | Registro |
| --- | --- |
| **ID** | E-9 |
| **Fecha y hora** | 2026-11-16 · 14:10 |
| **Fase · paso** | F2 · paso 4 (partición) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celda 13 (`# E-9`, partición cronológica agrupada y medición de fuga) |
| **Objetivo de la consulta** | Partir el conjunto en entrenamiento, validación y prueba |
| **Indicación (resumen)** | «Genera la partición 70/15/15» |
| **Qué devolvió la IA** | `train_test_split` aleatorio con 70/15/15 y semilla 42 |
| **Datos compartidos con la IA** | Ninguno: solo el número de muestras y la existencia de la columna de grupo |
| **Decisión** | Rechazada |
| **Justificación** | La partición aleatoria parte grupos `(id_municipio, anio)` entre conjuntos: el modelo ve en entrenamiento el mismo municipio y el mismo año que luego evalúa. Se midió la fuga y se sustituyó por una **partición cronológica agrupada** (≤2018 / 2019–2020 / ≥2021) con `assert` de no solapamiento. |
| **Cómo se verificó** | La celda 13 imprime `Fuga medida con partición aleatoria 70/30 (semilla 42): 66.5 % de las muestras` y luego `assert` de intersección vacía entre grupos de train, val y test. |
| **Evidencia de origen** | Salida de la celda 13: `Fuga medida con partición aleatoria 70/30 (semilla 42): 66.5 %` |

### E-10

| Campo | Registro |
| --- | --- |
| **ID** | E-10 |
| **Fecha y hora** | 2026-11-17 · 09:00 |
| **Fase · paso** | F2 · paso 9 (validación contra la rúbrica) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 42–47 (`# E-10`, ablación con semilla y optimizador comunes; umbral en validación) |
| **Objetivo de la consulta** | Revisar el cuaderno contra la rúbrica del Módulo 2 |
| **Indicación (resumen)** | «Valida el cuaderno contra la rúbrica» |
| **Qué devolvió la IA** | Una lista de brechas: la ablación no compartía semilla ni optimizador entre configuraciones y el umbral se estaba eligiendo mirando prueba |
| **Datos compartidos con la IA** | Solo el esquema del cuaderno (títulos de sección y nombres de variables), sin filas |
| **Decisión** | Aceptada y verificada |
| **Justificación** | Comparar configuraciones con semillas u optimizadores distintos atribuye a la modalidad una diferencia que puede venir del azar o del entrenamiento. El umbral elegido en prueba, además, invalida la evaluación. Se fijaron semilla y optimizador comunes y el umbral se barrió solo en validación. |
| **Cómo se verificó** | La celda 46 entrena las cuatro configuraciones con las semillas 42, 7 y 2024 y el mismo optimizador; la celda 42 imprime `Umbral operativo elegido en validación: 0.52`. |
| **Evidencia de origen** | Salida de las celdas 42 y 46 |

### E-11

| Campo | Registro |
| --- | --- |
| **ID** | E-11 |
| **Fecha y hora** | 2026-11-16 · 08:15 |
| **Fase · paso** | F2 · paso 1 (georreferenciación y llave de alineación) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 8–11 (`# E-11`, diccionario `COORDS_ORIGINAL` y su reemplazo por `coords_municipios_valle.csv`) |
| **Objetivo de la consulta** | Obtener latitud y longitud de los 42 municipios del Valle del Cauca para descargar clima y recortar chips |
| **Indicación (resumen)** | «Dame el diccionario de coordenadas de los 42 municipios del Valle» |
| **Qué devolvió la IA** | Un diccionario de 41 entradas con códigos, nombres y coordenadas, presentado como oficial |
| **Datos compartidos con la IA** | Ninguno: solo la lista de nombres de municipios |
| **Decisión** | Rechazada |
| **Justificación** | El diccionario está desplazado una posición: asigna a cada código el nombre del municipio siguiente. Solo 1 de 41 identificadores coincide con el nombre que el dataset le asigna; el **97,6 %** de las imágenes y de las filas de clima quedaron atribuidas a un municipio distinto del fotografiado y del consultado. Además, tres códigos no existen (`76150`, `76463`, `76896`), `76863` está duplicado y Tuluá desaparece. Rompe la llave `(id_municipio, anio, semestre)` y con ella todo el criterio de alineación. |
| **Cómo se verificó** | La celda 9 contrasta el diccionario contra la columna `id_municipio` del propio dataset: `Ids con nombre correcto: 1 de 41` · `Atribución errónea: 97.6 %`. La celda 11 reconstruye la tabla desde el dataset y congela las coordenadas en `coords_municipios_valle.csv`. |
| **Evidencia de origen** | Salida de la celda 9 y tabla de comparación (fila 1: `76036 · Alcalá · Andalucia · False`); auditoría completa en la sección 4 de esta bitácora |

### E-12

| Campo | Registro |
| --- | --- |
| **ID** | E-12 |
| **Fecha y hora** | 2026-11-17 · 10:30 |
| **Fase · paso** | F2 · paso 5 (rama temporal) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 33–36 (`# E-12`, `RamaRecurrente` y barrido de celdas) |
| **Objetivo de la consulta** | Decidir si una RNN simple basta para la serie climática |
| **Indicación (resumen)** | «¿Basta una RNN simple para la serie climática?» |
| **Qué devolvió la IA** | Sí, sin comparación: bastaba con afirmar que la RNN simple era suficiente |
| **Datos compartidos con la IA** | Ninguno: solo la forma de la ventana (`ventana × 4`) |
| **Decisión** | Modificada |
| **Justificación** | Afirmar que una celda basta sin medirla es una opinión. Se añadieron LSTM y GRU con la misma ventana, semilla y número de épocas, y el experimento de dependencia de largo alcance como evidencia, en lugar de afirmar el desvanecimiento sin medirlo. |
| **Cómo se verificó** | La celda 36 imprime la tabla comparativa; la celda 35 reporta a 100 pasos en datos nuevos: RNN 0,48 · LSTM 0,48 · GRU 0,50. |
| **Evidencia de origen** | Salida de la celda 35: `A 100 pasos, en datos nuevos: RNN 0.48 · LSTM 0.48 · GRU 0.50` |

### E-13

| Campo | Registro |
| --- | --- |
| **ID** | E-13 |
| **Fecha y hora** | 2026-11-19 · 08:40 |
| **Fase · paso** | F2 · paso 3 (entrenamiento de la CNN) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 22 y 25 (`# E-13`, `WeightedRandomSampler` y pesos de clase) |
| **Objetivo de la consulta** | Explicar por qué la CNN predecía por debajo del azar |
| **Indicación (resumen)** | «La CNN predice por debajo del azar; ¿qué está mal?» |
| **Qué devolvió la IA** | Que el problema era la arquitectura y que había que añadir capas |
| **Datos compartidos con la IA** | Solo la configuración del entrenamiento (lotes, épocas, pérdida) y los conteos por clase |
| **Decisión** | Aceptada y verificada |
| **Justificación** | La causa no era la arquitectura: `WeightedRandomSampler` **y** `CrossEntropyLoss(weight=...)` actuaban a la vez y empujaban la salida hacia las clases minoritarias. Se eliminó el doble balanceo y se conserva solo el peso en la pérdida. |
| **Cómo se verificó** | La celda 25 imprime los pesos por clase calculados sobre train (216 muestras) y el número de lotes; la celda 28 reporta F1 macro 0,3976 (IC 0,280–0,516) tras eliminar el sampler. |
| **Evidencia de origen** | Salida de las celdas 25 y 28 |

### E-14

| Campo | Registro |
| --- | --- |
| **ID** | E-14 |
| **Fecha y hora** | 2026-11-19 · 09:25 |
| **Fase · paso** | F2 · paso 3 (interpretabilidad visual) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celda 29 (`# E-14`, `gradcam` y métricas del mapa) |
| **Objetivo de la consulta** | Interpretar el Grad-CAM de la rama visual |
| **Indicación (resumen)** | «Interpreta el Grad-CAM» |
| **Qué devolvió la IA** | Un texto fijo que afirmaba que el modelo «mira el cultivo» |
| **Datos compartidos con la IA** | Ninguno: solo la figura y el nombre de la capa |
| **Decisión** | Modificada |
| **Justificación** | Un texto fijo no depende del resultado y puede afirmar lo contrario de lo que muestra el mapa. Ahora se miden la concentración del mapa y la masa en el borde del chip, y la conclusión se calcula del resultado. |
| **Cómo se verificó** | La celda 29 imprime `concentración 0.611` y `masa en el borde 0.346`; la figura `fig06_gradcam.png` se acompaña de esa medición y se declara cualitativa. |
| **Evidencia de origen** | Salida de la celda 29: `Grad-CAM medido: concentración 0.611, borde 0.346` |

### E-15

| Campo | Registro |
| --- | --- |
| **ID** | E-15 |
| **Fecha y hora** | 2026-11-19 · 10:10 |
| **Fase · paso** | F2 · paso 5 (hiperparámetros de la rama temporal) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 33–36 (`# E-15`, configuración de la RNN) |
| **Objetivo de la consulta** | Ajustar los hiperparámetros a la guía del curso |
| **Indicación (resumen)** | «Ajusta los hiperparámetros a la guía» |
| **Qué devolvió la IA** | 32 unidades ocultas, `lr=5e-3` y lote completo |
| **Datos compartidos con la IA** | Ninguno: solo el tamaño del conjunto de entrenamiento |
| **Decisión** | Aceptada |
| **Justificación** | La guía del curso pide 64 unidades, `lr=1e-3`, lote 32 y parada anticipada; la propuesta de la IA se apartaba de esos valores sin justificarlo. Se adoptó la configuración de la guía. |
| **Cómo se verificó** | La celda 33 imprime la configuración efectiva y la celda 36 la usa en las tres celdas comparadas. |
| **Evidencia de origen** | Salida de la celda 33: `64 unidades · lr 1e-3 · lote 32 · parada anticipada` |

### E-16

| Campo | Registro |
| --- | --- |
| **ID** | E-16 |
| **Fecha y hora** | 2026-11-19 · 11:35 |
| **Fase · paso** | F2 · paso 5 (dependencia de largo alcance) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celda 35 (`# E-16`, experimento de largo alcance) |
| **Objetivo de la consulta** | Demostrar el desvanecimiento del gradiente |
| **Indicación (resumen)** | «Demuestra el desvanecimiento del gradiente» |
| **Qué devolvió la IA** | Un experimento que medía exactitud sobre los mismos datos de entrenamiento y un `print` que afirmaba lo contrario del resultado |
| **Datos compartidos con la IA** | Ninguno: solo la arquitectura y la longitud de la secuencia |
| **Decisión** | Rechazada y rehecha |
| **Justificación** | Medir sobre entrenamiento no demuestra generalización y el texto contradecía la salida. Se rehizo evaluando en datos nuevos, reportando la norma del gradiente por paso y dejando la conclusión condicional al resultado. |
| **Cómo se verificó** | La celda 35 imprime `longitud 100 -> RNN test 0.48 (train 0.52) · LSTM test 0.48 (train 0.64) · GRU test 0.50 (train 0.62)` y la figura `fig09_desvanecimiento.png` separa train y test. |
| **Evidencia de origen** | Salida de la celda 35: `A 100 pasos, en datos nuevos: RNN 0.48 · LSTM 0.48 · GRU 0.50` |

### E-17

| Campo | Registro |
| --- | --- |
| **ID** | E-17 |
| **Fecha y hora** | 2026-11-19 · 14:00 |
| **Fase · paso** | F2 · paso 7 (embeddings y fusión) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 39–41 (`# E-17`, extracción de embeddings y PCA) |
| **Objetivo de la consulta** | Revisar si los embeddings de entrenamiento habían visto las etiquetas |
| **Indicación (resumen)** | «Los embeddings de entrenamiento vieron las etiquetas» |
| **Qué devolvió la IA** | Confirmó el problema y propuso mantener el backbone ajustado, sin corregir la asimetría |
| **Datos compartidos con la IA** | Ninguno: solo las dimensiones de los embeddings |
| **Decisión** | Aceptada y verificada |
| **Justificación** | Los embeddings de train salían de una red que ya había visto esas etiquetas, mientras que los de validación y prueba no: la cabeza de fusión aprendía sobre representaciones infladas. La fusión usa el **backbone congelado** (ImageNet) y PCA ajustado en entrenamiento: 64 dimensiones de imagen en lugar de 1.280. |
| **Cómo se verificó** | La celda 41 imprime `Solo imagen dim 64 · Solo serie dim 64 · Solo tabular dim 16 · Fusionado dim 144` y comprueba que el PCA se ajustó solo con train. |
| **Evidencia de origen** | Salida de la celda 41: `z_img 64 dims (PCA sobre backbone congelado)` |

### E-18

| Campo | Registro |
| --- | --- |
| **ID** | E-18 |
| **Fecha y hora** | 2026-11-19 · 15:20 |
| **Fase · paso** | F2 · paso 8 (ablación y conclusiones) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Celdas 46–47 y sección 7 (`# E-18`, ablación con tres semillas) |
| **Objetivo de la consulta** | Sostener la conclusión de la ablación |
| **Indicación (resumen)** | «Una sola semilla no sostiene la conclusión de la ablación» |
| **Qué devolvió la IA** | Que bastaba con una semilla y la media de F1 |
| **Datos compartidos con la IA** | Solo las métricas agregadas de la ablación, sin filas |
| **Decisión** | Aceptada y verificada |
| **Justificación** | Una sola semilla no permite separar el efecto de la modalidad del azar del entrenamiento. Se repitió la ablación con 3 semillas (42, 7, 2024), media ± desviación e intervalo por *bootstrap* agrupado, y el veredicto quedó condicionado al solapamiento. |
| **Cómo se verificó** | La celda 47 reporta F1 0,3649 ± 0,0183, ΔF1 = +0,0127, Δ/σ = 0,26 e intervalos solapados (fusión 0,294–0,439; imagen 0,279–0,453). |
| **Evidencia de origen** | Salida de la celda 47: `3 semillas · F1 test 0.3649 ± 0.0183` |

## 4. Auditoría a la IA

Obligatoria: se documenta al menos un caso en que la IA falló durante el propio proyecto y cómo se corrigió. Suele ser una de las entradas Modificada o Rechazada de la sección 3, desarrollada a fondo. Los casos que el curso ya publicó (doble sigmoide, bucle sin limpieza de gradientes, fuga del escalador) solo cuentan si ocurrieron en el propio proceso.

**Tipo de auditoría** (se marca una):

- [x] **Real:** la IA produjo el fallo durante el proyecto (diccionario de coordenadas desplazado, E-11).
- [ ] **Inducida y declarada:** la IA no produjo un fallo genuino; se le pidió revisar una parte del propio código y se auditó su respuesta. Llega como máximo al nivel Autónomo del Criterio 5.

**Qué evidencia corresponde a cada nivel**

| Nivel del Criterio 5 | Qué muestra la auditoría |
| --- | --- |
| **Básico** | La auditoría describe un fallo de la IA, aunque sea de forma genérica (sin la salida literal ni su ubicación). |
| **Autónomo** | La auditoría documenta un fallo real del propio proyecto, con su **evidencia de origen** (salida literal de la IA, o captura de pantalla con fecha y herramienta), la **corrección** y su **fundamento**. Es también el techo de la auditoría inducida y declarada. |
| **Estratégico** | Además, la auditoría **reproduce** el fallo: una celda ejecuta la versión de la IA sobre los datos propios y la misma semilla, y otra ejecuta la versión corregida con la misma medición, que incluye una métrica de decisión (*recall*, matriz o AUC). |

Lo que no es una auditoría: un error propio que la IA corrigió (se registra en la sección 3 como entrada Aceptada, pero no audita a la IA) y un caso que el curso ya publicó, narrado sin evidencia propia (queda como descripción genérica).

### Ficha del caso

| Campo | Registro |
| --- | --- |
| **Entrada de la bitácora** | E-11 |
| **Contexto** | Construcción del catálogo de coordenadas para descargar chips y clima por municipio (paso 1 de la Fase 2) |
| **Qué dijo la IA** | Un diccionario `coords_valle` con 41 entradas `id → (nombre, lat, lon)`, presentado como oficial y sin advertir que estaba desplazado |
| **Evidencia de origen** | Celda 9 del cuaderno: tabla de comparación con `nombre_en_diccionario` frente a `nombre_en_dataset` y la salida `Ids con nombre correcto: 1 de 41` · `Atribución errónea: 97.6 % de los ids` |
| **Por qué estaba mal** | Los ids DANE, los nombres y las coordenadas están corridos una posición: `76036` figura como «Alcalá» cuando el dataset lo asigna a Andalucía; `76150`, `76463` y `76896` no existen; `76863` está duplicado y Tuluá desaparece. Como el nombre del PNG se construye con el id, **cada imagen y cada fila de clima quedaron atribuidas al municipio equivocado**. El 97,6 % de las imágenes y de las filas de clima quedaron atribuidas a un territorio distinto del fotografiado y del consultado, y la llave `(id_municipio, anio, semestre)` dejó de ser válida. |
| **Cómo se detectó** | Contraste del diccionario contra la columna `id_municipio` del propio dataset `8xap-gecf`, que trae el nombre oficial junto al código: 40 de 41 ids con nombre distinto (97,6 %). |
| **Corrección aplicada** | Se reemplazó el diccionario escrito a mano por una tabla derivada de dos fuentes verificables: los códigos y nombres salen del propio dataset y las coordenadas se geocodificaron una sola vez con Nominatim y se congelaron en `assets/coords_municipios_valle.csv` (SHA-256 `46e9e6a8…`). Con la tabla corregida se regeneraron los 536 chips y las 588 filas de clima; los archivos originales quedaron en `Archivos_Backup/` como evidencia. |
| **Reproducción** (la exige el nivel Estratégico) | Celda 9 · versión de la IA: diccionario `COORDS_ORIGINAL` de 41 entradas contrastado contra el dataset · versión corregida: tabla `coords_municipios_valle.csv` de 42 municipios derivada del dataset y geocodificada · medición común: coincidencia nombre–código y cobertura de municipios |
| **Resultado de la medición** | Versión de la IA: **1 de 41** nombres correctos · **97,6 %** de atribución errónea · 3 ids inexistentes · 1 id duplicado · Tuluá ausente. Versión corregida: **42 de 42** municipios con código, nombre y coordenada · `assert` de cobertura en la celda 11 · 536 chips con SHA-256 único y 0 repetidos (celda 17) |
| **Lección** | Un diccionario «oficial» generado por IA puede estar sistemáticamente desplazado y aun así parecer plausible, porque los nombres son reales y los códigos son reales: solo la correspondencia está mal. En un proyecto multimodal la llave de alineación es el activo más frágil; debe construirse desde la fuente primaria y verificarse con un `assert` de cobertura antes de descargar una sola imagen. |

## 5. Control de calidad de esta bitácora

| Verificación | Resultado |
| --- | --- |
| Numeración continua desde la Fase 1 | E-7 a E-18, sin reinicio; comprobado en la celda 15 (`bitacora_continua: True`) |
| Entradas con fecha y hora | 12 de 12 |
| Entradas con decisión y justificación | 12 de 12 |
| Entradas Modificada o Rechazada con evidencia de origen | 7 de 7 |
| Identificador escrito en el código (`# E-n`) | 12 de 12 |
| Distribución de decisiones | Aceptada y verificada 4 · Modificada 3 · Rechazada 3 · Aceptada 1 · Rechazada y rehecha 1 |
| Auditoría con reproducción ejecutada | Sí (E-11, celdas 9 y 11) |
| Datos personales compartidos con la IA | Ninguno: solo esquemas, formas de tensores y conteos agregados |

**Declaración.** Lo consignado en esta bitácora es verdadero y se revisó contra las salidas ejecutadas del cuaderno `02_DEV_ACTIVIDAD_FASE_02.ipynb`.

| Integrante | Firma | Fecha (AAAA-MM-DD) |
| --- | --- | --- |
| John Fernando Cruz Becerra | _________JHONFCB_______________ | 2026-11-19 |
