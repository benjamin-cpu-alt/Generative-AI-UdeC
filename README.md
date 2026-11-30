# Real Estate AI Matcher (Generative AI - 580694)

**Miembros del Equipo:** BenjamÃ­n GrandÃ³n V, Carla Maureira V.  
**Curso:** Generative Artificial Intelligence  
**Profesor:** Carlos Navarrete, PhD  

## La Tarea
Matching AutomÃ¡tico Comprador-Propiedad con OptimizaciÃ³n de Restricciones Cruzadas.  
El sistema es un motor de validaciÃ³n que lee descripciones de propiedades no estructuradas y las evalÃºa frente a reglas estrictas del comprador. Esto incluye resolver operaciones matemÃ¡ticas dinÃ¡micas (conversiones de UF a CLP, cÃ¡lculos de ROI) y restricciones espaciales o lÃ³gicas. *(El prompt base y los datos de prueba se encuentran en la carpeta `/data`)*.

## Modelo comprometido (Entregable 2)

**`phi4-mini:latest`** â€” Phi-4-mini-instruct, 3.8B, Ollama digest `78fad5d182a7`, cuantizaciÃ³n
Q4_K_M (2,5 GB). Es el mÃ¡s pequeÃ±o de los tres candidatos de la E1.

**DesviaciÃ³n declarada respecto a la E1:** el PDF de la E1 marcÃ³ a DeepSeek-R1-Distill-Qwen
(7B) como candidato *[Principal]*, por su razonamiento paso a paso. La E2 se compromete con
Phi-4-mini, el candidato que la E1 propuso para probar si un modelo compacto resuelve la
tarea cuando se la divide en pasos. El cambio se justifica con la mediciÃ³n de abajo: con
prompting directo DeepSeek tampoco acierta ningÃºn caso, y su razonamiento en `<think>` cuesta
~20Ã— mÃ¡s tiempo por caso y trunca 22 de 51 respuestas.

Los tres candidatos se corrieron con el mismo prompt directo sobre los 51 casos held-out y los
tres dan **0/51**: los parÃ¡metros extra no compran correcciÃ³n en esta tarea.

| Candidato E1 | Params | e1_strict | DecisiÃ³n |
|---|---|---|---|
| **Phi-4-mini** | **3.8B** | **0/51** | **Elegido**: mismo resultado que los grandes, con el menor costo y la menor huella. La E1 le asignÃ³ el rol de "resolver la tarea si se le guÃ­a dividiendo el problema en pasos simples": la E2 ejecuta esa hipÃ³tesis. |
| Granite 4.1 | 8.0B | 0/51 | Propuesto por su formato JSON estricto (BFCL), tiene **mÃ¡s** fallos de esquema que Phi (8 vs 5) y la peor tasa de aprobaciÃ³n indebida por presupuesto (51 %). |
| DeepSeek-R1-Distill-Qwen | 7.0B | 0/51 | Era el *[Principal]* de la E1. Razona mejor (14 % de aprobaciÃ³n indebida por presupuesto vs 33 %) pero no acierta un solo caso: 26 fallos de esquema, 22 de ellos respuestas truncadas (el `<think>` agota el presupuesto de 8.192 tokens antes del JSON), a ~4.996 tokens y ~323 s por caso. Inviable en la RTX 3050. |

Detalle y tablas completas en [`docs/comparacion_modelos.md`](docs/comparacion_modelos.md).

## Estado del Trabajo (Entregable 1)
* Pruebas empÃ­ricas de lÃ­nea base (*zero-shot*) completadas.
* Ejecutado 100% de forma local (Edge AI) en un entorno hÃ­brido: Workstation Windows (NVIDIA RTX 3050 6GB) y Apple Silicon (MacBook Air M4), utilizando Ollama con cuantizaciÃ³n a 4-bits.
* Los registros de evidencia empÃ­rica estÃ¡n disponibles en la carpeta `/experiments`, demostrando que los modelos de 3B a 8B fallan catastrÃ³ficamente en tareas matemÃ¡ticas y de retenciÃ³n lÃ³gica si no estÃ¡n apoyados por descomposiciÃ³n y herramientas deterministas.

## Entregable 4: fine-tuning del Lector

La E4 ajusta con LoRA el modelo de **un** agente del sistema de la E3, el **Lector**, sobre el
mismo phi4-mini. El Verificador y el Decisor siguen con el modelo base, y prompts, herramientas,
orquestador y juez no cambian. Todo el detalle (elecciÃ³n del agente con evidencia de las trazas,
datos, entrenamiento, resultados, caso de fallo) estÃ¡ en
[`docs/e4_finetuning.md`](docs/e4_finetuning.md); el informe de una pÃ¡gina, en
[`docs/informe_e4/informe_e4.tex`](docs/informe_e4/informe_e4.tex).

- **Pesos publicados:** <https://huggingface.co/pruebagenai/phi4-mini-lector-lora> (adaptador GGUF
  para Ollama y el mismo adaptador en formato MLX). `ft/lector/SHA256SUMS` fija los archivos con
  los que se obtuvieron los resultados. CÃ³mo publicarlos: [`docs/publicar_hf.md`](docs/publicar_hf.md).
- **Datos:** [`data/ft_lector/`](data/ft_lector/README.md), 1.146 pares entrada â†’ salida,
  regenerables con `scripts/ft/build_lector_data.py`.
- **Entrenamiento:** [`scripts/ft/`](scripts/ft) (`lector_lora.yaml`, `train_lector.py`);
  registro, curvas y hardware en [`ft/lector/`](ft/lector).
- **Prompts:** uno por agente en `prompts/<agente>/<versiÃ³n>.md`. La E4 usa los mismos de la E3
  (Lector `v1`, Verificador `v1`, Decisor `v2`); el control usa `prompts/lector/v2_fewshot.md`.
- **Trazas:** `results/agents_ft_<set>/` (E4) y `results/agents_ctrl_<set>/` (control).

**CÃ³mo se llaman los agentes y en quÃ© se diferencian de las herramientas.** Un agente es una
llamada al modelo con su prompt, y su salida es una acciÃ³n de un `enum` que decide a quiÃ©n va el
trabajo. Una herramienta es una funciÃ³n de Python, sin modelo: calcula o valida y devuelve su
resultado, nunca elige el paso siguiente. El orquestador es un bucle de Python que entrega cada
mensaje y cuenta las vueltas de los tres bucles (relectura, reintento, consulta). ExplicaciÃ³n con
pseudocÃ³digo en [`docs/e4_finetuning.md` Â§2](docs/e4_finetuning.md#2-cÃ³mo-se-llaman-los-agentes-entre-sÃ­-y-en-quÃ©-se-diferencian-de-las-herramientas);
`python3 -m agents.show <traza> --roles` lo muestra sobre cualquier traza.

**Resultado principal** (`hard_test`, 30 casos, 240 avisos, corrido una sola vez):

| Sistema | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|
| E3 Â· agentes (Lector base) | **23/30** | 5/30 | 214/240 | **6/127** | 20/113 |
| **E4 Â· Lector con LoRA** | 22/30 | **16/30** | **225/240** | 8/127 | **7/113** |
| Control Â· Lector base + 8 few-shot | **23/30** | 11/30 | 221/240 | 7/127 | 12/113 |

Los errores de lectura que nacen en el Lector bajan de 162 (E3) a 22 (control: 26); las llamadas
al Verificador, de 315 a 134. El control recupera buena parte de la mejora; los pesos le ganan
por 5 casos exactos y 5 rechazos falsos con la mitad de tokens. A cambio aparecen 2 aprobaciones
indebidas nuevas: es el caso de fallo (HT-0906).

**RegresiÃ³n** en los sets donde la E3 ya andaba bien (`full_correct`): `test` 50 â†’ **51/51** y
`ood` 10 â†’ **11/12**, sin aprobaciones indebidas; en los 20 casos de avisos reales (`real_e3`)
20 â†’ **19/20**, por una aprobaciÃ³n indebida (REAL-38) que tambiÃ©n comete el control. AhÃ­ el Lector
ajustado lee mejor, y lo que falla es el Verificador base con la herramienta `comprobar`: es el
segundo caso de fallo de [`docs/e4_finetuning.md` Â§7](docs/e4_finetuning.md).

### Reproducir lo que muestra el video de la E4

El video corre el Lector base y el ajustado sobre el mismo aviso real, despuÃ©s el sistema completo
en vivo con el Lector ajustado (con cada mensaje entre agentes y herramientas en pantalla), y por
Ãºltimo el caso de fallo. `bash docs/demo_video_e4.sh` corre esas escenas, una por cada Enter
(`--grabado` las muestra desde las trazas guardadas, sin Ollama).

1. **Instalar** (Python â‰¥ 3.9) y comprobar sin modelo:

   ```bash
   pip install -r requirements.txt
   python3 -m pytest tests -q            # sin Ollama ni red
   export PYTHONPATH=src
   ```

2. **Montar el Lector ajustado en Ollama.** El adaptador se descarga de Hugging Face y se monta
   sobre el mismo `phi4-mini:latest` que usan los otros dos agentes:

   ```bash
   ollama pull phi4-mini:latest       # digest 78fad5d182a7, Q4_K_M, 2,5 GB
   pip install huggingface_hub
   huggingface-cli download pruebagenai/phi4-mini-lector-lora lector-lora-f16.gguf --local-dir ft/lector
   shasum -a 256 -c ft/lector/SHA256SUMS --ignore-missing   # el adaptador es el de los resultados
   ollama create phi4-mini-lector-ft -f ft/lector/Modelfile
   ```

3. **Base contra ajustado sobre el mismo aviso real** (`real_e3`, avisos de portales). Los dos
   reciben exactamente el mismo mensaje; se ve quÃ© copia cada uno, quÃ© lee la herramienta `anclar`
   y quÃ© campos tendrÃ­a que revisar el Verificador:

   ```bash
   python3 -m agents.comparar --split real_e3 --caso real_b1_006 --aviso REAL-18
   ```

4. **El sistema completo en vivo con el Lector ajustado**, marcando AGENTE / HERRAMIENTA y cada
   vuelta de bucle (~1â€“2 min en un M4 enchufado):

   ```bash
   python3 -m agents.run --split real_e3 --only real_b1_006 --run demo_e4 --force --vivo --roles \
       --modelo-lector phi4-mini-lector-ft
   ```

   Sin Ollama, la traza de la corrida final:
   `python3 -m agents.show results/agents_ft_real_e3/real_b1_006.trace.jsonl --roles --pausa 1.5`.

5. **Caso de fallo** (HT-0906, aprobaciÃ³n indebida por estacionamiento), sin Ollama:

   ```bash
   python3 -m agents.show results/agents_ft_hard_test/ht_09.trace.jsonl --aviso HT-0906 --roles
   ```

6. **Tablas** del video y del PDF, desde `results/` (no llama al modelo):

   ```bash
   bash scripts/run_e4.sh tablas
   ```

Rehacer todo: `bash scripts/run_e4.sh datos` (datos y prompt del control), `entrenar` (LoRA con
`mlx-lm` en Apple Silicon, ~3,5 h en un M4 de 16 GB; requiere `pip install -r
scripts/ft/requirements.txt` en un entorno `.venv-ft`), `modelo` (GGUF + `ollama create`) y
`todo` (todas las corridas y tablas).

## Entregable 3: un benchmark que no se sature

La E2 cerrÃ³ con 51/51 en test (etiqueta `e2-final`). Antes de construir los agentes de la E3
se endureciÃ³ el benchmark, por dos razones medidas:

1. **El criterio de la E1 se satura solo.** `e1_strict` castiga aprobar de mÃ¡s, pero no
   rechazar de mÃ¡s: **rechazar todo** obtiene 51/51 en test, 12/12 en OOD y 4/4 en real
   (`results/ref_reject_all*`). Desde la E3, `e1_strict` se reporta siempre junto a
   `full_correct`, las tasas de aprobaciÃ³n indebida y de rechazo falso por propiedad, e
   intervalos de Wilson (`python3 -m matcher.metrics`).
2. **Las plantillas.** `test/` sale del generador. OOD ya mostrÃ³ la caÃ­da (9/12 ciego).

| Set | Casos Ã— avisos | Aprobadas esperadas | Uso en la E3 |
|---|---|---|---|
| `hard_dev/` | 10 Ã— 7 | 44 % | ajuste |
| **`hard_test/`** | 30 Ã— 8 | 47 % | **evaluaciÃ³n principal**, congelado (`MANIFEST.sha256`) |
| `test/` | 51 Ã— ~7 | 30 % | regresiÃ³n (continuidad con E1 y E2) |
| `ood/` | 12 Ã— ~6 | 27 % | pasa a ser dev: ya se usÃ³ para diagnosticar g3 |
| `real_e3/` | 20 Ã— 4 (2 compradores) | 6 % (5/80) | evaluaciÃ³n sobre texto real, doble anotaciÃ³n humana |

Los avisos hard estÃ¡n escritos a mano y cubren 16 fenÃ³menos con cuotas mÃ­nimas: jerga
("620 lucas", "3 palos"), cifras en palabras, varios montos en un aviso, arriendo en UF,
notaciones de dormitorios, mascotas condicionadas, distancias en km, cuadras o minutos,
casi-cumplimientos, distractores, correcciones dentro del aviso, comprador sin mascota o sin
auto, y otros. El protocolo se escribiÃ³ antes que los casos
([`data/cases/hard_test/README.md`](data/cases/hard_test/README.md)), y `scripts/build_hard.py`
verifica cada anotaciÃ³n contra `rules.py`. El segundo comprador y el segundo sorteo de
avisos reales quedaron preregistrados antes de descargar nada
([`data/cases/real/PREREGISTRO_E3.md`](data/cases/real/PREREGISTRO_E3.md)).

```bash
python3 scripts/build_hard.py --check                    # anotaciÃ³n == rules.py, cuotas, congelamiento
cd src && python3 -m matcher.metrics --cases ../data/cases/hard_dev \
    --runs ref_reject_all_hard_dev baseline_phi4_hard_dev tools_phi4_v5_hard_dev_g3
```

**Control de dificultad sobre `hard_dev`** (16-oct-2026, M4). Es la mediciÃ³n que justifica
el set: la soluciÃ³n de la E2 ya no satura.

| Run | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|
| Rechazar todo (piso) | 10/10 | 0/10 | 39/70 | 0/39 | 31/31 |
| Baseline phi4-mini | 0/10 | 0/10 | 38/70 | 5/39 | 27/31 |
| SoluciÃ³n E2 (v5 + g3) | **4/10** | **0/10** | 52/70 | 4/39 | 14/31 |

Mecanismo de los fallos de la E2 en dev: las 4 aprobaciones indebidas son de mascotas
("consultar reglamento", "segÃºn reglamento", "hasta cinco kilos": un lÃ­mite en palabras queda
`null` y se lee como "sin lÃ­mite"). Los 2 errores aritmÃ©ticos son arriendos en UF tratados
como pesos (ROI 0). El resto son rechazos falsos (jerga, cifras en palabras, notaciones de
dormitorios). Son los objetivos de los agentes de la E3, y `hard_test` mide si esas mejoras
generalizan.

### Sistema multiagente (`src/agents`)

Tres agentes con el mismo phi4-mini, prompts versionados fuera del cÃ³digo en
`prompts/<agente>/<versiÃ³n>.md` (corrida final: Lector `v1`, Verificador `v1`, Decisor `v2`), y
diseÃ±o, tÃ©cnicas y ablaciones en [`docs/e3_agentes.md`](docs/e3_agentes.md). Para reproducir el
video, ver [Reproducir lo que muestra el video de la E3](#reproducir-lo-que-muestra-el-video-de-la-e3).

- **Lector:** el extractor de la E2 sin cambios. Copia el fragmento de cada tema. Cuando el
  Verificador le devuelve campos, decide por campo entre revisar su salida (fragmento nuevo) o
  responder `null` (Â«el aviso no lo diceÂ»).
- **Verificador:** revisa solo los campos que la herramienta marca como dudosos. Confirma,
  corrige con evidencia literal (la herramienta `comprobar` la valida), pide releer al Lector
  o declara el dato no verificable.
- **Decisor:** ve el resultado de la herramienta `evaluar` y decide si cierra o le consulta un
  dato al Verificador.

Cada mensaje entre agentes y herramientas queda en `results/<run>/<caso>.trace.jsonl`.

| Set de desarrollo | Run | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|---|
| `hard_dev` | SoluciÃ³n E2 (v5 + g3) | 4/10 | 0/10 | 52/70 | 4/39 | 14/31 |
| `hard_dev` | **Agentes v1** | **10/10** | **8/10** | **69/70** | **0/39** | **1/31** |
| `ood` | SoluciÃ³n E2 (v5 + g3) | 11/12 | 7/12 | 67/70 | 0/51 | 3/19 |
| `ood` | **Agentes v1** | **12/12** | **10/12** | **68/70** | **0/51** | **2/19** |
| `train` (20 primeros) | **Agentes v1** | 20/20 | 20/20 | 140/140 | 0/101 | 0/39 |

Estas cifras son de **ajuste**: los agentes se iteraron mirando `hard_dev`, asÃ­ que no prueban
nada por sÃ­ solas. `train` y `ood` sirvieron de control de regresiÃ³n, y ahÃ­ se encontraron dos
reglas ajustadas a `hard_dev` que rompÃ­an avisos del generador (Â«previa autorizaciÃ³n de la
administraciÃ³nÂ» leÃ­do como si remitiera a un reglamento; Â«Santiago CentroÂ» â‰  Â«SantiagoÂ» en el
ranking). Se corrigieron antes de cualquier corrida de evaluaciÃ³n. La evaluaciÃ³n es `hard_test` (despuÃ©s de la revisiÃ³n humana), mÃ¡s `test`,
`ood` y `real_e3`.

> **ConvenciÃ³n E3 (29-oct).** En la revisiÃ³n humana de `hard_test` el equipo cambiÃ³ dos reglas
> para todos los sets: un aviso sin polÃ­tica de mascotas no se descarta (va al final del orden) y
> un estudio o loft cuenta como 1 dormitorio (`data/cases/hard_test/REVIEW.md`). El juez, la E2,
> el baseline y el Decisor (`prompts/decisor/v2.md`) se actualizaron, y todo se corre de nuevo con
> `bash scripts/run_e3.sh todo` (`baseline_e3_*`, `e2_e3_*`, `agents_v2_*`). El Verificador
> (`prompts/verificador/v1.md`) no cambia: anota el hecho (Â«EstudioÂ» = 0 dormitorios separados,
> como el `truth` de los casos) y la regla Â«cuenta como 1Â» la aplican `evaluar` y `rules.py`.

**EvaluaciÃ³n final (convenciÃ³n E3, agentes v2, 29-oct-2026, M4).** `hard_test` se corriÃ³ una
sola vez, despuÃ©s de la revisiÃ³n humana. Entre corchetes, IC de Wilson al 95 %.

| Set | Run | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|---|
| `hard_test` | Rechazar todo (piso) | 30/30 | 0/30 | 127/240 | 0/127 | 113/113 |
| `hard_test` | Baseline (prompt directo) | 1/30 | 0/30 | 118/240 | 38/127 | 84/113 |
| `hard_test` | SoluciÃ³n E2 (v5 + g3) | 11/30 | 1/30 | 193/240 | 0/127 | 47/113 [33â€“51 %] |
| `hard_test` | **Agentes v2** | **23/30** | **5/30** | **214/240** | 6/127 [2â€“10 %] | **20/113** [12â€“26 %] |
| `real_e3` | Rechazar todo (piso) | 20/20 | 15/20 | 75/80 | 0/75 | 5/5 |
| `real_e3` | Baseline (prompt directo) | 0/20 | 0/20 | 59/80 | 17/75 | 4/5 |
| `real_e3` | SoluciÃ³n E2 (v5 + g3) | 20/20 | 18/20 | 78/80 | 0/75 | 2/5 |
| `real_e3` | **Agentes v2** | **20/20** | **20/20** | **80/80** | **0/75** | **0/5** |
| `test` | Rechazar todo (piso) | 51/51 | 3/51 | 227/352 | 0/227 | 125/125 |
| `test` | Baseline (prompt directo) | 0/51 | 0/51 | 199/352 | 61/227 | 92/125 |
| `test` | SoluciÃ³n E2 (v5 + g3) | 51/51 | 47/51 | 351/352 | 0/227 | 1/125 |
| `test` | **Agentes v2** | **51/51** | **50/51** | **351/352** | **0/227** | **1/125** |
| `ood` (dev) | Rechazar todo (piso) | 12/12 | 0/12 | 49/70 | 0/49 | 21/21 |
| `ood` (dev) | Baseline (prompt directo) | 0/12 | 0/12 | 40/70 | 16/49 | 14/21 |
| `ood` (dev) | SoluciÃ³n E2 (v5 + g3) | 11/12 | 7/12 | 67/70 | 0/49 | 3/21 |
| `ood` (dev) | **Agentes v2** | **12/12** | **10/12** | **68/70** | **0/49** | **2/21** |
| `hard_dev` (dev) | SoluciÃ³n E2 (v5 + g3) | 4/10 | 0/10 | 55/70 | 1/36 | 14/34 |
| `hard_dev` (dev) | **Agentes v2** | **10/10** | **8/10** | **69/70** | **0/36** | **1/34** |

**Ablaciones en `hard_test`** (`agents_v2_sin_<tÃ©cnica>_hard_test`, una tÃ©cnica quitada a la vez):

| ConfiguraciÃ³n | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|
| **Agentes v2 (full)** | 23/30 | 5/30 | 214/240 | 6/127 | 20/113 |
| âˆ’ esquema (salida libre) | 25/30 | 1/30 | 182/240 | 0/127 | 58/113 |
| âˆ’ literal (evidencia sin validar) | 17/30 | 7/30 | 212/240 | 13/127 | 15/113 |
| âˆ’ refinar (sin relectura ni consulta) | 23/30 | 5/30 | 214/240 | 6/127 | 20/113 |
| âˆ’ releer (solo sin relectura; post-hoc) | 23/30 | 5/30 | 214/240 | 6/127 | 20/113 |
| âˆ’ consultar (solo sin consulta; post-hoc) | 23/30 | 5/30 | 214/240 | 6/127 | 20/113 |
| âˆ’ retro (sin reintento tras `comprobar`) | 26/30 | 5/30 | 211/240 | 2/127 | 27/113 |
| âˆ’ herramientas_A3 (Decisor escribe el JSON) | 0/30 | 0/30 | 123/240 | 13/127 | 104/113 |

- **âˆ’ herramientas_A3:** 25/30 JSON invÃ¡lidos. El Decisor inventa ids (Â«HT-0109Â» en un caso de 8
  avisos), repite ids en ambas listas y se inventa restricciones (Â«distancia_busÂ», Â«budgetÂ»).
- **âˆ’ literal:** sin la validaciÃ³n de la evidencia, las aprobaciones indebidas se duplican
  (13 vs 6) y `e1_strict` cae de 23 a 17. `full_correct` sube de 5 a 7 porque `comprobar` tambiÃ©n
  rechaza correcciones buenas, y `full_correct` es todo o nada por caso. Sin la validaciÃ³n se
  arreglan 4 casos: Â«Perros sin lÃ­mite de tamaÃ±oÂ» y Â«Mascotas sin lÃ­mite de pesoÂ» no cuentan como
  permiso explÃ­cito (ht_04, ht_10), la evidencia mal copiada Â«UF 3.850.000Â» (ht_07) y un precio
  inverosÃ­mil rechazado que deja el precio equivocado de `anclar` (ht_11). Se rompen 2 que estaban
  bien: Â«20 minutos caminandoÂ» y Â«15 minutos del metro en busÂ» se aceptan como 20 m y 15 m (ht_12,
  ht_30). El criterio de la tarea castiga aprobar de mÃ¡s, asÃ­ que la tÃ©cnica se mantiene.
- **âˆ’ esquema:** el Verificador copia el formato de la tabla en vez de escribir JSON, a veces en
  un bucle hasta agotar los tokens, y no corrige nada. El sistema rechaza mÃ¡s y por eso
  `e1_strict` *sube*: es la saturaciÃ³n del criterio E1.
- **âˆ’ retro:** menos aprobaciones indebidas, pero mÃ¡s rechazos falsos. El reintento recupera
  datos y tambiÃ©n mete errores.
- **âˆ’ refinar:** ningÃºn veredicto cambia. Quita una tÃ©cnica (self-refine) que actÃºa en dos bucles,
  y las trazas de la corrida full separan el aporte de cada uno. Las 5 relecturas del Lector no
  cambian ningÃºn estado: lo que `evaluar` entrega al Decisor es idÃ©ntico con y sin refinar en los
  30 casos, y la primera propuesta del Decisor tambiÃ©n. El Decisor consulta en 24 casos (41
  consultas). 38 consultas no cambian nada y 3 recuperan un dato (`no_verificable` â†’ `cumple`:
  HT-0903, HT-1008, HT-2106), pero esos avisos fallan otra restricciÃ³n. Solo cambia su lista
  `failed_constraints`, que el juez no compara.
- **âˆ’ releer y âˆ’ consultar** (post-hoc: corridas el 30-oct tras la revisiÃ³n, con `--sin releer` y
  `--sin consultar`): confirman la lectura de las trazas. Las dos dan las mismas cifras que el
  sistema completo. Sin relectura las 30 respuestas son idÃ©nticas a las del sistema completo (603 llamadas
  en vez de 614). Sin consulta cambian solo 3 respuestas (ht_09, ht_10, ht_21), y solo en
  `failed_constraints`: falta la restricciÃ³n que la consulta habrÃ­a resuelto (533 llamadas). El
  costo de refinar (92 llamadas) es casi todo de la consulta, que no cambia veredictos.

El caso ht_16 de `âˆ’ esquema` se repitiÃ³ porque una suspensiÃ³n del Mac produjo un HTTP 500 de
Ollama. Desde entonces `agents/llm.py` reintenta los errores de conexiÃ³n.

DÃ³nde fallan los agentes en `hard_test` (todo en las herramientas de Python, no en los agentes):

- **5 aprobaciones indebidas por estacionamiento** (Â«uso comÃºn (no asignado)Â», Â«en la vÃ­a
  pÃºblicaÂ», Â«opciÃ³n de comprarÂ», Â«ya fue vendidoÂ», Â«+ estacionamiento $8.000.000Â»). `anclar` los
  lee como propio o asignado sin marcar duda, asÃ­ que el Verificador no los revisa. La E2 rechazaba
  esos 5 avisos, pero por dormitorios: no leÃ­a Â«2D.Â» ni Â«3D.Â». Los agentes arreglan esa lectura
  y queda expuesto el error de estacionamiento (`results/agents_v2_hard_test/ht_27.trace.jsonl`,
  HT-2708).
- **7 rechazos falsos por mascotas.** `comprobar` no acepta Â«perros OKÂ», Â«gatos OKÂ» ni Â«gatos y
  perros sin restricciÃ³nÂ» como permiso explÃ­cito. La duda queda sin resolver y no aprueba.

No se corrigieron: `hard_test` se corre una sola vez.

EvaluaciÃ³n con la convenciÃ³n anterior (agentes v1, historial):

| Set | Run | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|---|
| `real_e3` | Rechazar todo (piso) | 20/20 | 17/20 | 77/80 | 0/77 | 3/3 |
| `real_e3` | Baseline (prompt directo) | 0/20 | 0/20 | 59/80 | 18/77 | 3/3 |
| `real_e3` | SoluciÃ³n E2 (v5 + g3) | 20/20 | 19/20 | 79/80 | 0/77 | 1/3 |
| `real_e3` | **Agentes v1** | **20/20** | **20/20** | **80/80** | **0/77** | **0/3** |
| `test` | SoluciÃ³n E2 (v5 + g3) | 51/51 | 51/51 | 352/352 | 0/246 | 0/106 |
| `test` | **Agentes v1** | **51/51** | **51/51** | **352/352** | **0/246** | **0/106** |

`real_e3` son avisos reales con doble anotaciÃ³n humana, pero solo 3 de 80 deben aprobarse: el
piso llega a 17/20, asÃ­ que confirma que no hay regresiÃ³n y discrimina poco. La Ãºnica diferencia
con la E2 es REAL-23 (`real_b2_005`): el Verificador recupera Â«Precio: UF 2.490.Â», que el Lector
no habÃ­a copiado. En `test`, un JSON truncado del Decisor (`test_0016`) se cerrÃ³ por defecto con
el resultado de `evaluar`, y el caso saliÃ³ correcto igual. El costo es ~80 s por caso (E2: ~30 s).

```bash
export PYTHONPATH=src
python3 -m agents.run --split hard_dev --run agents_v2_hard_dev     # ~70 s por caso en un M4 (dev)
python3 -m agents.show results/agents_v2_hard_dev/hd_04.trace.jsonl # la conversaciÃ³n entre agentes
bash scripts/run_e3.sh todo     # evaluaciÃ³n final + ablaciones (hard_test se corre una sola vez)
bash scripts/run_e3.sh refinar  # âˆ’refinar separado en âˆ’releer y âˆ’consultar (post-hoc)
bash scripts/run_e3.sh tablas   # solo las tablas, desde results/ (no llama al modelo)
python3 -m pytest tests/test_agents.py -q                           # sin Ollama
```

### Reproducir lo que muestra el video de la E3

El video es una sola toma, sin cortes: corre en vivo un caso de avisos reales con `--vivo`, que
imprime cada mensaje entre agentes apenas se produce, y despuÃ©s muestra tres trazas de la corrida
final (`agents_v2_*`). `bash docs/demo_video.sh` corre esas cuatro escenas, una por cada Enter. Las trazas estÃ¡n versionadas, asÃ­ que los pasos
2 a 4 no necesitan Ollama ni GPU. Desde la raÃ­z del repositorio:

```bash
pip install -r requirements.txt       # Python â‰¥ 3.9
python3 -m pytest tests -q            # 354 tests, sin Ollama ni red
export PYTHONPATH=src                 # en Windows (PowerShell): $env:PYTHONPATH="src"
```

1. **En vivo** (`real_e3/`, avisos de portales con doble anotaciÃ³n humana; llama al modelo: ~70 s
   en la M4 enchufada, ~220 s a baterÃ­a). Temperatura 0 y semilla fija: en la M4 salen los mismos
   mensajes y el mismo JSON que en la traza versionada (verificado el 31-oct); en otro hardware
   puede variar algÃºn mensaje.

   ```bash
   ollama pull phi4-mini:latest       # digest 78fad5d182a7, Q4_K_M, 2,5 GB
   python3 -m agents.run --split real_e3 --only real_b2_004 --run demo_video --force --vivo   # Lector â†’ anclar â†’ Verificador â†’ comprobar â†’ Decisor â†’ JSON
   ```

   Sin Ollama, la misma traza de la corrida final:
   `python3 -m agents.show results/agents_v2_real_e3/real_b2_004.trace.jsonl --pausa 1.8`.

2. **Otros avisos reales:**

   ```bash
   python3 -m agents.show results/agents_v2_real_e3/real_b2_005.trace.jsonl --aviso REAL-23 --pasos 12-14,28   # el aviso que la E2 rechazaba: el Verificador recupera Â«Precio: UF 2.490.Â»
   python3 -m agents.show results/agents_v2_real_e3/real_b1_004.trace.jsonl --aviso REAL-08 --pasos 28-31,35   # convenciÃ³n E3: sin polÃ­tica de mascotas, va al final
   ```

3. **Caso de fallo** (HT-2708, aprobaciÃ³n indebida por estacionamiento):

   ```bash
   python3 -m agents.show results/agents_v2_hard_test/ht_27.trace.jsonl --aviso HT-2708 --pasos 30-31,36-37
   ```

4. **Tablas** del final del video y del PDF, desde `results/` (no llama al modelo):

   ```bash
   bash scripts/run_e3.sh tablas
   ```

## Entregable 2

### Estructura

```
src/matcher/
â”‚  # infraestructura compartida por baseline y soluciÃ³n (no cambia entre ambos)
â”œâ”€â”€ schema.py        # dataclasses del caso (hard + soft constraints, propiedades con `text` + `truth`)
â”œâ”€â”€ rules.py         # las 5 hard constraints + ROI + ranking -> salida esperada (solo la ve el juez)
â”œâ”€â”€ verifier.py      # juez 0/1: parseo estricto + comparaciÃ³n, con motivo del fallo
â”œâ”€â”€ prompt.py        # el prompt del baseline (y del modo cot)
â”œâ”€â”€ generate.py      # generador de casos sintÃ©ticos auto-verificados
â”œâ”€â”€ run_model.py     # baseline: corre un modelo de Ollama sobre un split
â”œâ”€â”€ evaluate.py      # tabla comparativa entre runs
â”‚  # la soluciÃ³n de la E2 (descomposiciÃ³n + herramientas)
â”œâ”€â”€ extract.py       # paso 1: el modelo copia spans de UNA propiedad (JSON Schema); prompts v1..v5
â”œâ”€â”€ grounding.py     # ancla los spans al aviso y los parsea (v5): el cÃ³digo interpreta, no el modelo
â”œâ”€â”€ normalize.py     # UF->CLP, ROI, distancias: la aritmÃ©tica que el LLM ya no hace
â”œâ”€â”€ constraints.py   # paso 2: las 5 hard constraints sobre los hechos extraÃ­dos + JSON final
â”œâ”€â”€ pipeline.py      # las 4 estrategias: baseline | cot | decomp_llm | tools
â”œâ”€â”€ run_pipeline.py  # corre una estrategia sobre un split (mismo layout que run_model.py)
â”œâ”€â”€ reground.py      # re-decide un run existente con el grounding actual, sin llamar al modelo
â”œâ”€â”€ extract_report.py# exactitud de la extracciÃ³n campo a campo vs `truth` (lectura de lÃ­mites)
â””â”€â”€ demo.py          # baseline vs soluciÃ³n sobre el mismo caso, en vivo (para el video)
data/
â”œâ”€â”€ prompt_base.txt          # prompt de la E1 (histÃ³rico)
â”œâ”€â”€ perfil_comprador_ejemplo.json  # el comprador de la E1 (tambiÃ©n el del set real)
â”œâ”€â”€ prompt_e2_case_001.txt   # prompt de la E2 renderizado para el caso de la E1
â”œâ”€â”€ scout/                   # estaciones de metro/tren (OpenStreetMap) y perfil de ejemplo de scout
â””â”€â”€ cases/
    â”œâ”€â”€ test/     # 50 casos held-out + case_001_e1. Solo evaluaciÃ³n, una corrida por estrategia.
    â”œâ”€â”€ train/    # 300 casos. Split dev: se usan para iterar el prompt del extractor. Nunca se reportan.
    â”œâ”€â”€ ood/      # 12 casos con avisos ESCRITOS A MANO (ver su README). Control de generalizaciÃ³n.
    â”œâ”€â”€ real/     # 4 casos con 16 avisos REALES de portales, sorteados y anotados a mano (ver su README)
    â””â”€â”€ real_fallo/  # el aviso real que revelÃ³ la aprobaciÃ³n falsa de g3 (no sorteado)
results/<run>/    # <case_id>.txt (salida juzgada) + .meta.json (tokens, tiempo) + .trace.json (hechos y decisiones)
results/archive/  # runs anteriores no comparables (p.ej. baselines sin soft constraints)
results/README.md # Ã­ndice: quÃ© es cada carpeta de results/ y de dÃ³nde sale
scripts/run_baselines.sh    # los 3 candidatos con prompting directo
scripts/run_e2.sh           # baseline + soluciÃ³n (+ ablaciones con ALL=1) y la tabla
scripts/build_ood.py        # los avisos del set OOD, con su anotaciÃ³n auto-verificada
scripts/sample_real.py      # sorteo del set real (no pisa la instantÃ¡nea sin --force)
scripts/build_real.py       # anotaciÃ³n del set real y del caso de fallo, auto-verificada
scripts/build_estaciones_rm.py  # regenera data/scout/estaciones_rm.json desde OpenStreetMap
docs/comparacion_modelos.md # compromiso de modelo, con los nÃºmeros
docs/e2_pipeline.md         # la soluciÃ³n en detalle: intervenciÃ³n, ablaciones, resultados, lÃ­mites
docs/scout.md               # scout: supuestos sobre cada portal, Ã©tica del scraping, lÃ­mites
src/scout/        # extensiÃ³n posterior a la E2: busca avisos reales en 5 portales y los analiza
experiments/      # evidencia de la E1 (logs de prompting directo, benchmarks de hardware)
tests/            # 354 tests (pytest), sin Ollama ni red
```

### 1. Prompt y verificador determinista

**Prompt** (`src/matcher/prompt.py`): es el prompt del **baseline** (prompting directo).
La soluciÃ³n no lo usa: descompone la tarea y el modelo ve un prompt distinto, mucho mÃ¡s
corto, por propiedad (ver `extract.py`). Lo que se mantiene idÃ©ntico entre baseline y
soluciÃ³n es la **entrada** (perfil + catÃ¡logo crudo), el **esquema de salida** y el
**juez**. Usa el esquema de salida del PDF de
la E1 (`approved_matches[].{id, price_clp, roi_pct}`, `rejected[].{id,
failed_constraints}`) y conserva las **soft constraints** del prompt de la E1
(`data/prompt_base.txt`): ubicaciÃ³n preferida y ROI no descalifican, pero fijan
el orden de `approved_matches` (comuna preferida primero, luego ROI descendente;
las primeras 3 son el Top 3). Incluye una instrucciÃ³n explÃ­cita de formato (sin
ella phi4-mini envuelve el JSON en fences en 50/51 casos y el baseline falla por
formato en vez de por lÃ³gica). Ver `data/prompt_e2_case_001.txt`.

Desviaciones declaradas respecto a `prompt_base.txt`: se quitan los campos
`distance_to_transport_m` y `ranking_score_justificacion` (no verificables, no
estÃ¡n en el esquema del PDF) y el ranking se expresa por el **orden** de la lista,
que sÃ­ es verificable.

**Verificador** (`src/matcher/verifier.py`): juez 0/1 sin LLM. Cada propiedad
tiene `text` (lo que ve el modelo) y `truth` (campos estructurados que solo usa
el juez). Reporta dos niveles, siempre juntos:

| Nivel | QuÃ© mide |
|---|---|
| `e1_strict` | Las 3 condiciones de la E1 sobre la respuesta cruda: (1) aprueba una propiedad que viola una hard constraint â†’ `false_approval`; (2) `price_clp` (Â±1 CLP) o ROI (Â±0,05 pp) mal â†’ `arithmetic_error`; (3) texto fuera del JSON, fences, `<think>`, esquema incumplido, ids inexistentes/repetidos â†’ `schema_error`. |
| `e1_after_extract` | Mismas 3 condiciones tras un extractor determinista que quita fences/`<think>` y recorta al JSON. Separa fallos de formato de fallos de razonamiento. |
| `exact_match` | MÃ©trica secundaria: el conjunto aprobado y rechazado coincide exactamente con el esperado. Se reporta porque el criterio E1 no penaliza rechazos falsos. |
| `ranking_ok` | MÃ©trica secundaria (soft constraints): `exact_match` y `approved_matches` en el orden esperado (comuna preferida â†’ ROI desc; empates en cualquier orden). |
| `full_correct` | `e1_strict` âˆ§ `exact_match` âˆ§ `ranking_ok`: conjunto y orden esperados. Es la mÃ©trica mÃ¡s exigente. No compara la lista `failed_constraints` de cada rechazo (la E1 no la exige); para la soluciÃ³n v5 + g3 coincide en 246/246 rechazos de test y 44/51 de OOD. |

Ids se normalizan (`"[PROP-A42]"` â‰¡ `"PROP-A42"`); el nombre de la clave ROI
acepta `roi_pct` (PDF E1) y `roi_calculado_pct` (prompt_base.txt).

### 2. Dataset sintÃ©tico

```bash
cd src && python3 -m matcher.generate --train 300 --test 50 --seed 2026
```

El generador construye primero el `truth` con un escenario intencionado por
propiedad (â‰ˆ30 % pasan todo; el resto falla por presupuesto en UF/CLP, distancia,
estacionamiento, dormitorios, mascotas por peso/especie/ausencia, o dos a la vez),
luego renderiza el texto con plantillas en espaÃ±ol y los mismos distractores que
provocaron los fallos de la E1 (precio "bajo presupuesto segÃºn el tasador",
"negociable", "15 minutos caminando", estacionamiento "de visitas", dormitorio
"convertible", lÃ­mite de peso 1 kg bajo la mascota). Cada perfil tiene 1â€“2
comunas preferidas; â‰ˆ45 % de las propiedades caen en ellas, y las que ademÃ¡s
violan una hard constraint llevan la trampa "Â¡En la comuna favorita del cliente!"
(la soft constraint no rescata). Cada caso se auto-verifica con `rules.py` antes
de escribirse. `test/` incluye ademÃ¡s `case_001_e1.json`,
el caso original de la E1 anotado a mano.

### 3. La soluciÃ³n de la E2: descomposiciÃ³n + herramientas

El baseline pide al modelo, en una sola llamada, leer 5â€“9 avisos, convertir UFâ†’CLP, comparar
5 restricciones por aviso, calcular ROI, ordenar y formatear. La soluciÃ³n separa **percepciÃ³n**
de **decisiÃ³n**:

1. **ExtracciÃ³n** (`extract.py` + `grounding.py`): una llamada por propiedad, con
   decodificaciÃ³n restringida por JSON Schema. El modelo **no ve el perfil del comprador** y no
   decide nada: solo copia el fragmento del aviso que habla de cada tema (precio, dormitorios,
   distancia, estacionamiento, mascotas) y responde tres preguntas cerradas sobre mascotas.
2. **Anclaje** (`grounding.py`): cada fragmento copiado debe existir en el aviso. La unidad del
   precio se lee del **aviso**, no del modelo; un nÃºmero inventado deja el campo como *no
   verificable*, y un campo no verificable **nunca aprueba**.
3. **DecisiÃ³n** (`normalize.py` + `constraints.py`): Python convierte UFâ†’CLP, calcula el ROI,
   evalÃºa las 5 restricciones y ordena por las soft constraints. El LLM nunca multiplica ni
   compara magnitudes.

| Fallo diagnosticado en la E1 | Componente que lo ataca |
|---|---|
| ConfusiÃ³n aritmÃ©tica (UFâ†’CLP, ROI, inecuaciones) | la conversiÃ³n y las comparaciones son cÃ³digo (`normalize.py`, `constraints.py`) |
| Colapso lÃ³gico (condicionales cruzados) | una propiedad por llamada; cada restricciÃ³n es una comparaciÃ³n aislada |
| AtenciÃ³n selectiva (frases de marketing) | el extractor no ve el perfil: no hay decisiÃ³n que sesgar |
| Texto conversacional / esquema roto | JSON Schema en la extracciÃ³n; el JSON final lo ensambla cÃ³digo |

La intervenciÃ³n tiene dos piezas versionadas por separado y ambas reproducibles: el
**prompt del extractor** (`v1`â€¦`v5`, lo que se le pide al modelo) y la **capa de anclaje**
(`g1`â€¦`g3`, lo que el cÃ³digo hace con lo que el modelo devuelve). Se eligen con
`--prompt-version` y `--grounding`. Detalle completo, ablaciones, la iteraciÃ³n del prompt
(v1â†’v5), la de la capa (g1â†’g3) y los lÃ­mites medidos en
[`docs/e2_pipeline.md`](docs/e2_pipeline.md).

### 4. Resultados

phi4-mini 3.8B, temperatura 0, semilla 0, mismo verificador para todas las filas.
`e1_strict` es el criterio de correcciÃ³n del Entregable 1 (no aprobar lo que viola una
restricciÃ³n, no errar la aritmÃ©tica, no romper el esquema). `full_correct` exige ademÃ¡s
que el conjunto aprobado y su orden sean exactamente los esperados.

**Test â€” 51 casos held-out** (sintÃ©ticos, generados con plantillas):

| Estrategia | e1_strict | full_correct | aprob. indebida | aritmÃ©tica | esquema | tok/caso | s/caso M4 Â· RTX |
|---|---|---|---|---|---|---|---|
| Baseline (prompting directo) | 0/51 | 0 | 40 | 6 | 5 | 346 | 15,8 Â· 11,9 |
| A Â· CoT (procedimiento por pasos, 1 llamada) | 0/51 | 0 | 43 | 4 | 4 | 326 | 21,0 |
| B Â· DescomposiciÃ³n sin herramientas (mismos hechos que la soluciÃ³n) | 0/51 | 0 | 34 | 8 | 9 | 1377 | 59,3 |
| C Â· SoluciÃ³n, extractor v1 + anclaje g1 | 30/51 | 22 | 20 | 1 | 0 | 674 | 29,7 Â· 31,0 |
| **C Â· SoluciÃ³n, extractor v5 + anclaje g3** | **51/51** | **51** | **0** | **0** | **0** | 1056 | 35,3 Â· 43,2 |

La fila B es la ablaciÃ³n limpia: el LLM recibe **exactamente los mismos hechos** que Python
(v5 + g3; 352/352 propiedades idÃ©nticas) y solo tiene que convertir UFâ†’CLP, comparar, calcular
el ROI y armar el JSON. Acierta 0/51, contra 51/51 cuando lo hace Python: el fallo diagnosticado
en la E1 no es de lectura sino de cÃ¡lculo y decisiÃ³n. (Una primera corrida de B con el extractor
v2, `decomp_phi4`, tambiÃ©n dio 0/51; ver `docs/e2_pipeline.md`.)

Con la soluciÃ³n v5 + g3 el veredicto coincide **caso por caso** entre la MacBook M4 y la RTX 3050
(51/51 en ambas). En las demÃ¡s filas hay diferencias menores entre mÃ¡quinas (misma semilla,
distinto backend numÃ©rico): el baseline tiene 40 aprobaciones indebidas en la M4 y 38 en la
RTX, v1 + g1 acierta 30 y 29 casos, y v5 + g1 da 40 y 42 en `full_correct` (`results/*_rtx*/`).

**OOD â€” 12 casos escritos a mano** (`data/cases/ood/`, 70 propiedades): fichas de portal,
WhatsApp sin tildes, MAYÃšSCULAS con erratas, cifras en palabras, `135 millones`,
`UF 4.250,5`, `2D+servicio`, distancias solo en minutos. Ninguna plantilla del generador.

| Estrategia | e1_strict | full_correct | aprob. indebida | aritmÃ©tica |
|---|---|---|---|---|
| Baseline | 0/12 | 0 | 7 | 4 |
| SoluciÃ³n v5 + g1 | 8/12 | 4 | 4 | 0 |
| SoluciÃ³n v5 + g2 | 9/12 | 5 | 3 | 0 |
| SoluciÃ³n v5 + g3 | 11/12 | 7 | 0 | 1 |

**La caÃ­da de 51/51 a 9/12 entre test y OOD es el resultado mÃ¡s informativo del trabajo**:
mide cuÃ¡nto de la soluciÃ³n dependÃ­a de las plantillas del generador. El 9/12 es g2, la Ãºnica
mediciÃ³n ciega; las cinco correcciones de g3 se escribieron mirando estos casos, asÃ­ que su
11/12 no cuenta como mediciÃ³n de generalizaciÃ³n. El baseline tambiÃ©n se
derrumba en OOD (0/12), asÃ­ que la comparaciÃ³n se sostiene. Los cinco fallos que quedan
estÃ¡n documentados con su mecanismo en [`docs/e2_pipeline.md`](docs/e2_pipeline.md): cuatro
son rechazos falsos o de ranking (el sistema se equivoca siendo conservador) y uno rompe
`e1_strict` por una unidad de jerga (`"620 lucas"` = $620.000).

Sobre esos mismos 70 avisos, el valor final de cada campo es correcto en: precio 97 %,
distancia 99 %, mascotas 99 %, estacionamiento 94 %, arriendo 90 % y dormitorios 89 %. Si se
descuentan los casos que rescatÃ³ la recuperaciÃ³n por cÃ³digo de g2/g3 (el span del modelo no
anclÃ³ y el cÃ³digo buscÃ³ la frase en el aviso), lo que el modelo localiza solo es: precio 97 %,
distancia 96 %, mascotas 96 %, estacionamiento 91 % y arriendo 90 %. En dormitorios localiza
solo 47 % (33/70); el resto lo recupera el fallback `ND/`. Esa es la medida de lo que aporta
el LLM una vez que la interpretaciÃ³n vive en el cÃ³digo (`extract_report --run
tools_phi4_v5_ood_g3 --cases ../data/cases/ood` y los `warnings` de cada `.trace.json`).

**Real â€” 16 avisos de portales, sorteados** (`data/cases/real/`): 4 casos con un aviso de
Yapo, Chilepropiedades, iCasas y TocToc cada uno. Se sortearon con semilla fija, 4 por portal
(de 160, 80, 120 y 1.838 unidades respectivamente), **antes** de leerlos; se anotaron a mano y
se evaluaron con el comprador de la E1.
El texto de cada propiedad es la ficha que arma `src/scout` (secciÃ³n 6).

| Estrategia | e1_strict | full_correct | aprob. indebida | aritmÃ©tica | esquema |
|---|---|---|---|---|---|
| Baseline | 0/4 | 0 | 3 | 0 | 1 |
| **SoluciÃ³n v5 + g3** | **4/4** | **4** | **0** | **0** | **0** |

Con ese comprador (perro de 18 kg, $150 M, estacionamiento) **ningÃºn aviso debe aprobarse**:
solo 3 de 16 declaran aceptar mascotas, y los tres fallan en otra restricciÃ³n. El set mide
aprobaciones indebidas y lectura, no aciertos positivos. El baseline aprueba, por ejemplo,
un departamento de UF 6.000 "a $60.000.000" (~$246 M reales). Campo a campo, la soluciÃ³n
lee bien precio, distancia, mascotas y estacionamiento en 16/16. En dormitorios falla 2/16,
justo los dos que la anotaciÃ³n marcÃ³ como ambiguos (un estudio y un aviso cuyo portal dice
4D y cuyo texto describe 5).

**Fallo real de la soluciÃ³n** (`data/cases/real_fallo/`, no sorteado): en un aviso de
Chilepropiedades, el modelo copiÃ³ "Se aceptan ofertas. Se acepta canje con corredores."
como clÃ¡usula de mascotas y "La administraciÃ³n cuenta con opciÃ³n de arriendo de
estacionamientos" como la de estacionamiento. g3 leyÃ³ "acepta" como "acepta mascotas" y
dejÃ³ el estacionamiento en la rama por defecto `propio`. Resultado: **aprobaciÃ³n indebida**
de un aviso que no dice nada de mascotas y no incluye estacionamiento. En los casos
sintÃ©ticos la clÃ¡usula de mascotas siempre hablaba de mascotas, asÃ­ que el defecto no tenÃ­a
cÃ³mo aparecer. La versiÃ³n **g4** exige que esa clÃ¡usula nombre mascotas y trata el
estacionamiento "en arriendo"/"opciÃ³n de" como no incluido. Da salidas **idÃ©nticas** a g3 en
test, dev, OOD y el set real, y corrige este caso. g3 sigue siendo la versiÃ³n reportada.

### 5. Reproducir lo que mostraba el video de la E2

El video de la **E3** se reproduce con los comandos de
[Reproducir lo que muestra el video de la E3](#reproducir-lo-que-muestra-el-video-de-la-e3).
Esta secciÃ³n es la del video de la E2 (baseline vs soluciÃ³n v5 + g3).

```bash
ollama pull phi4-mini:latest          # digest 78fad5d182a7, Q4_K_M, 2,5 GB
pip install -r requirements.txt       # Python â‰¥ 3.9
python3 -m pytest tests -q            # 354 tests, sin Ollama

cd src
# baseline y soluciÃ³n sobre el MISMO caso, en vivo, con el veredicto de ambos (~50 s)
python3 -m matcher.demo --case case_001_e1     # el caso original de la E1
python3 -m matcher.demo --random               # un caso al azar del set de test
python3 -m matcher.demo --split ood --case ood_002   # caso de fallo: "620 lucas" -> ROI 0,01 en vez de 6,0
python3 -m matcher.demo --split real --random --seed 7                      # aviso REAL sorteado (~30 s)
python3 -m matcher.demo --split real_fallo --case fallo_001 --grounding g3  # fallo real: aprueba de mÃ¡s
python3 -m matcher.demo --split real_fallo --case fallo_001 --grounding g4  # corregido

# la tabla completa a partir de los resultados versionados en results/ (no llama al modelo)
python3 -m matcher.evaluate --runs baseline_phi4 cot_phi4 decomp_phi4_v5 tools_phi4_v1 tools_phi4_v5_g3
python3 -m matcher.extract_report --run tools_phi4_v5_g3           # errores de extracciÃ³n campo a campo

# el set OOD escrito a mano (avisos que ninguna plantilla generÃ³)
python3 -m matcher.evaluate --runs baseline_phi4_ood tools_phi4_v5_ood_g3 --cases ../data/cases/ood
# el set real (avisos de portales, sorteados y anotados)
python3 -m matcher.evaluate --runs baseline_phi4_real tools_phi4_v5_real_g3 tools_phi4_v5_real_g4 --cases ../data/cases/real
python3 -m matcher.evaluate --runs baseline_phi4_real_fallo tools_phi4_v5_real_fallo_g3 tools_phi4_v5_real_fallo_g4 --cases ../data/cases/real_fallo
```

Guion del video de la E2 (â‰¤ 3:00, todo en vivo, sin cortes que oculten la ejecuciÃ³n):

| Tiempo | QuÃ© se muestra | Comando |
|---|---|---|
| 0:00â€“0:20 | tarea, fallo de la E1 y pipeline (diagrama del PDF) | â€” |
| 0:20â€“1:00 | **aviso real sorteado**, baseline y soluciÃ³n lado a lado, con veredicto | `demo --split real --random --seed 7` |
| 1:00â€“1:30 | resultados sobre conjuntos declarados: test, OOD, real | los `evaluate` de arriba (no llaman al modelo) |
| 1:30â€“2:10 | **caso de fallo real** y su mecanismo: g3 aprueba de mÃ¡s, g4 no | `demo --split real_fallo ... --grounding g3` y luego `g4` |
| 2:10â€“2:40 | bÃºsqueda en vivo en un portal (con cachÃ©) | `python3 -m scout --perfil ../data/scout/perfil_ejemplo.json --fuentes toctoc --max-por-fuente 2` |
| 2:40â€“3:00 | lÃ­mites: estudios, conflictos portal/texto, mascotas no declaradas | â€” |

La semilla 7 elige `real_003`; cualquier otra semilla sirve, y el sorteo se hace en
cÃ¡mara, asÃ­ que el caso no se eligiÃ³ a favor del sistema.

Para regenerar los resultados desde cero (baseline + soluciÃ³n, ~45 min en la M4):

```bash
bash scripts/run_e2.sh          # o ALL=1 bash scripts/run_e2.sh para incluir las ablaciones
SPLIT=ood bash scripts/run_e2.sh   # el set OOD -> baseline_phi4_ood, tools_phi4_v5_ood_g3
SPLIT=real bash scripts/run_e2.sh  # el set real -> baseline_phi4_real, tools_phi4_v5_real_g3
```

Las filas `v5 + g2` y `v5 + g3` no son corridas nuevas del modelo: `matcher.reground` vuelve
a decidir sobre los spans ya extraÃ­dos por `tools_phi4_v5` con la capa nueva. Como la capa
de anclaje solo procesa la salida del modelo (temperatura 0, semilla 0), equivale a correrla
en vivo, y por eso comparten tokens y tiempos con la corrida original.

Se puede interrumpir y retomar: los casos ya respondidos se omiten. Cada corrida deja la
salida cruda, los tokens/tiempos y los hechos extraÃ­dos por propiedad en `results/<run>/`,
asÃ­ que todo nÃºmero de este README y del PDF es trazable a un archivo del repositorio.

### 6. ExtensiÃ³n: buscar avisos reales en portales (`src/scout`)

Posterior a la E2 y fuera de sus cifras. Pregunta al comprador sus filtros, busca en Yapo,
PortalPM, Chilepropiedades, iCasas y TocToc, calcula la distancia al metro con las
coordenadas del aviso y OpenStreetMap, y pasa cada aviso por el mismo analizador (phi4-mini
+ extractor v5 + anclaje). Clasifica en **aprobadas**, **por revisar** (no incumplen nada
verificable, pero falta un dato, tÃ­picamente mascotas) y **rechazadas**.

```bash
cd src
python3 -m scout                                              # cuestionario interactivo
python3 -m scout --perfil ../data/scout/perfil_ejemplo.json   # perfil desde JSON
```

Respeta robots.txt, se identifica como bot y, si un portal lo bloquea, lo registra y sigue
con los demÃ¡s. Con avisos reales apareciÃ³ una aprobaciÃ³n falsa que los casos sintÃ©ticos no
podÃ­an mostrar ("Se aceptan ofertas" leÃ­do como "acepta mascotas"). Se corrigiÃ³ en una versiÃ³n
nueva del anclaje, **g4**, que da salidas idÃ©nticas a g3 en test, dev, OOD y el set real. Detalle,
supuestos sobre cada portal y lÃ­mites en [`docs/scout.md`](docs/scout.md).

### 7. Correr los modelos candidatos (comparaciÃ³n de la E1)

```bash
pip install -r requirements.txt
python3 -m pytest tests -q

ollama pull phi4-mini:latest            # ollama pull acepta un modelo por llamada
ollama pull granite4.1:8b
ollama pull deepseek-r1:7b
bash scripts/run_baselines.sh            # los tres (900 s/caso, como la tabla); o: bash scripts/run_baselines.sh phi4
LIMIT=3 bash scripts/run_baselines.sh    # prueba rÃ¡pida
```

Cada modelo corre con temperatura 0 y seed 0 sobre los 51 casos de `test/`.
DeepSeek-R1 recibe `num_predict 8192` porque razona en `<think>` antes del JSON
(con 2048 se trunca sin responder); eso lo hace ~20Ã— mÃ¡s lento y queda reflejado
en las columnas `truncated`, `mean_output_tokens` y `mean_wall_s`.

Tiempos medidos en MacBook Air M4: phi4-mini 15,8 s/caso, granite 31,8 s/caso,
deepseek-r1 323 s/caso.
Las respuestas crudas quedan en `results/baseline_<modelo>/` (se versionan: son la
evidencia trazable) y la tabla en `results/summary.csv`. Interrumpir y retomar es
seguro: los casos ya respondidos se omiten.


Comandos individuales:

```bash
cd src
python3 -m matcher.prompt ../data/cases/test/test_0001.json                 # ver el prompt de un caso
python3 -m matcher.run_model --model phi4-mini:latest --run baseline_phi4   # un modelo
python3 -m matcher.verifier ../data/cases/test/case_001_e1.json respuesta.txt   # un veredicto
python3 -m matcher.evaluate --runs baseline_phi4 baseline_granite baseline_deepseek
```
