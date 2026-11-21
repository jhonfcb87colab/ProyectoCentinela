# Propuesta de Datos · Proyecto Centinela · Fase 2

Una página de texto (secciones 0 a 8) más tres anexos que no cuentan en la extensión: A. prueba de acoplamiento; B. evidencias del test de procedencia; C. checklist de protección de datos (uno por fuente).

## 0. Encabezado

| Campo | Detalle |
| --- | --- |
| Título del proyecto | Centinela · Alerta temprana de caída de producción frutícola en el Valle del Cauca |
| Integrantes | John Fernando Cruz Becerra (entrega individual) |
| Fecha | 2026-11-19 |
| Versión | v3 (Fase 2: sistema multimodal CNN + RNN/LSTM/GRU + fusión, tras la auditoría de IA y las correcciones del docente) |
| Cuaderno de respaldo | `02_DEV_ACTIVIDAD_FASE_02.ipynb` · resultados ejecutados en `02_DEV_ACTIVIDAD_FASE_02.html` |

## 1. Problema, cliente y objetivo de tres clases

- **Evento de riesgo y cliente:** caída anual de la producción de frutales (por serie `id_municipio` – `cultivo` – `ciclo`) para la Secretaría de Agricultura y Desarrollo Rural del Valle del Cauca y las asociaciones de productores.
- **Impacto:** una caída del 20 % o más respecto del nivel habitual compromete el abastecimiento regional, el cupo de transporte refrigerado y los programas de apoyo; alertar con anticipación permite movilizar asistencia técnica, seguros y logística.
- **Etiqueta base (heredada de la Fase 1):** `y = 1` si `produccion_toneladas(t) < 0,80 × mediana(producciones t−1 ... t−5)` de la misma serie `(id_municipio, cultivo, ciclo)`; `y = 0` en caso contrario. La mediana se calcula con `shift(1)` antes de la ventana móvil, de modo que nunca mira el año que se predice.
- **Etiqueta de la Fase 2 (tres clases):** la unidad del sistema multimodal es el municipio–año–semestre. Para cada municipio–año se calcula la **tasa de caída**, es decir, la proporción de sus series `(cultivo, ciclo)` que cayeron ese año:

$$\text{tasa}_{m,a} = \frac{1}{|S_{m,a}|}\sum_{s \in S_{m,a}} y_{s,a}$$

| Clase | Regla | Lectura para el cliente |
| --- | --- | --- |
| `sin_caida` | tasa = 0 | Ninguna serie del municipio cayó |
| `caida_parcial` | 0 < tasa ≤ 0,5 | Menos de la mitad de los cultivos cayeron |
| `caida_mayoritaria` | tasa > 0,5 | La mayoría de los cultivos del municipio cayó |

Se descartó el esquema por *ratio medio* porque dejaba 23 casos en la clase severa; la tasa de caída reparte mejor y es la misma magnitud que el cliente ya entiende. El desbalance resultante (48 / 410 / 78 en las 536 muestras) se declara y se compensa con pesos de clase y `WeightedRandomSampler`, nunca remuestreando validación ni prueba.

## 2. Las tres modalidades del sistema completo

- **Rama A · imagen:** chips Sentinel-2 de 224 × 224 px (10 m/px nominal, 5,02 km² estimados por chip) del Copernicus Data Space Ecosystem; cada chip representa el estado del dosel frutal del municipio en un semestre. La CNN (ResNet50 o EfficientNet-B0 con *transfer learning*) produce un embedding visual de 64 dimensiones.
- **Rama B · serie climática:** temperatura promedio y precipitación total semestral (ERA5 vía Open-Meteo, ~9 km, agregadas a semestre) por municipio, en ventanas de años anteriores. RNN, LSTM y GRU compiten con la misma ventana, semilla y número de épocas; la rama produce un embedding temporal de 64 dimensiones.
- **Rama C · tabular:** la modalidad aplanada de la Fase 1 (producción anual por municipio–cultivo–ciclo, rezagos, mediana de 5 años, tendencia) agregada a municipio–año–semestre; un MLP produce un embedding de 16 dimensiones.
- **Fusión tardía:** concatenación de los tres embeddings (144 características) con compuertas aprendidas y salida de tres clases. La ablación compara las cuatro configuraciones (solo imagen, solo serie, solo tabular, fusionado) con tres semillas (42, 7, 2024).
- **Pregunta de control, «¿La imagen contiene algo que un número no contenga?»:** Sí. El chip Sentinel-2 contiene el estado del dosel frutal del propio semestre (vigor, fenología, respuesta al estrés hídrico), información que la producción agregada y la serie climática municipal no contienen. La ablación mide si esa información aporta de forma estable, y la respuesta honesta es que aporta numéricamente pero no de forma concluyente (ΔF1 = +0,0127; Δ/σ = 0,26; intervalos agrupados solapados).

## 3. Fuentes (con enlaces y licencia)

| Modalidad | Fuente (productor primario) | Enlace o DOI | Licencia y versión | Dónde se verificó la licencia | ¿Datos de personas? |
| --- | --- | --- | --- | --- | --- |
| Imagen | Sentinel-2 MSI (producto TCI, chips 224 × 224) · Copernicus Data Space Ecosystem (ESA) | https://dataspace.copernicus.eu/ | Datos Copernicus Sentinel: uso libre y gratuito, con atribución («Copernicus Sentinel data, [año]») | Portal de acceso Copernicus (términos y condiciones del Data Space Ecosystem) y campo `licencia` del manifiesto de chips | No (imágenes de satélite; no muestran personas) |
| Temporal | Producción de frutales en el Valle del Cauca · Gobernación del Valle del Cauca (portal `datos.gov.co`, dataset `8xap-gecf`) | https://www.datos.gov.co/api/v3/views/8xap-gecf/query.json | CC BY-SA 4.0 (Creative Commons Atribución–CompartirIgual) | Metadatos del dataset en la API de datos.gov.co (campo `license`: `CC_40_BY_SA`), consultados en el cuaderno, celda 5 | No (registros agregados por municipio, cultivo y ciclo; sin personas) |
| Clima | ERA5 / ERA5-Land · Copernicus Climate Change Service (C3S), servido por Open-Meteo Historical Weather API | https://open-meteo.com/en/docs/historical-weather-api | Open-Meteo: CC BY 4.0; ERA5: licencia Copernicus C3S (acceso abierto con atribución) | Documentación de Open-Meteo y ficha del producto ERA5 en el Climate Data Store | No (rejilla climática agregada a municipio y semestre) |
| Coordenadas | Códigos y nombres del propio dataset `8xap-gecf` + geocodificación Nominatim (OpenStreetMap) | https://nominatim.openstreetmap.org/ | ODbL 1.0 (OpenStreetMap) para las coordenadas; los códigos y nombres son del dataset oficial | Cabecera de `coords_municipios_valle.csv` y términos de Nominatim | No (coordenadas de cabeceras municipales, no de predios ni personas) |
| Pesos preentrenados | ResNet50 y EfficientNet-B0 · PyTorch `torchvision` (ImageNet) | https://pytorch.org/vision/stable/models.html | BSD-3-Clause (torchvision); pesos ImageNet con fines de investigación y uso académico | Documentación de `torchvision.models` y salida de la celda 24 | No |

## 4. Por qué NO es un reto resuelto

1. **El dato es crudo:** se descarga en el cuaderno directamente de la API oficial de `datos.gov.co` (celda 5) con registro de fecha de descarga, tamaño (3 106 210 bytes) y huella SHA-256 **antes** de cualquier transformación. La Fase 2 verifica que el SHA-256 sea idéntico al de la Fase 1 (`5f2ec835…`): misma fuente, mismos bytes.
2. **No proviene de Kaggle ni de una réplica suya:** la celda 6 consulta la API de búsqueda de Kaggle y devuelve **0 resultados** para «produccion frutales valle del cauca»; el origen declarado es la API Socrata del portal oficial.
3. **No hay solución pública que baste con copiar:** la etiqueta de tres clases (tasa de caída por municipio–año), la llave `(id_municipio, anio, semestre)`, la partición cronológica agrupada, las líneas base de persistencia y clase mayoritaria, la ablación con tres semillas y los intervalos de confianza agrupados se construyen en el cuaderno sobre el dato crudo, con pruebas automáticas de no filtración y de no solapamiento de grupos.
4. **Los insumos derivados son trazables:** 536 chips con SHA-256 único y 0 repetidos, 588 filas de clima y 42 municipios con coordenada, cada uno con su huella registrada (anexo B).

Las evidencias completas del test de procedencia se documentan en el anexo B.

## 5. Plan de la Fase 2, clave de alineación y prueba de acoplamiento

- **Modalidad que se modela:** sistema multimodal aplanado a una tabla de **536 muestras** (municipio–año–semestre) × 14 columnas, construida al acoplar los 536 chips con las 588 filas de clima por la llave `(id_municipio, anio, semestre)`. Cobertura: 42 municipios, años 2016–2022, 536 chips con escena útil de 588 combinaciones posibles.
- **Paso desde la Fase 1:** el MLP tabular de la Fase 1 queda como rama C y como línea base; la Fase 2 añade la CNN para la rama de imagen y la RNN/LSTM/GRU para la serie climática, con fusión tardía.
- **Clave de alineación (se marca una):**
  - [ ] Agregada, p. ej., (región, mes), con su salvedad de fuga de datos y de rasgo casi constante: no elegida; la llave concreta del proyecto es por muestra (*ver casilla marcada*).
  - [x] Por muestra, p. ej., (finca, semana): llave concreta (entidad + ventana) y fuente fechada y georreferenciada que la habilita: **llave `(id_municipio, anio, semestre)`** (entidad = municipio con código del dataset, ventana = semestre), habilitada por la fuente semestral de clima y de chips, fechada (2016–2022) y georreferenciada (42 municipios del Valle del Cauca). Salvedad declarada: varios cultivos del mismo municipio–año–semestre **heredan el mismo chip y el mismo vector climático**; el cuaderno lo declara y evalúa la Fase 2 como señal complementaria, no como predictor individual.
- **Prueba de acoplamiento (obligatoria):** diez filas reales en el anexo A, con archivo de chip, SHA-256, clima y clase observada.
- **Partición cronológica estricta y agrupada:** entrenamiento ≤ 2018 (216 muestras, 119 grupos), validación 2019–2020 (156 muestras, 79 grupos), prueba ≥ 2021 (164 muestras, 84 grupos). Ningún grupo `(id_municipio, anio)` se parte entre conjuntos (`assert` en la celda 13). La proporción no es 70/15/15 porque la partición es cronológica: se declara y se compensa con intervalos de confianza por bootstrap agrupado.
- **Fuga que se evita:** con una partición aleatoria 70/30 y semilla 42, el **66,5 %** de las muestras de prueba compartiría municipio–año con alguna muestra de entrenamiento. Por eso la partición es cronológica y agrupada, no aleatoria.
- **Umbral operativo:** se barre **solo en validación** con costo FN:FP = 3:1 y se congela en **0,52** antes de mirar prueba. En prueba: 9 aciertos, 29 caídas no alertadas, 10 falsas alarmas, 116 no-alertas correctas; costo 3 × 29 + 10 = 97.

## 6. Línea base comprometida

- **Clase mayoritaria** (predecir siempre «caída parcial», la clase dominante con 410 de 536 muestras): es la referencia trivial que cualquier modelo debe superar; su F1 macro es bajo por construcción y su *recall* de caída mayoritaria es 0.
- **Persistencia climática** (alertar caída en `t` si la tasa de `t−1` ya era caída): en prueba **RMSE 0,2122 · MAE 0,1570 · F1 macro 0,4364 · accuracy 0,6890**. Supera a la RNN de la rama climática (RMSE 0,2238 · F1 macro 0,3419): añadir complejidad no garantiza mejorar el pronóstico simple.
- **MLP tabular de la Fase 1** (rama C): F1 macro **0,3466 ± 0,0947** en prueba, recall de caída mayoritaria 0,6667.
- **Fusión de tres ramas:** F1 macro **0,3649 ± 0,0183** (IC 95 % agrupado 0,294–0,439), accuracy 0,6484 ± 0,0224, recall de caída mayoritaria 0,2281. Supera numéricamente a la mejor rama individual (solo imagen, 0,3521) en **+0,0127**, con Δ/σ = 0,26 e intervalos solapados: **no se demuestra una mejora concluyente**.
- La partición cronológica, la semilla **42** y estas cifras se conservan: son el punto de comparación de la Fase 2 y de una eventual Fase 3.

## 7. Riesgos éticos y protección de datos

| Riesgo | Daño para el cliente | Mitigación |
| --- | --- | --- |
| Sesgo de muestreo o representatividad | Municipios o cultivos con pocas observaciones reciben probabilidades menos fiables; la prevalencia cambia con los años (prueba 2021–2022: 8 sin caída, 118 parciales, 38 mayoritarias). | Reportar métricas por subregión y cultivo; no decidir sobre series con menos de 5 años; reentrenamiento anual y monitoreo del recall por año. |
| Falsa alarma | Sobrecosto de logística y visitas técnicas innecesarias en la red de apoyo. En prueba, 10 falsas alarmas con el umbral 0,52. | Segunda verificación con reportes de campo; el modelo es soporte a la decisión, no un dictamen. |
| Alarma omitida | Sin apoyo oportuno: pérdida de cosecha, sobreprecio de abastecimiento, productores sin asistencia. Es el error más costoso: 29 caídas mayoritarias no alertadas en prueba. | Umbral orientado a *recall* elegido en validación con costo explícito FN:FP = 3:1 (umbral operativo 0,52) y revisión humana de las alertas de alta probabilidad. |
| Lectura excesiva de la imagen | Un chip de 224 px no identifica un predio ni una finca; atribuir la alerta a un productor concreto sería un uso indebido. | Declarar que la unidad es el municipio–semestre y que Grad-CAM es una inspección cualitativa, no una explicación causal. |
| Deriva temporal | El modelo se entrenó con 2016–2020 y se evaluó en 2021–2022; no hay datos posteriores a 2022. | No emitir predicciones para 2023 o fechas posteriores; declarar la restricción en el dashboard y en la sustentación. |

El checklist de protección de datos va en el anexo C, uno por fuente.

## 8. Cita APA 7 de cada fuente

- Gobernación del Valle del Cauca. (2024). *Producción de frutales en el Valle del Cauca* [Conjunto de datos]. datos.gov.co. Recuperado el 4 de noviembre de 2026, de https://www.datos.gov.co/d/8xap-gecf
- European Space Agency. (2025). *Sentinel-2* [Misión de observación de la Tierra]. Copernicus Data Space Ecosystem. https://dataspace.copernicus.eu/
- Muñoz Sabater, J. (2019). *ERA5-Land monthly averaged data from 1950 to present* [Conjunto de datos]. Copernicus Climate Change Service (C3S) Climate Data Store. https://doi.org/10.24381/cds.68d2bb30
- Open-Meteo. (2026). *Historical Weather API* [Documentación]. https://open-meteo.com/en/docs/historical-weather-api
- OpenStreetMap contributors. (2026). *Nominatim geocoding API* [Servicio web]. https://nominatim.openstreetmap.org/
- Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., … Chintala, S. (2019). PyTorch: An imperative style, high-performance deep learning library. En *Advances in Neural Information Processing Systems 32* (pp. 8024–8035). Curran Associates.
- He, K., Zhang, X., Ren, S. y Sun, J. (2016). Deep residual learning for image recognition. En *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition* (pp. 770–778). IEEE. https://doi.org/10.1109/CVPR.2016.90
- Tan, M. y Le, Q. V. (2019). EfficientNet: Rethinking model scaling for convolutional neural networks. En *Proceedings of the 36th International Conference on Machine Learning* (pp. 6105–6114). PMLR.
- Guío Español, A., Tamayo Uribe, E. y Gómez Ayerbe, P. (2021). *Marco ético para la inteligencia artificial en Colombia*. Presidencia de la República de Colombia.

---

## Anexo A · Prueba de acoplamiento

Clave: (id_municipio, anio, semestre) — entidad = municipio (código del dataset), ventana = semestre

| N.º | Clave | Dato de la rama de imagen (archivo · bytes · SHA-256) | Dato de la serie climática (temperatura · precipitación) | Clase observada |
| --- | --- | --- | --- | --- |
| 1 | Buenaventura · 2021-S1 | `mun_76109_2021_S1.png` · 84 828 B · `92b4799c6335747d…` | 25,40 °C · 3 710,2 mm | `caida_parcial` |
| 2 | Buenaventura · 2022-S1 | `mun_76109_2022_S1.png` · 71 887 B · `24e57a6fd89c80a8…` | 25,06 °C · 3 242,4 mm | `caida_mayoritaria` |
| 3 | La Unión · 2021-S1 | `mun_76400_2021_S1.png` · 66 681 B · `e3f47eda6697e721…` | 21,85 °C · 1 079,6 mm | `caida_mayoritaria` |
| 4 | La Unión · 2022-S1 | `mun_76400_2022_S1.png` · 72 183 B · `04ef46de1dc251f1…` | 21,09 °C · 2 156,2 mm | `caida_mayoritaria` |
| 5 | Sevilla · 2021-S1 | `mun_76736_2021_S1.png` · 62 855 B · `d3ca11b0cff20e3d…` | 18,12 °C · 1 235,0 mm | `caida_parcial` |
| 6 | Sevilla · 2022-S1 | `mun_76736_2022_S1.png` · 35 120 B · `523cf9a477fb6b07…` | 17,60 °C · 1 433,7 mm | `sin_caida` |
| 7 | Toro · 2021-S1 | `mun_76823_2021_S1.png` · 71 491 B · `fc8edec6c7d1d54d…` | 22,21 °C · 896,3 mm | `caida_parcial` |
| 8 | Toro · 2022-S1 | `mun_76823_2022_S1.png` · 79 006 B · `c1f96d7bb7bbda36…` | 21,38 °C · 1 696,3 mm | `caida_parcial` |
| 9 | Yumbo · 2021-S1 | `mun_76892_2021_S1.png` · 90 125 B · `d7884d7cff105426…` | 21,05 °C · 3 010,1 mm | `caida_mayoritaria` |
| 10 | Yumbo · 2022-S1 | `mun_76892_2022_S1.png` · 91 799 B · `d8a11a2ab68e65eb…` | 20,57 °C · 3 512,9 mm | `caida_mayoritaria` |

*Las diez filas son reales y se obtuvieron al cruzar `assets/manifiesto_chips.csv` con `assets/clima_historico_valle_2016_2022.csv` por la llave `(id_municipio, anio, semestre)`; los SHA-256 completos están en el manifiesto. La clase observada proviene de la etiqueta de tres clases construida en la celda 6 del cuaderno.*

Código o consulta que produjo las filas: sección 2 del cuaderno (celdas 12–17), que construye `df_multi` con la llave `(id_municipio, anio, semestre)`, acopla chips y clima, y escribe el manifiesto por chip con bytes, SHA-256 y dimensiones.

## Anexo B · Evidencias del test de procedencia

1. **Cadena de procedencia** (un archivo por fila):

| Archivo (nombre exacto) | URL o DOI del productor primario | Fecha de descarga | Huella SHA-256 |
| --- | --- | --- | --- |
| `8xap-gecf` (respuesta JSON cruda de la API, 3 106 210 bytes) | https://www.datos.gov.co/api/v3/views/8xap-gecf/query.json | 2026-11-04 | `5f2ec835628e8dc28768982a9756775e8962278b3f92ad472a46b61089ea562c` |
| `assets/clima_historico_valle_2016_2022.csv` (588 filas) | https://open-meteo.com/en/docs/historical-weather-api (ERA5) | 2026-11-16 | `0d368c4ec19ad99696d2c20086157ddf93c1a48a551ffc87475ecddff60d2a91` |
| `assets/coords_municipios_valle.csv` (42 municipios) | https://nominatim.openstreetmap.org/ + dataset `8xap-gecf` | 2026-11-16 | `46e9e6a8ae628068bf2e38deca7997a66c06d0e9cc997a104f1115ea05d0b6dc` |
| `assets/manifiesto_chips.csv` (536 chips) | https://dataspace.copernicus.eu/ (Sentinel-2 TCI) | 2026-11-16 | `df6f7485ab170b926aa28c7fcef656e65c558fc3e673733b9227561dbfec26db` |

2. **Descarga trazable:** celda 5 del cuaderno: `requests.get(ENDPOINT)` a la API oficial de datos.gov.co (Socrata), con fecha UTC, tamaño del JSON crudo y SHA-256 calculado antes de transformar; la búsqueda de «kaggle» en el cuaderno (celda 6) devuelve **0 resultados** y la conclusión escrita es «la base se obtiene de la API oficial del portal; no se usó Kaggle ni espejos del reto».
3. **Búsqueda declarada de espejos** (2026-11-04): consulta a la API de Kaggle `https://www.kaggle.com/api/v1/datasets/list?search=produccion%20frutales%20valle%20del%20cauca` → **sin coincidencias (0 resultados)**.
4. **Huella de crudeza** (antes de limpiar): filas × columnas — 9 934 × 7 tras la limpieza (se eliminaron 39 duplicados exactos y se promediaron 58 duplicados de la clave `(id_municipio, cultivo, ciclo, anio)`) · faltantes — 0 % después del `dropna` de `produccion_toneladas`/`anio` · balance de la etiqueta base — 29,3 % de caída (Y = 1) en las 6 764 filas etiquetables · agregación a municipio–año — 294 casos, 42 municipios · muestras multimodales — 536 (48 sin caída, 410 parcial, 78 mayoritaria).
5. **Integridad de los insumos derivados:** 536 chips con 536 SHA-256 únicos y 0 repetidos; dimensiones únicas 224 × 224; área estimada 5,02 km² por chip; metadata de escena, fecha de adquisición y porcentaje de nubes declarada como no disponible (se perdió al recortar y no se inventa).
6. **Contraste con el espejo** (si existe): no existe espejo (0 resultados en Kaggle); no aplica contraste.

## Anexo C · Checklist de protección de datos personales (uno por fuente)

Fuentes: Producción de frutales en el Valle del Cauca (datos.gov.co, `8xap-gecf`), chips Sentinel-2 (ESA), clima ERA5 (Open-Meteo/C3S) y coordenadas municipales (Nominatim/OSM).

Regla de la Fase 2: sin personas identificables. Solo se usan datos públicos, agregados o anonimizados por la fuente oficial. «Ley» = Ley 1581 de 2012; «DUR» = Decreto 1074 de 2015, que compila el Decreto 1377 de 2013.

**Resultado** (se marca uno):

- [x] Sin datos de personas.
- [ ] Datos de personas anonimizados por la fuente.
- [ ] Datos personales o sensibles → no admisibles en la Fase 2; en fases posteriores requieren el visto bueno del docente antes de modelar.

### A. ¿Hay datos personales? (Ley, art. 3 lit. c)

- [x] Se revisaron todas las columnas, imágenes y metadatos en busca de identificadores directos (nombre, documento, correo, teléfono, dirección, número de cuenta, contrato, NIU, matrícula, placa, rostro, voz). La base contiene solo producción agregada por municipio, cultivo, ciclo y año; los chips son imágenes de satélite de 224 px y el clima es una rejilla agregada.
- [x] Se revisaron los identificadores indirectos, que combinados permiten señalar a alguien: coordenadas exactas, fecha + municipio pequeño, edad + sexo + institución, metadatos EXIF/GPS de fotos. El único identificador es el código del municipio, que identifica un territorio, no una persona; las coordenadas son de cabeceras municipales, no de predios.
- [x] Un identificador seudonimizado (p. ej., un NIU o un documento cifrado) se trata como dato personal: sigue siendo «asociable» a la persona. No hay identificadores seudonimizados en la base.

### B. ¿Hay datos sensibles? (Ley, art. 5)

*(No aplica: la base no contiene datos de salud, origen, orientación, políticos ni biométricos; las unidades son municipios, no personas.)*

- [ ] Si los hay, la base es una de estas dos: autorización explícita del titular (art. 6 lit. a; DUR 2.2.2.25.2.3) o finalidad científica o estadística con supresión de identidad (art. 6 lit. e). En este curso, la regla práctica es usar solo conjuntos anonimizados por la fuente oficial.
- [ ] Imágenes médicas y conteos de salud (p. ej., SIVIGILA): se declaran como datos de salud y no se cruzan con fuentes que permitan reidentificar.

### C. ¿Hay niños, niñas o adolescentes? (Ley, art. 7; DUR 2.2.2.25.2.9)

*(No aplica: no hay titulares menores de edad ni registros escolares, pediátricos o de matrícula.)*

- [ ] Si los titulares pueden ser menores (p. ej., pruebas de Estado escolares, matrícula, registros pediátricos), solo se usan datos públicos o anonimizados y agregados de fuente oficial. No se recolectan datos propios de menores en este proyecto.

### D. Base legal o autorización para datos de terceros

- [x] Fuente pública oficial: se citan sus términos de uso. La producción viene del portal oficial de datos abiertos de Colombia (datos.gov.co) con licencia CC BY-SA 4.0 verificada en los metadatos; el clima de Open-Meteo (CC BY 4.0) y ERA5 (C3S, acceso abierto); las coordenadas de OpenStreetMap (ODbL). Que algo esté «en internet» no lo convierte en dato público (DUR 2.2.2.25.2.2): aquí la publicación es formal y con licencia explícita.
- [ ] Datos propios o de una organización (finca, cooperativa, empleador): hay autorización previa, expresa e informada del titular o permiso escrito de la entidad (Ley, arts. 3 lit. a y 9; DUR 2.2.2.25.2.4: escrita, oral o por conducta inequívoca, «en ningún caso el silencio»), y se conserva la prueba (DUR 2.2.2.25.2.5). En la Fase 2 no se usan datos propios.
- [ ] Datos de un empleador: además, hay permiso para usarlos fuera de la empresa y se respeta su confidencialidad (Ley, art. 4 lit. h).

### E. Finalidad (Ley, art. 4 lit. b)

- [x] Finalidad declarada: «uso académico para entrenar y evaluar un modelo en el curso; no se toman decisiones sobre personas identificadas» (celda 7 del cuaderno: alerta temprana de caída de producción para planeación pública, uso estadístico agregado).

### F. Anonimización y riesgo de reidentificación

- [x] Se eliminaron los identificadores directos y se generalizaron los indirectos (p. ej., coordenadas → municipio; fecha → semestre; edad → rangos). No había identificadores directos: el dato ya es agregado por municipio, cultivo y ciclo.
- [x] Se borraron los metadatos EXIF/GPS de las imágenes. Los chips Sentinel-2 se recortaron y se guardaron como PNG sin metadatos de escena ni de fecha; el manifiesto declara esa ausencia en lugar de inventarla.
- [x] Prueba de reidentificación respondida por escrito: «¿podría alguien identificar a una persona combinando estas columnas con información pública?» → No: las columnas describen producción de municipios, cultivos y ciclos, y los chips cubren 5,02 km² de territorio; ninguna fila ni imagen señala a un individuo.

### G. Licencia de uso (de cada fuente, verificada en la fuente primaria)

- [x] Nombre y versión de la licencia, con el enlace donde se verificó: **CC BY-SA 4.0** para la producción (metadatos del dataset, campo `license` = `CC_40_BY_SA`, celda 5); **CC BY 4.0** para Open-Meteo; **licencia Copernicus C3S** para ERA5; **ODbL 1.0** para OpenStreetMap; **BSD-3-Clause** para torchvision.
- [x] Obligaciones anotadas: BY = atribuir e indicar los cambios (atribución a la Gobernación del Valle del Cauca, a Copernicus/ESA, a C3S y a OpenStreetMap en la cita APA y en el README); SA = los derivados redistribuidos de la producción van con la misma licencia (aplica a características tabulares derivadas y a redistribuciones del conjunto); NC = no (el cliente es una entidad pública); ND = no.
- [x] Se cumplen los términos de cada portal (cita obligatoria de la fuente; la descarga se hace por API pública sin registro; no hay prohibición de reidentificar porque no hay personas).

### H. Transferencia o transmisión internacional (Colab, Drive, GitHub, asistentes de IA)

- [x] Se sabe que estos servicios procesan los datos fuera de Colombia (Ley, art. 26; DUR 2.2.2.25.1.3, nums. 4–5, y 2.2.2.25.5.1). Aunque el país de destino figure en la lista de la SIC (Circular Única, Título V, num. 3.2), se exige responsabilidad demostrada.
- [x] A Colab, Drive y GitHub solo se suben datos sin personas identificables (públicos, anonimizados o agregados). El cuaderno y el repositorio contienen solo producción agregada por municipio, chips de satélite y clima agregado.
- [x] A los asistentes de IA no se les pegan registros reales con datos personales: solo el esquema o filas sintéticas. En este proyecto se compartieron con la IA el esquema (columnas y tipos), formas de tensores y conteos agregados (ver bitácora de la Fase 2, sección 3).

### I. Minimización y conservación

- [x] Solo se descargan y conservan las columnas necesarias para el problema (DUR 2.2.2.25.2.1): se eliminan las columnas internas de Socrata (prefijo `:`) y solo se usan las 7 columnas del modelo; los chips se recortan a 224 × 224 px.
- [x] Se declara dónde se guardan los datos crudos y que se borran al terminar el curso o la Fase 3 (DUR 2.2.2.25.2.8), con medidas de seguridad razonables (Ley, art. 4 lit. g): el JSON crudo vive en memoria del cuaderno y su integridad se verifica con el SHA-256 registrado; el repositorio conserva el script de descarga y los manifiestos, no el dato crudo; se eliminarán las copias locales al finalizar la Fase 3.
- [x] Los pesos `.pth` no contienen datos personales: son parámetros del modelo. Se conservan junto con el cuaderno y la configuración para reproducir la inferencia.

### J. Publicación del repositorio (Ley, art. 4 lit. f)

- [x] El repositorio es privado y compartido con el docente, o es público y no contiene datos personales y la licencia de los datos permite redistribuirlos. Repositorio con control de acceso (celda 7 del cuaderno): https://github.com/jhonfcb87colab/ProyectoCentinela.
- [x] Si los datos no se pueden redistribuir, el repositorio trae el script de descarga desde la fuente primaria; la carpeta de datos va en `.gitignore`. El cuaderno descarga los datos de la API oficial al ejecutarse; los datos crudos no se incluyen en el repositorio.
- [x] Las salidas del cuaderno (`df.head()`, ejemplos de chips, capturas) no muestran registros con datos personales. Las salidas publicadas son `df.head()` con producción por municipio y las tablas de métricas agregadas.

**Declaración.** Lo consignado en este checklist es verdadero y se revisó para cada fuente de la Propuesta.

| Integrante | Firma | Fecha (AAAA-MM-DD) |
| --- | --- | --- |
| John Fernando Cruz Becerra | _________JHONFCB_______________ | 2026-11-19 |
