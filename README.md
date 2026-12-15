# proyecto-Tratamiento-de-Datos
**Proyecto final de Tratamiento de Datos. Máster en Ingeniería de Telecomunicaciones (UC3M)**
 
Autores: Carmen Chico Castellano (100496152) · Alba Fernández de Paredes (100496200) · Andrea González García (100496361) · Gonzalo Mañero Orduña (100496069)

 
## Índice
1. [Problema y conjunto de datos](#1-problema-y-conjunto-de-datos)
2. [Análisis exploratorio](#2-análisis-exploratorio)
3. [Metodología](#3-metodología)
4. [Resultados y discusión](#4-resultados-y-discusión)
5. [Extensión: ¿qué aporta el texto frente a los metadatos?](#5-extensión-qué-aporta-el-texto-frente-a-los-metadatos)
6. [Conclusiones y limitaciones](#6-conclusiones-y-limitaciones)
7. [Reproducibilidad y estructura del repositorio](#7-reproducibilidad-y-estructura-del-repositorio)
8. [Reconocimiento de autoría](#8-reconocimiento-de-autoría)
 
---
 
## 1. Problema y conjunto de datos
 
El objetivo es clasificar los resúmenes de 35.378 proyectos financiados por el programa Horizonte 2020 en su categoría temática EuroSciVoc de nivel 2. Se trata de un problema de clasificación multiclase con clases desbalanceadas. Cada proyecto incluye, además del resumen, metadatos como coste, contribución de la UE, fechas, país coordinador y países participantes, y uno o varios códigos EuroSciVoc (`euroSciVocCode`).
 
**Construcción de la etiqueta.** Seguimos las reglas del enunciado:
- Cada código EuroSciVoc se busca en `SciVocCodes.xlsx`. De su ruta en la jerarquía (`full_path`) se obtienen su ancestro de **nivel 1**, el primer elemento, y su ancestro de **nivel 2**, el segundo.
- Se descartan los códigos que no llegan al nivel 2.
- La etiqueta de cada proyecto es el ancestro de nivel 2 del primer código válido. También se guarda la lista completa de categorías L2 del proyecto para el análisis de errores.
- Se eliminan los proyectos sin ninguna categoría L2 válida.
 
| | Valor |
|---|---|
| Proyectos originales | 35.378 |
| Proyectos conservados | **31.982 (90,40 %)**. La referencia del enunciado es ~90,31 %; la diferencia es de unos 30 proyectos |
| Proyectos con todos sus términos bajo la misma categoría L2 | ~32 % |
| Clases nivel 2 / nivel 1 | **39 / 6** |
| Partición estratificada (por L2) | Train 22.387 (70 %) · Val 4.797 (15 %) · Test 4.798 (15 %) |
 
Las etiquetas se generaron en parte con herramientas automáticas de PLN aplicadas al mismo texto que usamos como entrada, y dos tercios de los proyectos pertenecen a varias áreas. Por eso existe un **techo de rendimiento** que impide alcanzar tasas cercanas al 100 % (sección 4.4).
 
## 2. Análisis exploratorio
 
**Valores ausentes** (dataset bruto): `euroSciVocCode` 3.326, `startDate`/`endDate` 11, `masterCall` 20.358, `publicationID` 18.166, `patentID` 34.499. El resumen no falta en ningún proyecto.
 
**Distribución de la variable objetivo.** Las 39 clases están muy desbalanceadas. La más frecuente, *biological sciences*, reúne el 10,8 % de los proyectos, y varias clases tienen menos de 40 ejemplos en todo el dataset (*other medical sciences*, *veterinary sciences*, *environmental biotechnology*, *agricultural biotechnology*, *media and communications*).
 
![Distribución de clases L2](./resultados/paso2_plot1.png)
![Distribución de clases L1](./resultados/paso2_plot2.png)
 
**Baseline (clase mayoritaria).** Este es el modelo de referencia que todo lo demás debe superar:
 
| Nivel | Accuracy | Macro-F1 |
|---|---|---|
| L2 (39 clases) | 10,83 % | 0,005 |
| L1 (6 clases) | 39.16 % | 0,0938 |
 
El macro-F1 del baseline es casi nulo porque solo la clase mayoritaria tiene F1 > 0. Por eso usamos **macro-F1 como métrica principal**: con este desbalance, la accuracy premia acertar las clases grandes e ignorar las pequeñas.
 
**Estadísticas básicas.** Los resúmenes tienen de media **265 palabras**, con una distribución muy concentrada entre 250 y 300. La mayoría de los proyectos empezaron entre 2015 y 2021. Los principales países coordinadores son UK, ES, DE, FR e IT.
 
![Estadísticas básicas](./resultados/paso2_plot3.png)

**Texto.** Los términos más frecuentes son genéricos del dominio (*project*, *development*, *system*, *will*, *based*, *aim*...). Se comportan como *stopwords* específicas del corpus, y por eso aplicamos poda por frecuencia máxima de documento (`max_df=0.5`).
 
![Nube de palabras](./resultados/paso2_plot4_nubepalabras.png)

--- Ejemplos por clase ---

**[biological sciences]** Understanding how organisms adapt to their environments is a long-standing problem in Biology with far-reaching implications: adaptation affects the ability of species to survive in changing environments, host-pathogen interactions, and resistance to...

**[computer and information sciences]** Data explosion on the web, fuelled by social networking, micro-blogging, as well as crowdsourcing, has led to the Big Data phenomenon. This is characterized by increasing volumes of structured, semi-structured and unstructured data, originating from ...

**[physical sciences]** In the last decades, X-ray astronomy provided a wealth of information on the neutron star thermal history, surface temperature distribution, surface magnetic field strength, outburst and flaring activity. It has been recently shown, that many of thes...

**[environmental engineering]** ENHANCE (Environmental Humanities for a Concerned Europe) will provide the first fully coordinated training programme for Environmental Humanities in Europe. It will train twelve early-stage researchers, joining three leading universities for environ...

**[basic medicine]** The current Ebola Virus Disease (EVD) outbreak has caused more than 5000 deaths within a few months in West Africa (Guinea, Sierra Leone and Liberia being the most severely affected countries), including numerous healthcare workers. It is now is seri...

 
## 3. Metodología
 
### 3.1 Representaciones
 
| Representación | Decisiones |
|---|---|
| **TF-IDF** | Preprocesado con spaCy (`en_core_web_sm`): tokenización, minúsculas, solo tokens alfabéticos, eliminación de stopwords y tokens de ≤2 caracteres, y **lematización**. `TfidfVectorizer(min_df=5, max_df=0.5, ngram_range=(1,2), max_features=20000, sublinear_tf=True)`, con normalización L2. Vocabulario de 20.000 términos. **Ajustado solo con train.** |
| **Word2Vec** | Skip-gram (`vector_size=200, window=5, min_count=5`) **entrenado por nosotros solo con train**, sobre los tokens ya preprocesados. Cada documento es la **media** de sus vectores de palabra. Las palabras **OOV se omiten**: suponen un 2,6 % de los tokens en train, 3,5 % en val y 3,6 % en test. Solo 1 documento (val) se queda sin tokens utilizables y se representa con el vector cero. `StandardScaler` ajustado en train. |
| **BERT congelado** | `bert-base-uncased` como extractor de características, sin actualizar pesos. Usa el **texto sin preprocesar**. El vector de documento es el **mean pooling** de `last_hidden_state` ponderado por la `attention_mask`, de modo que el padding no cuenta. Los resúmenes de más de 512 tokens se **truncan** conservando el inicio: solo un 0,09% en train (mediana de 367 tokens, percentil 95 de 423). `StandardScaler` ajustado en train. |
 
Todos los parámetros que se estiman a partir de los datos (vocabulario, IDF, Word2Vec, escaladores, codificadores) se ajustan **solo con la partición de entrenamiento** y después se aplican a validación y test.
 
### 3.2 Modelos y búsqueda de hiperparámetros
 
Todos los hiperparámetros se eligen por **macro-F1 en validación**. El conjunto de test solo se usa una vez, para la evaluación final.
 
| Modelo | Búsqueda |
|---|---|
| **Regresión logística** (scikit-learn) | `C ∈ {0.1, 1, 5}` × `class_weight ∈ {None, balanced}`, `max_iter=1000` |
| **MLP en PyTorch** | Linear → BatchNorm → ReLU → Dropout → Linear, con AdamW (`weight_decay=1e-4`), batch 64 y cross-entropy. Rejilla: `hidden ∈ {256, 512}` × `dropout ∈ {0.3, 0.5}` × `lr ∈ {1e-3, 3e-4}`. Hasta 25 épocas con **early stopping**: se guarda la época de mejor macro-F1 en validación. |
| **Fine-tuning** (Hugging Face) | `distilbert-base-uncased` con una cabeza de clasificación. Todos los pesos se actualizan. `max_length=512`, lr 2e-5, batch 16, 3 épocas, `weight_decay=0.01` y fp16. Se elige la mejor época por macro-F1 en validación (`load_best_model_at_end`). |
 
### 3.3 Evaluación
- **Métricas:** macro-F1 (principal), accuracy y precisión/recall/F1 por clase.
- **Incertidumbre:** intervalo de confianza del 95 % del macro-F1 en test mediante **bootstrap** (1.000 remuestreos). Para comparar dos modelos usamos el **bootstrap pareado** de la diferencia de macro-F1 sobre los mismos ejemplos de test: la diferencia se considera significativa solo si su IC 95 % no contiene el 0.
- **Análisis de errores:** proporción de errores entre categorías **hermanas** (mismo padre de nivel 1), comparada con la que cabría esperar si los errores fueran aleatorios, y proporción de errores en los que la clase predicha es **una de las categorías L2 descartadas** del propio proyecto.
 
## 4. Resultados y discusión
 
### 4.1 Comparación de representaciones y modelos
 
![Tabla Comparativa de Resultados](./resultados/tabla_comparativa.png)
 
![Curvas de validación LogReg](./resultados/paso6_plot3_LogReg.png)
![Curvas MLP Word2Vec](./resultados/paso6_plot1_MPL.png)
![Curvas MLP BERT](./resultados/paso6_plot2_MLP_BERT.png)
![Curvas fine-tuning](./resultados/paso7_plot1_FineTuning.png)
 
**¿Qué diferencia es significativa?** El IC 95 % del macro-F1 del mejor modelo tiene una semianchura de **±0,022**. Con unos 4.800 ejemplos de test, una diferencia de macro-F1 menor de ~0,02–0,03 entre dos modelos **no debe interpretarse**. La tabla de bootstrap pareado (`results/diferencias_pareadas.csv`) lo comprueba para cada pareja:

| Comparación | Diferencia Macro-F1 | IC 95 % | Significativa |
| :--- | ---: | :--- | :---: |
| TF-IDF + LogReg − Word2Vec + LogReg | +0,1066 | [0,0879, 0,1266] | Sí |
| TF-IDF + LogReg − BERT congelado + LogReg | +0,1178 | [0,0981, 0,1380] | Sí |
| TF-IDF + LogReg − Word2Vec + MLP | +0,0905 | [0,0697, 0,1115] | Sí |
| TF-IDF + LogReg − BERT congelado + MLP | +0,0841 | [0,0568, 0,1087] | Sí |
| TF-IDF + LogReg − Fine-tuning DistilBERT | +0,0569 | [0,0346, 0,0786] | Sí |

![Tabla Comparación Paso 8](./resultados/paso8_1.png)
 
**Discusión.**
- **TF-IDF + regresión logística es claramente la mejor representación** de las tres que no requieren fine-tuning. Supera a Word2Vec y a BERT congelado en unos 0,08–0,12 puntos de macro-F1, muy por encima del margen de ±0,022. Es coherente con lo esperado: la tarea consiste en distinguir *áreas temáticas*, y el vocabulario técnico concreto de cada área (p. ej. *protein*, *quantum*, *archaeological*) es muy discriminante. Un modelo lineal sobre TF-IDF disperso aprovecha directamente esos términos.
- **Word2Vec y BERT congelado empatan** con LogReg (0,294 frente a 0,283, diferencia dentro de la incertidumbre). Ambos **promedian** el documento en un vector denso, lo que diluye los términos más discriminantes. En BERT, además, el *mean pooling* de un modelo preentrenado para *masked language modelling* no está optimizado para medir similitud temática si no se ajusta a la tarea.
- El **MLP mejora ligeramente a LogReg** sobre las representaciones densas (+0,016 en Word2Vec y +0,035 en BERT). Esas diferencias están en el límite de lo significativo y no las sobreinterpretamos.
- **Fine-tuning:** alcanza el mejor rendimiento de todos los modelos en *accuracy* (0,574 frente a 0,518 de TF-IDF + LogReg), pero queda por debajo en *macro-F1* (0,342 frente a 0,400; diferencia de −0,057, estadísticamente significativa con IC 95 % [0,035, 0,079]). Esta divergencia se explica principalmente por el desbalanceo: mientras LogReg utiliza `class_weight="balanced"` para reforzar las clases minoritarias, el fine-tuning (al igual que el MLP) se entrenó con entropía cruzada sin ponderar durante 3 épocas, priorizando las clases más frecuentes. Además, en una clasificación temática con vocabulario técnico muy específico, la representación dispersa TF-IDF sigue siendo especialmente competitiva.
 
### 4.2 Rendimiento por clase (mejor modelo)
 
En la ejecución con TF-IDF + LogReg, las clases grandes y con vocabulario propio obtienen F1 de 0,55–0,63 (*mathematics*, *biological sciences*, *environmental engineering*, *medical biotechnology*, *philosophy, ethics and religion*). Las clases con muy pocos ejemplos tienen F1 = 0: *agricultural biotechnology* (5 en test), *environmental biotechnology* (4), *media and communications* (6), *other medical sciences* (1) y *veterinary sciences* (3). Con 1–6 ejemplos de test, el F1 de esas clases es extremadamente ruidoso y aun así arrastra el macro-F1 hacia abajo. También son clases «transversales» que solapan con categorías más grandes.
 
### 4.3 Matriz de confusión
 
![Matriz de confusión top 10](./resultados/paso8_plot1.png)

Matriz de confusión completa con las 39 clases normalizada y agrupada por nivel 1, donde los bloques de la diagonal son categorías hermanas. 
![Matriz de confusión completa](./resultados/paso8_plot2.png)
 
Las confusiones más frecuentes tienen sentido temático: *biological sciences* ↔ *basic medicine* / *clinical medicine*, *clinical medicine* ↔ *basic medicine*, *electrical engineering* ↔ *computer and information sciences*, y *chemical sciences* ↔ *physical sciences*.
 
### 4.4 ¿Dónde fallan los modelos? Ambigüedad de la etiqueta frente a fallo real
 
Análisis sobre los 2.314 errores del mejor modelo (de 4.798 ejemplos de test):
 
| Medida | Valor |
|---|---|
| Errores entre categorías **hermanas** (mismo nivel 1) | **33,4 %** |
| Idem si los errores fueran aleatorios | **16,43 %** |
| Errores en los que la clase predicha es **otra categoría L2 del propio proyecto** (descartada al quedarnos con la primera) | **53,2 %** |
| Accuracy si esas predicciones se consideraran acierto | ~77,4 % (frente a 51,8 %) |
 
**Este es el resultado más importante del análisis.** **Más de la mitad de los «errores» no son fallos del modelo:** el modelo predice un área a la que el proyecto *realmente pertenece*, pero que no es la primera de su lista de códigos. Esto cuantifica el **techo** del que habla el enunciado. Una parte sustancial de la diferencia hasta el 100 % se debe a la arbitrariedad de convertir un problema multietiqueta en uno de etiqueta única. Además, un tercio de los errores se producen entre categorías hermanas de la taxonomía, que son confusiones razonables.
 
### 4.5 Granularidad: nivel 1 (6 clases)
 
| Representación | Modelo | Macro-F1 test (L1) | Accuracy test (L1) | Macro-F1 test (L2) |
| :--- | :--- | ---: | ---: | ---: |
| TF-IDF | LogReg (C=5, balanced) | 0,626 | 0,670 | 0,400 |
| Word2Vec | LogReg (C=0.1, None) | 0,579 | 0,653 | 0,294 |
| BERT congelado | LogReg (C=0.1, None) | 0,578 | 0,650 | 0,283 |
 
Al pasar a 6 clases el macro-F1 sube de 0,40 a 0,63 y **TF-IDF sigue en primer lugar**. Word2Vec y BERT congelado vuelven a quedar **empatados** (0,579 frente a 0,578, dentro de la incertidumbre). Su orden relativo se invierte respecto al nivel 2, pero en ningún nivel la diferencia entre ellos es significativa. Por tanto, **el ranking de las representaciones no cambia** de forma significativa con la granularidad. Con clases más gruesas, la ventaja de TF-IDF se reduce (de ~0,11 a ~0,05–0,06), porque las representaciones densas, que captan el «tema general», bastan mejor para distinguir 6 grandes áreas que 39 subáreas.
 
Como control, también se calcula el L1 obtenido al subir en la jerarquía la predicción L2 del mejor modelo (TF-IDF + LogReg): obtiene un **Macro-F1 de 0,637**, ligeramente superior al clasificador entrenado directamente en L1 (0,626), aunque dentro de la incertidumbre de la partición de test.
 
## 5. Extensión: ¿qué aporta el texto frente a los metadatos?
 
Entrenamos tres clasificadores (LogReg con la misma búsqueda de hiperparámetros y las mismas particiones):
1. **Solo metadatos:** duración en días, log del coste total, log de la contribución de la UE, porcentaje financiado por la UE, nº de países participantes (contado a partir de `countryContr`), año de inicio y país coordinador (one-hot). Los valores ausentes se imputan con la mediana de train y se estandariza con un escalador ajustado en train.
2. **Solo texto:** TF-IDF + LogReg (sección 4).
3. **Texto + metadatos:** concatenación de ambas matrices.
 
| Entrada | Macro-F1 test | IC 95 % | Accuracy test |
| :--- | ---: | :--- | ---: |
| Solo metadatos | 0,027 | [0,025, 0,030] | 0,146 |
| Solo texto (TF-IDF) | 0,400 | [0,381, 0,426] | 0,518 |
| Texto + metadatos | 0,391 | [0,373, 0,416] | 0,511 |
 
Los metadatos por sí solos apenas superan el baseline mayoritario (macro-F1 de 0,027 frente a 0,005; *accuracy* de 0,146 frente a 0,108), lo que indica que el coste, la duración, la financiación o el país coordinador contienen muy poca información sobre el área científica del proyecto. Al combinarlos con TF-IDF el rendimiento no mejora respecto a usar solo el resumen: la diferencia pareada es de **−0,0084** (IC 95 % `[−0,0225, +0,0060]`), no significativa al contener el cero. En consecuencia, prácticamente toda la capacidad predictiva procede del contenido textual del resumen.

![Resultados Extensión](./resultados/paso10_extension.png)
 
## 6. Conclusiones y limitaciones
 
**Conclusiones**
- Todos los modelos superan con claridad el baseline (macro-F1 0,005). El mejor modelo en macro-F1, **TF-IDF + regresión logística**, alcanza un **macro-F1 de 0,40 (IC 95 % [0,38, 0,43])** a nivel 2 y de **0,63** a nivel 1.
- Para esta tarea temática, **una representación dispersa de términos con un modelo lineal supera a los embeddings densos promediados**, tanto Word2Vec como BERT congelado, de forma significativa.
- **Más de la mitad de los errores corresponden a otra categoría real del proyecto**, así que el rendimiento está limitado sobre todo por la ambigüedad de la etiqueta y no tanto por el modelo.
- El fine-tuning de `distilbert-base-uncased` consigue la mayor *accuracy* global (0,574 frente a 0,518), pero queda por debajo de TF-IDF + LogReg en macro-F1 (0,342 frente a 0,400), reflejando el impacto de entrenar sin ponderación de clases frente a `class_weight="balanced"` en un problema muy desbalanceado.
- La extensión confirma que los metadatos administrativos y económicos aportan señal mínima por sí solos (macro-F1 de 0,027) y no mejoran significativamente al modelo basado únicamente en texto (−0,0084, IC 95 % `[−0,0225, +0,0060]`).

**Limitaciones**
- Las etiquetas se generaron en parte a partir del propio texto mediante PLN automático, y al reducir el problema a etiqueta única se elige arbitrariamente la primera categoría.
- Las clases con muy pocos ejemplos (1–6 en test) tienen un F1 muy ruidoso que influye mucho en el macro-F1.
- Usamos una única partición train/val/test (sin validación cruzada) por coste computacional. La incertidumbre se cuantifica con bootstrap sobre test, pero no recoge la variabilidad debida a la partición ni a la semilla.
- La búsqueda de hiperparámetros es una rejilla pequeña, y el fine-tuning usa hiperparámetros estándar sin búsqueda.
- Hay 25 resúmenes duplicados en el dataset que podrían caer en particiones distintas (efecto despreciable).
- Retención del 90,40 % frente al 90,31 % de referencia: la diferencia (~30 proyectos) puede deberse a un criterio de filtrado ligeramente distinto.
 
## 7. Reproducibilidad y estructura del repositorio
 
```
├── README.md                    ← este informe
├── ProyectoFinalDatos.ipynb     ← todo el código (EDA, representaciones, modelos, evaluación, extensión)
├── requirements.txt
└── resultados/                  ← figuras y tablas generadas por el notebook
```
 
**Cómo ejecutar**
1. Copiad `projects.xlsx` y `SciVocCodes.xlsx` en `data/`. En Colab basta con subirlos a la raíz; el notebook los pide si no los encuentra.
2. Abrid `ProyectoFinalDatos.ipynb` en **Google Colab con GPU** (Entorno de ejecución → Cambiar tipo → GPU T4) y ejecutad todas las celdas. La primera celda instala las dependencias y el modelo de spaCy.
3. Las figuras se guardan en `figures/` y las tablas en `results/`.
 
En local: `pip install -r requirements.txt && python -m spacy download en_core_web_sm`. 
 
Semilla fija (`SEED=42`) para Python, NumPy, PyTorch, la partición, Word2Vec, el MLP y el `Trainer`.
 
## 8. Reconocimiento de autoría

- **Datos y planteamiento:** conjunto de datos CORDIS H2020 (`projects.xlsx`) y taxonomía EuroSciVoc (`SciVocCodes.xlsx`) proporcionados en la asignatura *Tratamiento de Datos* (UC3M).
- **Librerías y modelos preentrenados:** implementación desarrollada por el equipo apoyándose en `scikit-learn`, `PyTorch`, `spaCy` (`en_core_web_sm`), `Gensim` y `Hugging Face Transformers` (`bert-base-uncased` y `distilbert-base-uncased`).
- **Otras fuentes / herramientas:** se ha utilizado IA de forma puntual como apoyo en la depuración de código y en la revisión de estilo y formato del informe; todo el diseño metodológico, la ejecución de los experimentos y la interpretación de los resultados han sido realizados y validados por el equipo.
