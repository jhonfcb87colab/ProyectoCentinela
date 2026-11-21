# Proyecto Centinela

**Alerta temprana de caída de producción frutícola en el Valle del Cauca**

Sistema de aprendizaje profundo que estima, para cada municipio y semestre, la probabilidad de que la mayoría de sus cultivos frutícolas caiga por debajo del 80 % de su nivel habitual. Cliente: **Secretaría de Agricultura y Desarrollo Rural del Valle del Cauca**. Curso: *Profundización I: Redes Neuronales — Deep Learning* (EA-N-F-004), Módulo 2, Universidad Santo Tomás.

| | |
| --- | --- |
| **Integrante** | John Fernando Cruz Becerra (entrega individual) |
| **Docente** | Javier Mauricio Sierra |
| **Fase 1** | MLP tabular · unidad municipio–cultivo–ciclo–año · etiqueta binaria |
| **Fase 2** | Sistema multimodal CNN + RNN/LSTM/GRU + fusión · unidad municipio–año–semestre · 3 clases |
| **Versión** | v3 · 2026-11-19 (después de la auditoría de IA y de las correcciones del docente) |
| **Semilla** | 42 (Python, NumPy y PyTorch) · estabilidad 42 / 7 / 2024 |

> **Advertencia de alcance.** Los resultados son retrospectivos (2016–2022). El sistema **no emite predicciones para 2023 ni fechas posteriores** y no reemplaza la validación en campo: es una señal complementaria para priorizar revisión técnica.

---

## 1. Resultados en una página

### Fase 2 · prueba cronológica 2021–2022 (164 muestras, 84 grupos)

| Configuración | F1 macro | Accuracy | Recall caída mayoritaria |
| --- | --- | --- | --- |
| Solo imagen (CNN) | 0,3521 ± 0,0445 | 0,5386 | 0,2018 |
| Solo serie climática (RNN) | 0,2788 ± 0,0961 | 0,3821 | 0,3684 |
| Solo tabular (MLP, Fase 1) | 0,3466 ± 0,0947 | 0,4431 | 0,6667 |
| **Fusión de tres ramas** | **0,3649 ± 0,0183** | **0,6484 ± 0,0224** | 0,2281 |

- La fusión supera numéricamente a la mejor rama individual (solo imagen) en **ΔF1 = +0,0127**, con **Δ/σ = 0,26** e intervalos agrupados solapados (fusión 0,294–0,439; imagen 0,279–0,453). **No se demuestra una mejora concluyente.**
- La accuracy de la fusión convive con un *recall* de «sin caída» de **0,000**: el desbalance de clases oculta errores en categorías minoritarias. Por eso la métrica principal es F1 macro, no accuracy.
- **Rama climática:** la RNN obtuvo RMSE 0,2238 y F1 macro 0,3419; la **persistencia** (tasa de t−1) la superó con RMSE 0,2122 y F1 macro 0,4364. Añadir complejidad no garantiza mejorar el pronóstico simple.
- **Rama visual:** ResNet50 con *fine-tuning* en dos etapas, F1 macro 0,3976 (IC 95 % agrupado 0,280–0,516).

### Alerta temprana y umbral operativo

| Indicador | Valor |
| --- | --- |
| Umbral operativo (elegido solo en validación, costo FN:FP = 3:1) | **0,52** |
| Prueba S1 · casos municipio–semestre | 81 |
| Caídas mayoritarias ocurridas en S1 | 19 |
| Caídas detectadas por la alerta | **3 de 19** · recall 0,158 |
| Alertas emitidas / falsas alarmas | 8 / 5 |
| Matriz operativa en prueba | 9 aciertos · 29 no alertadas · 10 falsas alarmas · 116 no-alertas correctas |
| Costo operativo en prueba | 3 × 29 + 10 = **97** |

### Fase 1 · referencia heredada

| Modelo | Accuracy | Recall caída | Precisión caída | F1 caída |
| --- | --- | --- | --- | --- |
| Clase mayoritaria | 0,649 | 0,000 | 0,000 | 0,000 |
| Persistencia | **0,792** | 0,612 | **0,749** | **0,674** |
| MLP tabular · umbral 0,50 | 0,716 | **0,683** | 0,581 | 0,628 |
| MLP tabular · umbral operativo 0,55 | 0,733 | 0,642 | 0,614 | 0,628 |

El MLP **no supera** a la persistencia en accuracy ni en F1: solo gana en *recall* de caída (0,683 frente a 0,612), a costa de más falsos positivos. Esa es la conclusión honesta de la Fase 1 y el punto de partida de la Fase 2.

La Fase 1 fijó la etiqueta binaria (`y = 1` si la producción cae por debajo del 80 % de la mediana de los 5 años anteriores), la partición cronológica ≤2018 / 2019–2020 / ≥2021, el costo asimétrico FN:FP = 3:1 y la semilla 42. La Fase 2 **verifica** ese empalme leyendo el código fuente del cuaderno de la Fase 1, no una copia de sus conclusiones (celda 15: 10 de 10 constantes coinciden, SHA-256 del crudo idéntico).

---

## 2. Contenido del repositorio

```
ProyectoCentinela/
├── 01_DEV_ACTIVIDAD_FASE_01.ipynb        # Fase 1 · MLP tabular
├── 02_DEV_ACTIVIDAD_FASE_02.ipynb        # Fase 2 · sistema multimodal (cuaderno principal)
├── 02_DEV_ACTIVIDAD_FASE_02.html         # Resultados ejecutados de la Fase 2
├── 02_INFORME_TECNICO_FASE_02_ACTUALIZADO_v2.pdf
├── Dashboard_Cliente_Centinela_Fase_2.html      # Dashboard para la Secretaría
├── Presentacion_Suistentacion_Proyecto_Centinela_Fase_2.html  # Presentación para el docente
├── propuesta-de-datos-fase1.md           # Propuesta de datos · Fase 1
├── propuesta-de-datos-fase2.md           # Propuesta de datos · Fase 2 (v3)
├── bitacora-ia fase1.md                  # Bitácora de IA · Fase 1 (E-1 a E-6)
├── bitacora-ia fase2.md                  # Bitácora de IA · Fase 2 (E-7 a E-18)
├── README.md
├── assets/                               # Insumos congelados y material de apoyo
│   ├── coords_municipios_valle.csv       # 42 municipios · código, nombre, lat, lon
│   ├── clima_historico_valle_2016_2022.csv  # 588 filas · clima semestral ERA5
│   ├── manifiesto_chips.csv              # 536 chips · bytes, SHA-256, dimensiones
│   ├── avance_clima_temp.csv             # Avance intermedio del clima (no lo usa el cuaderno)
│   ├── Logo_USTA.png                     # Logo institucional del dashboard
│   ├── _nb01_dump.txt · _nb02_dump.txt   # Volcados de texto de los cuadernos
│   ├── _extracted_nb_details.json        # Detalle extraído de los cuadernos
│   └── _guia_texto.txt                   # Texto de la guía del curso
├── dataset_imagenes_sentinel2/           # Chips PNG 224×224 (no versionados)
├── figuras/                              # Figuras de la Fase 1
├── figuras_fase2/                        # 21 figuras de la Fase 2
├── pesos_fase2/                          # 31 checkpoints PyTorch (.pth)
└── venv/                                 # Entorno local (no versionado)
```

> Los archivos `.pth` son pesos/checkpoints: por sí solos no contienen la arquitectura, el preprocesamiento ni el umbral. Para reproducir inferencia se necesita además el cuaderno, la configuración y los insumos.

---

## 3. Inicio rápido

```bash
# 1. Entorno
python -m venv venv
venv\Scripts\activate            # Windows
pip install -r requirements.txt  # torch, torchvision, pandas, numpy, scikit-learn, matplotlib, pillow, requests

# 2. Abrir el cuaderno de la Fase 2
jupyter lab 02_DEV_ACTIVIDAD_FASE_02.ipynb
```

El cuaderno descarga la producción desde la API oficial de `datos.gov.co` (`8xap-gecf`) y usa los CSV congelados de clima y coordenadas en `assets/`. Los chips Sentinel-2 se leen de `dataset_imagenes_sentinel2/`; si faltan, el manifiesto indica qué archivo corresponde a cada llave.

**Orden de ejecución:** secciones 1 → 7. Las celdas de verificación (`assert`) detienen la ejecución si la partición agrupada se rompe, si el escalador se reajusta con validación o prueba, o si el empalme con la Fase 1 deja de coincidir.

### Reproducibilidad registrada

| Insumo | SHA-256 |
| --- | --- |
| Crudo `8xap-gecf` (3 106 210 B) | `5f2ec835628e8dc28768982a9756775e8962278b3f92ad472a46b61089ea562c` |
| `assets/clima_historico_valle_2016_2022.csv` | `0d368c4ec19ad99696d2c20086157ddf93c1a48a551ffc87475ecddff60d2a91` |
| `assets/coords_municipios_valle.csv` | `46e9e6a8ae628068bf2e38deca7997a66c06d0e9cc997a104f1115ea05d0b6dc` |
| `assets/manifiesto_chips.csv` | `df6f7485ab170b926aa28c7fcef656e65c558fc3e673733b9227561dbfec26db` |

---

## 4. Datos

| Modalidad | Fuente | Licencia | Verificación |
| --- | --- | --- | --- |
| Producción frutícola | `datos.gov.co`, dataset `8xap-gecf` (Gobernación del Valle del Cauca) | CC BY-SA 4.0 | Campo `license` de la API + SHA-256 del crudo |
| Imagen | Sentinel-2 MSI, producto TCI 224×224 (ESA / Copernicus) | Copernicus, uso libre con atribución | SHA-256, bytes y dimensiones por chip |
| Clima | ERA5 / ERA5-Land vía Open-Meteo Historical API | CC BY 4.0 (Open-Meteo) · C3S (ERA5) | SHA-256 del CSV congelado |
| Coordenadas | Códigos del dataset + Nominatim (OpenStreetMap) | ODbL 1.0 | SHA-256 del CSV y `assert` de 42 municipios |

- **Llave de alineación:** `(id_municipio, anio, semestre)`. Entidad = municipio (código del dataset), ventana = semestre.
- **Cobertura:** 42 municipios · 2016–2022 · 536 chips con escena útil de 588 combinaciones · 588 filas de clima.
- **Clases:** `sin_caida` (48) · `caida_parcial` (410) · `caida_mayoritaria` (78). La clase se deriva de la **tasa de caída** municipal: 0 → sin caída; (0, 0,5] → parcial; > 0,5 → mayoritaria.
- **Partición cronológica agrupada:** 216 / 156 / 164 muestras (119 / 79 / 84 grupos). Ningún grupo municipio–año cruza conjuntos.
- **Fuga evitada:** una partición aleatoria 70/30 habría dejado el **66,5 %** de las muestras de prueba con municipio–año compartido con entrenamiento.
- **Sin datos personales:** solo registros agregados por municipio, cultivo y ciclo; imágenes de satélite y clima agregado. Checklist completo en `propuesta-de-datos-fase2.md`, anexo C.

---

## 5. Arquitectura de la Fase 2

```
Chip Sentinel-2 224×224 ──► CNN (ResNet50 / EfficientNet-B0, fine-tuning 2 etapas) ──► embedding 64
Serie climática (ventana) ──► RNN / LSTM / GRU (64 unidades) ────────────────────────► embedding 64
Tabla municipio–año–semestre ──► MLP (16 unidades) ─────────────────────────────────► embedding 16
                                                                                        │
                                                              concatenación 144 + compuertas
                                                                                        │
                                                                              softmax 3 clases
```

- **Fusión tardía**, no temprana: concatenar píxeles con la serie destruiría la estructura espacial y produciría un vector de más de 150 000 entradas para 216 muestras.
- **Desbalance:** `WeightedRandomSampler` + pesos de clase calculados **solo con train** (`sin_caida` 3,00 · `parcial` 0,42 · `mayoritaria` 3,43). Se rechazó SMOTE: no aplica a tensores de imagen y, antes de la partición, filtra información.
- **Normalización:** el escalador climático se ajusta solo con train y se aplica con `transform` a validación y prueba.
- **Umbral:** barrido solo en validación con costo FN:FP = 3:1; se congela en 0,52 antes de mirar prueba.
- **Interpretabilidad:** Grad-CAM sobre la última capa convolucional, con desnormalización previa y declarado como inspección cualitativa, no como explicación causal.

---

## 6. Entregables y a quién sirve cada uno

| Archivo | Para quién | Qué contiene |
| --- | --- | --- |
| `02_DEV_ACTIVIDAD_FASE_02.ipynb` / `.html` | Docente · evaluación técnica | Cuaderno completo con celdas ejecutadas, verificación de empalme, ablación, umbral y conclusiones |
| `Dashboard_Cliente_Centinela_Fase_2.html` | Secretaría de Agricultura | Lectura ejecutiva, comparación de ramas, alerta S1, mapa de riesgo, evidencias y descarga de pesos |
| `Presentacion_Suistentacion_Proyecto_Centinela_Fase_2.html` | Docente · sustentación | Nueve secciones navegables, figuras ampliables, exportación a Word/PDF y guion de sustentación |
| `propuesta-de-datos-fase2.md` | Docente · criterio de datos | Fuentes, licencias, llave, acoplamiento, partición, líneas base, riesgos y checklist de protección de datos |
| `bitacora-ia fase2.md` | Docente · criterio de IA | Doce interacciones E-7 a E-18, auditoría real con reproducción (E-11) y control de calidad |
| `pesos_fase2/*.pth` | Reproducción | 31 checkpoints: ablación, fusión, CNN, RNN/LSTM/GRU y entrega final |

---

## 7. Mapa de la rúbrica

| Criterio | Dónde se evidencia |
| --- | --- |
| 1 · Problema y pertinencia | §1 del cuaderno; dashboard «Lectura ejecutiva»; presentación §01 |
| 2 · Datos y procedencia | `propuesta-de-datos-fase2.md` §3–§5 y anexos A–C; celdas 5–17 |
| 3 · Alineación multimodal | Llave `(id_municipio, anio, semestre)`; anexo A con 10 filas reales; celdas 12–17 |
| 4 · Arquitectura especializada | CNN + RNN/LSTM/GRU + fusión tardía; celdas 20–41; presentación §05–§07 |
| 5 · Uso y auditoría de IA | `bitacora-ia fase2.md` E-7 a E-18; auditoría E-11 con reproducción |
| 6 · Evaluación honesta | F1 macro + IC bootstrap agrupado; ablación con 3 semillas; líneas base; celdas 38–47 |
| 7 · Comunicación | Dashboard y presentación; limitaciones y siguiente paso declarados |

---

## 8. Limitaciones declaradas

1. **No hay mejora concluyente de la fusión:** ΔF1 = +0,0127, Δ/σ = 0,26, intervalos solapados.
2. **La alerta S1 recupera 3 de 19 caídas mayoritarias** (recall 0,158): no debe usarse como único criterio de priorización.
3. **El recall de «sin caída» en la fusión es 0,000:** la accuracy agregada oculta ese fallo.
4. **La persistencia supera a la RNN climática:** la rama climática no se presenta como mejora demostrada.
5. **Los chips no conservan escena, fecha ni porcentaje de nubes:** esa metadata se perdió al recortar y el manifiesto lo declara en lugar de inventarlo.
6. **Los datos terminan en 2022:** no se emiten predicciones para 2023 o posteriores.
7. **El costo 3:1 es una preferencia operativa declarada**, no un costo monetario validado por la Secretaría; el umbral debe acordarse antes de un piloto.

---

## 9. Próximos pasos sugeridos

- Piloto con supervisión de técnicos y validación contra reportes de campo.
- Definición conjunta del costo de errores (FN:FP) con la Secretaría.
- Mejora del co-registro de datos: recuperar escena, fecha y nubosidad de los chips.
- Ampliar la serie a 2023–2025 cuando exista dato oficial, con reentrenamiento anual y monitoreo de deriva.
- Evaluar una fusión con atención (cross-attention) y comparar contra la fusión por compuertas con la misma partición.

---

## 10. Cómo citar

Cruz Becerra, J. F. (2026). *Proyecto Centinela: alerta temprana de caída de producción frutícola en el Valle del Cauca* (Fase 2, v3) [Cuaderno de código y conjunto de resultados]. Universidad Santo Tomás.

## 11. Licencia y atribución

- Código y documentos de este repositorio: uso académico.
- Producción frutícola: CC BY-SA 4.0 · Gobernación del Valle del Cauca (`datos.gov.co`, `8xap-gecf`). Los derivados redistribuidos conservan la misma licencia.
- Imágenes: «Copernicus Sentinel data» · ESA.
- Clima: ERA5 · Copernicus Climate Change Service (C3S) y Open-Meteo (CC BY 4.0).
- Coordenadas: © OpenStreetMap contributors (ODbL 1.0).
- Pesos preentrenados: torchvision (BSD-3-Clause).
