# E4 Â· Fine-tuning del Lector

La E4 ajusta los pesos del modelo de **un** agente del sistema de la E3, el **Lector (A1)**, con
un adaptador LoRA entrenado sobre el mismo phi4-mini. El Verificador y el Decisor siguen con el
modelo base. El resto del sistema (prompts, herramientas, orquestador, juez) no cambia.

- Adaptador publicado: <https://huggingface.co/pruebagenai/phi4-mini-lector-lora>
- Datos: [`data/ft_lector/`](../data/ft_lector/README.md) Â· Entrenamiento: [`scripts/ft/`](../scripts/ft) Â·
  Registro: [`ft/lector/`](../ft/lector)
- Corridas: `bash scripts/run_e4.sh ...` Â· Tests: `tests/test_e4.py`

## 1. Continuidad: la misma tarea, el mismo fallo, el mismo sistema

La tarea es la de la E1: dado un perfil de comprador y avisos inmobiliarios en texto libre,
devolver un JSON estricto con los avisos aprobados (ordenados) y los rechazados. El fallo
diagnosticado en la E1 es que un modelo de 3.8B con prompt directo **lee mal el aviso** y ademÃ¡s
calcula mal. La E2 separÃ³ leer de calcular (el modelo copia fragmentos, el cÃ³digo calcula) y la
E3 puso tres agentes sobre esa base. Lo que queda del fallo de la E1 es la lectura: la E4 va a
la primera lectura, la del Lector.

Se usan las mismas entradas y el mismo juez que en la E3 (`matcher.evaluate`,
`matcher.metrics`): `hard_test` (30 casos, 240 avisos, congelado) como evaluaciÃ³n principal,
`real_e3` (avisos reales), `test` (regresiÃ³n) y `ood`; `hard_dev` para elegir.

## 2. CÃ³mo se llaman los agentes entre sÃ­, y en quÃ© se diferencian de las herramientas

El comentario a la E3 fue que no quedaba claro cÃ³mo corre el bucle entre agentes ni la diferencia
con las herramientas. Esta secciÃ³n lo responde, y `python3 -m agents.show <traza> --roles` lo
muestra sobre cualquier traza.

| | Agente | Herramienta |
|---|---|---|
| QuÃ© es | Una llamada al modelo (phi4-mini) con su propio prompt versionado | Una funciÃ³n de Python en `src/agents/tools.py` |
| CuÃ¡les | Lector, Verificador, Decisor | `anclar`, `comprobar`, `evaluar`, `ordenar` |
| QuÃ© produce | Una **decisiÃ³n**, escrita como JSON con un `enum` de acciones: a quiÃ©n le pasa el trabajo | Un cÃ¡lculo o una validaciÃ³n: la misma salida para la misma entrada |
| Usa modelo | SÃ­ | No |
| Decide el siguiente paso | SÃ­ | No: devuelve su resultado al agente que la usÃ³ o al siguiente agente del camino |
| Puede equivocarse distinto cada vez | SÃ­ (por eso se registra cada mensaje) | No (por eso tiene tests) |

El **orquestador** (`Sistema.run_case` en `src/agents/orchestrator.py`) no es un agente ni decide
nada. Es un bucle de Python que lee la acciÃ³n que escribiÃ³ el agente, entrega el mensaje a su
destino y cuenta las vueltas. Hay tres bucles, y los tres los abre un agente:

```
por cada aviso:
    spans  = LECTOR(aviso)                      # agente
    hechos = anclar(spans)                      # herramienta: fragmentos -> datos, y marca dudas
    si no hay dudas: el aviso pasa al Decisor
    revisiones = VERIFICADOR(aviso, hechos, dudas)          # agente: una acciÃ³n por campo dudoso
    repetir:
        por cada revisiÃ³n `corregir`: ok, motivo = comprobar(valor, evidencia, aviso)   # herramienta
        si comprobar rechazÃ³ algo y quedan reintentos (mÃ¡x. 1):       â† BUCLE DE REINTENTO
            revisiones = VERIFICADOR(aviso, hechos, rechazos)         #   herramienta -> agente
        si el Verificador pidiÃ³ `releer` y quedan relecturas (mÃ¡x. 2): â† BUCLE DE RELECTURA
            spans = LECTOR(aviso, campos devueltos)                   #   agente -> agente
            hechos = anclar(spans);  revisiones = VERIFICADOR(...)
        si no: salir

estados = evaluar(hechos, comprador)            # herramienta: 5 restricciones por aviso
repetir:
    decisiÃ³n = DECISOR(comprador, avisos, estados)          # agente: `cerrar` o `consultar`
    si `cerrar`, o no quedan rondas (mÃ¡x. 1): salir          â† CONDICIÃ“N DE PARADA
    por cada consulta (id, campo):                           â† BUCLE DE CONSULTA
        VERIFICADOR revisa ese campo de ese aviso            #   agente -> agente
    estados = evaluar(hechos, comprador)
JSON final = ordenar(estados)                   # herramienta
```

- **Bucle de relectura (agente â†’ agente).** El Verificador escribe `releer` para un campo. El
  orquestador vuelve a llamar al Lector solo con esos campos, `anclar` vuelve a leer y el
  Verificador revisa de nuevo. MÃ¡ximo 2 vueltas por aviso; despuÃ©s el dato queda en `null`.
- **Bucle de reintento (herramienta â†’ agente).** `comprobar` rechaza una correcciÃ³n y devuelve
  el motivo. El Verificador decide de nuevo: corregir otra vez, mantener o declarar el dato no
  verificable. MÃ¡ximo 1 vuelta.
- **Bucle de consulta (agente â†’ agente).** El Decisor, al ver el resultado de `evaluar`, escribe
  `consultar(id, campo)`. El Verificador revisa ese campo y el Decisor decide otra vez con el
  resultado nuevo. MÃ¡ximo 1 ronda.
- **Parada.** El sistema termina cuando el Decisor escribe `cerrar` o cuando se agota el
  presupuesto de un bucle (el orquestador lo deja escrito en la traza: `sin_relectura`,
  `sin_reintento`, `cierre_por_presupuesto`).

En la traza cada mensaje lleva `de` y `para`. Un mensaje `de: Verificador, para: Lector` es una
vuelta del bucle de relectura; `de: herramienta:comprobar, para: Verificador` es la respuesta de
una herramienta. Con `--roles` la vista lo dice en palabras:

```
    â†º BUCLE DE RELECTURA, vuelta 1 de mÃ¡x. 2: el Verificador (agente) decide `releer` y el aviso vuelve al Lector (agente)
 13 AGENTE Verificador â†’ AGENTE Lector  [revisar]  HD-0904
      arriendo: CORREGIR  valor='70000'  evidencia='Arriendo 700 lucas'
      estacionamiento: RELEER  valor='propio'
 14 HERRAMIENTA comprobar â†’ AGENTE Verificador  [resultado]  HD-0904
      arriendo = '70000' desde 'Arriendo 700 lucas' -> ACEPTA â€” la evidencia dice 700000 (el agente escribiÃ³ '70000')
 15 AGENTE Lector â†’ HERRAMIENTA anclar  [relectura]  HD-0904
```

En la corrida de la E3 sobre `hard_test` (1.440 mensajes) hubo 245 llamadas al Lector, 315 al
Verificador y 54 al Decisor; 7 vueltas de relectura, 93 de reintento y 24 rondas de consulta (41
consultas).

## 3. QuÃ© agente se ajusta y por quÃ© con pesos y no con mÃ¡s prompt

**La evidencia sale de las trazas de la E3.** `scripts/atribucion_e3.py` vuelve a ejecutar el
orquestador con las salidas grabadas en cada traza (sin llamar al modelo) y, para cada campo de
cada aviso, compara con el `truth` lo que se leyÃ³ en la primera pasada y lo que llegÃ³ a
`evaluar`. AsÃ­ cada error queda atribuido a quien lo produjo: el **Lector** (el fragmento que
copiÃ³ no trae el dato, o lo dejÃ³ en `null`), la herramienta **`anclar`** (el fragmento sÃ­ lo
trae y el cÃ³digo lo lee mal) o el **Verificador** (el dato estaba bien y lo rompiÃ³).

Corrida de la E3 sobre `hard_test` (`results/agents_v2_hard_test/`, 240 avisos, 1.680 campos):

| | Campos |
|---|---|
| Mal leÃ­dos en la primera pasada | 218 |
| â€” nacen en el **Lector** | **162** (74 %) |
| â€” nacen en `anclar` (cÃ³digo) | 56 |
| Del Lector: fragmento en `null` con el dato en el aviso | 132 de 162 |
| Del Lector, por campo | dormitorios 117, estacionamiento 20, precio 16, comuna 9 |
| El Verificador rompe un dato que venÃ­a bien | 15 |
| Llegan mal a `evaluar` | 75 (40 con origen en el Lector, 20 en `anclar`, 15 rotos por el Verificador) |
| Avisos mal juzgados (de 240) | 26: en 16 el dato decisivo nace en el Lector, en 6 en `anclar`, en 4 lo rompe el Verificador |

```bash
PYTHONPATH=src python3 scripts/atribucion_e3.py agents_v2_hard_test            # la tabla
PYTHONPATH=src python3 scripts/atribucion_e3.py agents_v2_hard_test --detalle  # cada campo, con su aviso
```

Lectura: el sistema de la E3 funciona porque el Verificador arregla 122 de los 162 errores del
Lector, y cada arreglo cuesta llamadas (315 al Verificador, 93 reintentos) y abre la puerta a
los 15 datos que el Verificador rompe. El Lector es el agente que origina mÃ¡s errores y el
Ãºnico cuya salida pasa por todos los demÃ¡s.

**Por quÃ© no el Verificador ni el Decisor.** El Decisor no lee avisos: decide sobre los estados
de `evaluar`, y en la E3 quitar su bucle de consulta no cambiÃ³ ningÃºn veredicto. El Verificador
ya trabaja sobre un insumo daÃ±ado: mejorar la primera lectura le quita trabajo y errores sin
tocarlo. Los 56 errores de `anclar` son de cÃ³digo, no de un modelo.

**Por quÃ© con pesos y no con mÃ¡s prompt.** Tres razones medidas:

1. *El fallo es de conducta, no de instrucciÃ³n.* El prompt del Lector ya dice Â«copia el fragmento
   del aviso que habla de los dormitoriosÂ». En 117 avisos el modelo deja `null` frente a Â«3DÂ»,
   Â«2 hab.Â», Â«3D+EÂ» o Â«dos piezasÂ». No le falta una regla: no reconoce esas formas como el tema
   pedido. Eso se enseÃ±a con ejemplos de la conducta, y los ejemplos que hacen falta no caben en
   un prompt de 2.048 tokens de contexto.
2. *Iterar el prompt del Lector ya se intentÃ³ y empeorÃ³.* En la E2 el extractor (el mismo prompt
   que hoy usa el Lector) pasÃ³ por cuatro versiones sobre dev: **21/30 â†’ 13/30 â†’ 8/30 â†’ 8/30**
   (`docs/e2_pipeline.md`, Â«IteraciÃ³n del prompt del extractorÂ»). Cada versiÃ³n arreglaba el campo
   que se le pedÃ­a y rompÃ­a otro cuya lÃ­nea no habÃ­a cambiado. En un modelo de 3.8B las
   instrucciones del prompt no se componen.
3. *El control lo mide directamente.* El control de la E4 es el mismo sistema con el Lector base
   y **8 ejemplos few-shot tomados de los mismos datos de entrenamiento**
   (`prompts/lector/v2_fewshot.md`, generado por `scripts/ft/build_fewshot_prompt.py`): el
   mÃ¡ximo de esa informaciÃ³n que cabe en el prompt. Si el control iguala al ajuste, los pesos no
   aportaron nada. La comparaciÃ³n estÃ¡ en la secciÃ³n 6.

**Lo que el ajuste no puede arreglar** (y se sabÃ­a antes de entrenar): los errores de `anclar`
(Â«perros OKÂ», la vÃ­a pÃºblica leÃ­da como estacionamiento propio) y los datos que rompe el
Verificador. Si el Lector mejora, esos pasan a ser el techo del sistema.

## 4. Datos de entrenamiento

Detalle completo en [`data/ft_lector/README.md`](../data/ft_lector/README.md). Resumen:

| | |
|---|---|
| QuÃ© son | Pares entrada â†’ salida para el rol del Lector: el mismo `system` y el mismo mensaje que recibe en el sistema (`mensaje_lector` en `orchestrator.py` es la Ãºnica funciÃ³n que lo arma, para el sistema y para los datos), y el JSON que debe escribir |
| TamaÃ±o | **1.146** ejemplos: 1.038 de entrenamiento y 108 de validaciÃ³n |
| Fuente A (1.083) | SintÃ©ticos, de `scripts/ft/build_lector_data.py` (semilla fija). La salida correcta es correcta **por construcciÃ³n**: cada frase del banco lleva marcado el fragmento que el Lector debe copiar |
| Fuente B (63) | Salidas del propio phi4-mini base sobre avisos de `train` (trazas de `results/agents_v1_train20/`), aceptadas solo si coinciden con el `truth` en los 7 campos sin ayuda de las herramientas (63 de 140) |
| Modelo mÃ¡s grande | Ninguno generÃ³ ni etiquetÃ³ datos |
| ComprobaciÃ³n automÃ¡tica | Cada ejemplo pasa por `anclar` y `dudas`: 6.872 campos se leen directo, 709 quedan marcados para el Verificador, y los 13 ejemplos que la herramienta leÃ­a mal en silencio se descartaron |
| RevisiÃ³n a mano | Muestra aleatoria de 60 (45 + 15) en `revision_manual.csv`; resultado en `revision_manual_respondida.csv`: 29 sintÃ©ticos revisados, 29/29 correctos |
| Formato de relectura | 113 ejemplos con el mensaje que el Lector recibe cuando el Verificador le devuelve campos |

**SeparaciÃ³n de la evaluaciÃ³n.** Los bancos de frases se escribieron para la E4 a partir de los
16 fenÃ³menos del protocolo de `hard_test` (`data/cases/hard_test/README.md`, escrito antes que
los casos), no a partir de los avisos. El script lee los avisos de `hard_test`, `hard_dev`,
`real_e3`, `real`, `real_fallo`, `test` y `ood` solo para descartar cualquier ejemplo que
comparta 8 palabras seguidas con alguno: descartÃ³ 4, los cuatro contra `hard_dev`; contra
`hard_test`, `real_e3` y `test` no hubo coincidencias. `tests/test_e4.py` repite la comprobaciÃ³n.
`hard_dev` se usÃ³ para elegir; `hard_test` se corriÃ³ una sola vez con el adaptador ya elegido.

*LÃ­mite declarado:* la elecciÃ³n del agente (secciÃ³n 3) usÃ³ las trazas de la E3 sobre `hard_test`,
como pide la pauta, asÃ­ que quien escribiÃ³ el generador conocÃ­a quÃ© fenÃ³menos fallaban ahÃ­. Los
textos no se copiaron y la separaciÃ³n lÃ©xica estÃ¡ comprobada, pero `hard_test` ya no es un set
ciego para el equipo. Por eso se reportan tambiÃ©n `real_e3` (avisos de portales) y `ood`.

## 5. Entrenamiento

| | |
|---|---|
| MÃ©todo | LoRA (adaptador de bajo rango), con `mlx-lm` 0.29.1 sobre MLX 0.29.3 |
| Modelo base | Phi-4-mini-instruct, el mismo del sistema. Para entrenar: `mlx-community/Phi-4-mini-instruct-8bit` (revisiÃ³n `93b273a5`). Para correr: `phi4-mini:latest` de Ollama (digest `78fad5d182a7`, Q4_K_M) con el adaptador encima |
| MÃ³dulos adaptados | `qkv_proj`, `o_proj`, `gate_up_proj` y `down_proj` de las Ãºltimas 16 de 32 capas (64 matrices) |
| Rango / escala / dropout | 16 / 2,0 (alpha 32) / 0,05 |
| ParÃ¡metros entrenables | 11,5 M (0,30 % de 3.836 M) |
| PÃ©rdida | EntropÃ­a cruzada solo sobre la respuesta (`mask_prompt`) |
| Optimizador | AdamW, weight decay 0,01 |
| Tasa de aprendizaje | 1,5e-4, warmup de 20 pasos y coseno hasta 1,5e-5 |
| Lote | 1 ejemplo con acumulaciÃ³n de gradiente de 4 (lote efectivo 4) |
| Iteraciones | 1.300 ejemplos vistos = 325 pasos de optimizador = 1,25 Ã©pocas |
| Largo mÃ¡ximo | 1.280 tokens (el ejemplo mÃ¡s largo tiene 977) |
| Semilla | 0 |
| Hardware | MacBook Air M4, 16 GB de memoria unificada, macOS 26.6 |
| Tiempo | **202,5 min** (incluye 6 validaciones completas de ~6 min cada una) |
| Memoria pico | 6,7 GB |
| Tokens entrenados | 166.223 (solo respuesta) |

La configuraciÃ³n estÃ¡ en [`scripts/ft/lector_lora.yaml`](../scripts/ft/lector_lora.yaml) y el
registro de la corrida en [`ft/lector/`](../ft/lector): `train.log` (salida completa),
`loss.csv` (la curva), `entrenamiento.json` (hardware, versiones, duraciÃ³n, sha256 de los datos).

**Curvas de pÃ©rdida** (`ft/lector/loss.csv`; validaciÃ³n completa, 108 ejemplos, cada 260 iteraciones):

| IteraciÃ³n | 1 | 260 | 520 | 780 | 1.040 | 1.300 |
|---|---|---|---|---|---|---|
| PÃ©rdida de validaciÃ³n | 0,690 | 0,028 | 0,017 | 0,010 | 0,007 | **0,006** |
| PÃ©rdida de entrenamiento (media de 20 it.) | â€” | 0,071 | 0,012 | 0,011 | 0,010 | 0,004 |

La validaciÃ³n baja en cada mediciÃ³n y no se separa de la de entrenamiento: no hay seÃ±al de
sobreajuste dentro de la distribuciÃ³n sintÃ©tica. Se usa el Ãºltimo checkpoint (iteraciÃ³n 1.300),
el de menor pÃ©rdida de validaciÃ³n. Con lote 4 real el Mac paginaba a disco (11 GB de proceso);
lote 1 con acumulaciÃ³n da el mismo gradiente con 6,7 GB.

**De MLX a Ollama.** `scripts/ft/export_gguf.py` convierte el adaptador a GGUF (formato de
adaptador LoRA de llama.cpp, float16, 23 MB) y `ft/lector/Modelfile` lo monta sobre el modelo
base de Ollama (`FROM phi4-mini:latest` + `ADAPTER`). Los pesos base no se tocan: el Verificador
y el Decisor siguen llamando a `phi4-mini:latest`, y el Lector llama a `phi4-mini-lector-ft`.
`ft/lector/SHA256SUMS` fija los archivos con los que se obtuvieron los resultados, y
`scripts/ft/subir_hf.py` se niega a publicar otros.

*LÃ­mite declarado:* el adaptador se entrenÃ³ sobre los pesos en 8 bits y se usa sobre los de 4
bits (Q4_K_M) de Ollama, que son los del sistema de la E3. Todos los resultados de la secciÃ³n 6
se midieron en esa configuraciÃ³n final (Ollama, 4 bits, con esquema JSON).

## 6. Resultados

Mismas entradas, mismo juez (`matcher.evaluate` + `matcher.metrics`) y mismas corridas de la E3
para los sistemas anteriores. Entre E3, E4 y el control lo Ãºnico que cambia es el Lector: el
modelo (E4) o el prompt (control). `tests/test_e4.py` comprueba en cada `meta.json` que el
Verificador y el Decisor usaron `phi4-mini:latest` con los prompts de la E3.

**ElecciÃ³n en `hard_dev`** (10 casos, 70 avisos; se usÃ³ para elegir, asÃ­ que no prueba nada por
sÃ­ solo):

| Sistema | e1_strict | full_correct | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|
| E3 (agentes, Lector base) | 10/10 | 8/10 | 69/70 | 0/36 | 1/34 |
| **E4 (Lector con LoRA)** | **10/10** | **10/10** | **70/70** | **0/36** | **0/34** |
| Control (Lector base + 8 few-shot) | 9/10 | 7/10 | 70/70 | 0/36 | 0/34 |

`hard_dev` estÃ¡ casi saturado. Se eligiÃ³ el Ãºltimo checkpoint (menor pÃ©rdida de validaciÃ³n) y
`hard_test` se corriÃ³ **una sola vez** despuÃ©s (`bash scripts/run_e4.sh hard_test`, 13-nov).

**EvaluaciÃ³n principal: `hard_test`** (30 casos, 240 avisos, congelado; IC de Wilson al 95 %):

| Sistema | e1_strict | full_correct | exact_match | exactitud por aviso | aprob. indebida | rechazo falso |
|---|---|---|---|---|---|---|
| Rechazar todo (piso) | 30/30 | 0/30 | 0/30 | 127/240 | 0/127 | 113/113 |
| E1 Â· baseline (prompt directo) | 1/30 | 0/30 | 0/30 | 118/240 | 38/127 | 84/113 |
| E2 Â· extractor + herramientas | 11/30 | 1/30 | 3/30 | 193/240 | 0/127 | 47/113 |
| E3 Â· agentes (Lector base) | **23/30** | 5/30 [7â€“34] | 10/30 | 214/240 [85â€“92] | **6/127** | 20/113 [12â€“26] |
| **E4 Â· agentes, Lector con LoRA** | 22/30 | **16/30 [36â€“70]** | **18/30** | **225/240 [90â€“96]** | 8/127 [3â€“12] | **7/113 [3â€“12]** |
| Control Â· Lector base + 8 few-shot | **23/30** | 11/30 [22â€“54] | 15/30 | 221/240 [88â€“95] | 7/127 | 12/113 [6â€“18] |

ComparaciÃ³n pareada por caso (`full_correct`, McNemar exacto):

| | Solo el primero acierta | Solo el segundo acierta | p |
|---|---|---|---|
| E4 vs E3 | 11 | 0 | 0,001 |
| E4 vs control | 5 | 0 | 0,06 |
| Control vs E3 | 6 | 0 | 0,03 |

**QuÃ© cambia dentro del sistema** (desde las trazas: `scripts/atribucion_e3.py` y
`scripts/resumen_e4.py`, sin llamar al modelo):

| `hard_test` | E3 | E4 | Control |
|---|---|---|---|
| Errores de primera lectura que nacen en el Lector | 162 | **22** | 26 |
| Errores de primera lectura que nacen en `anclar` | 56 | 49 | 55 |
| Campos que llegan mal a `evaluar` | 75 | **39** | 47 |
| Datos buenos que el Verificador rompe | 15 | 13 | 16 |
| Avisos sin dudas (no pasan por el Verificador) | 64 | **167** | 156 |
| Llamadas: Lector / Verificador / Decisor | 245 / 315 / 54 | 246 / **134** / 45 | 245 / 151 / 45 |
| Vueltas: relectura / reintento / consulta (rondas) | 7 / 93 / 24 | 8 / **36** / 15 | 7 / 42 / 15 |
| Tokens de entrada (todo el sistema) | 577 k | **368 k** | 731 k |
| Minutos (M4) | 65,6 | **42,6** | no comparable* |

\*Durante la corrida del control el Mac se suspendiÃ³ dos veces (casos `ht_13` y `ht_19`). Sin
esos dos casos, el control promedia ~210 s por caso, contra ~85 s de E4 y ~130 s de E3: el
prompt few-shot duplica la entrada del Lector y obliga a Ollama a usar 4.096 tokens de contexto.

**Lectura.**

1. *El ajuste hace lo que se buscaba.* Los errores que nacen en el Lector bajan de 162 a 22, y
   el resto del sistema lo nota: el Verificador recibe menos de la mitad de trabajo (315 â†’ 134
   llamadas), los reintentos bajan de 93 a 36 y la corrida tarda un tercio menos. Las respuestas
   exactas suben de 5/30 a 16/30 y los rechazos falsos bajan de 20 a 7. En los 11 casos donde E4
   y E3 difieren en `full_correct`, acierta E4.
2. *El control recupera la mayor parte de la mejora del Lector.* Con 8 ejemplos en el prompt,
   los errores del Lector bajan a 26. La pregunta de la pauta (Â¿quÃ© consiguen los pesos que el
   prompt no?) tiene una respuesta mÃ¡s chica que la comparaciÃ³n con la E3: **5 casos exactos
   mÃ¡s (16 vs 11, ninguno en contra, p = 0,06), 5 rechazos falsos menos, con la mitad de tokens
   de entrada y sin ampliar el contexto.** Con 30 casos los intervalos se solapan; la ventaja es
   consistente (5 a 0) pero no concluyente.
3. *Lo que no mejora.* `e1_strict` baja un caso (23 â†’ 22) y las aprobaciones indebidas suben de
   6 a 8. Las seis de la E3 siguen ahÃ­; las dos nuevas son de estacionamiento (secciÃ³n 7). Los
   errores de `anclar` (49) y los datos que rompe el Verificador (13) quedan casi iguales: eran
   el techo esperado y ahora son la mayor parte de lo que falla. Por fenÃ³meno, las ganancias estÃ¡n
   en mascotas sin polÃ­tica (5 â†’ 10 de 10, tambiÃ©n en el control), notaciÃ³n de dormitorios
   (14 â†’ 16 de 19) y jerga de montos (11 â†’ 13 de 14); la pÃ©rdida, en estacionamiento ambiguo
   (19 â†’ 17 de 24).

### RegresiÃ³n: avisos reales, `test` y `ood`

`hard_test` es el set donde la E3 fallaba. En los otros tres la E3 ya estaba cerca del techo, asÃ­
que aquÃ­ la pregunta es otra: Â¿el ajuste rompe algo que funcionaba? (`full_correct` Â· avisos bien
juzgados Â· aprobaciones indebidas Â· rechazos falsos.)

| Set | E1 | E2 | E3 | **E4** | Control | Piso |
|---|---|---|---|---|---|---|
| `real_e3` (20 casos, 80 avisos reales) | 0 Â· 59 Â· 17/75 Â· 4/5 | 18 Â· 78 Â· 0/75 Â· 2/5 | **20** Â· **80** Â· **0/75** Â· 0/5 | 19 Â· 79 Â· 1/75 Â· 0/5 | 19 Â· 79 Â· 1/75 Â· 0/5 | 15 Â· 75 Â· 0/75 Â· 5/5 |
| `ood` (12 casos, 70 avisos) | 0 Â· 40 Â· 16/49 Â· 14/21 | 7 Â· 67 Â· 0/49 Â· 3/21 | 10 Â· 68 Â· 0/49 Â· 2/21 | **11** Â· **69** Â· 0/49 Â· **1/21** | 10 Â· **69** Â· 0/49 Â· **1/21** | 0 Â· 49 Â· 0/49 Â· 21/21 |
| `test` (51 casos, 352 avisos) | 0 Â· 199 Â· 61/227 Â· 92/125 | 47 Â· 351 Â· 0/227 Â· 1/125 | 50 Â· 351 Â· 0/227 Â· 1/125 | **51** Â· **352** Â· 0/227 Â· **0/125** | **51** Â· **352** Â· 0/227 Â· **0/125** | 3 Â· 227 Â· 0/227 Â· 125/125 |

| Llamadas al Verificador | E3 | E4 | Control |
|---|---|---|---|
| `real_e3` | 89 | 77 | 81 |
| `ood` | 72 | **36** | 50 |
| `test` | 26 | 27 | 27 |

- **`test` y `ood` no empeoran:** E4 queda en 51/51 y 11/12, un caso mejor que la E3 en cada uno, y
  en `ood` el Verificador recibe la mitad de las llamadas. Las diferencias son de un caso: sirven
  para decir que no hay regresiÃ³n, no para decir que hay mejora.
- **En los avisos reales hay una regresiÃ³n de un aviso** (20/20 â†’ 19/20): `REAL-38` del caso
  `real_b1_008` se aprueba indebidamente, tanto en E4 como en el control. El Lector no es quien se
  equivoca; el detalle estÃ¡ en la secciÃ³n 7.
- Los minutos de estas corridas no se reportan: el Mac corriÃ³ a baterÃ­a y se suspendiÃ³ varias
  veces (`agents_ctrl_real_e3` y `agents_ft_test`). Los conteos de llamadas y de tokens no dependen
  de eso.

## 7. Caso de fallo: HT-0906, una aprobaciÃ³n indebida que la E3 no tenÃ­a

Traza: [`results/agents_ft_hard_test/ht_09.trace.jsonl`](../results/agents_ft_hard_test/ht_09.trace.jsonl),
pasos 28â€“30. La misma entrada en la E3: `results/agents_v2_hard_test/ht_09.trace.jsonl`, pasos 30â€“35.

> Â«Macul, 2D. UF 2.900. A 300 m del metro. Gatos sÃ­. **Estacionamiento: no; hay estacionamiento
> en calle.**Â»  El comprador exige estacionamiento.

| | E3 (Lector base) | E4 (Lector con LoRA) |
|---|---|---|
| Fragmento de dormitorios | `null` (no reconoce Â«2DÂ») | Â«2DÂ» âœ” |
| Fragmento de estacionamiento | Â«no; hay estacionamiento en calle.Â» | Â«Estacionamiento: noÂ» |
| `anclar` lee | dormitorios ?, estacionamiento **calle** | dormitorios 2, estacionamiento **propio**, sin duda |
| Camino | `anclar` marca dormitorios â†’ Verificador corrige a 2 con evidencia Â«2D.Â» â†’ `comprobar` acepta | ningÃºn campo con duda â†’ directo al Decisor |
| Veredicto | rechazado (correcto: estacionamiento en la calle) | **aprobado indebidamente** |

```bash
python3 -m agents.show results/agents_ft_hard_test/ht_09.trace.jsonl --aviso HT-0906 --roles
python3 -m agents.show results/agents_v2_hard_test/ht_09.trace.jsonl --aviso HT-0906 --roles
```

**Mecanismo.** El Lector ajustado arregla dormitorios (el fallo para el que se entrenÃ³), pero
corta el fragmento de estacionamiento en el punto y coma. Â«Estacionamiento: noÂ» es una copia
literal y razonable; el problema es que la herramienta `anclar` lee Â«Estacionamiento: noÂ» como
estacionamiento **propio** y no marca duda (con el fragmento completo lee Â«calleÂ»). Como el aviso
ya no tiene ningÃºn campo dudoso, no pasa por el Verificador y nadie lo revisa. En la E3 el mismo
aviso llegaba al Verificador por culpa de los dormitorios, y el error de estacionamiento nunca
aparecÃ­a.

La otra aprobaciÃ³n indebida nueva (HT-0107, Â«Estacionamiento: se puede arrendar uno en el
edificio por $45.000Â») tiene la misma forma: el Lector ajustado copia la etiqueta
Â«Estacionamiento:Â» y `anclar` la lee como propio. En los datos de entrenamiento hay 107
fragmentos que empiezan con Â«Estacionamiento:Â», todos con el valor completo (Â«no tieneÂ»,
Â«propioÂ», Â«solo visitasÂ»); ninguno con un Â«noÂ» seguido de una aclaraciÃ³n.

**QuÃ© enseÃ±a.** Es el mismo patrÃ³n que el caso de fallo de la E3 (HT-2708): arreglar un campo
destapa los errores silenciosos de otro. Con un Lector mejor, 103 avisos mÃ¡s se saltan al
Verificador (64 â†’ 167), y los errores que `anclar` comete sin marcar duda ya no tienen quiÃ©n los
vea. La correcciÃ³n no estÃ¡ en el Lector sino en la herramienta (que Â«Estacionamiento: noÂ» cuente
como negaciÃ³n o al menos como duda) y en los datos (fragmentos de estacionamiento con aclaraciÃ³n).
No se corrigiÃ³ nada: `hard_test` se corre una sola vez.

### Segundo caso, sobre un aviso real: REAL-38 (`real_b1_008`)

Trazas: [`results/agents_ft_real_e3/real_b1_008.trace.jsonl`](../results/agents_ft_real_e3/real_b1_008.trace.jsonl)
(pasos 18â€“22) y la misma entrada en la E3, `results/agents_v2_real_e3/real_b1_008.trace.jsonl`
(pasos 19â€“26).

> Â«Departamento en Santiago. 2D/2B. Precio: UF 2.490. Distancia estimada a la **estaciÃ³n** de
> metro Toesca: 200 m. [â€¦]Â»  El aviso no dice nada de estacionamiento y el comprador lo exige.

| | E3 (Lector base) | E4 (Lector con LoRA) |
|---|---|---|
| Comuna que lee `anclar` | Â«ventaÂ» (el Lector copiÃ³ la frase larga) | Â«SantiagoÂ» âœ” |
| Campos con duda | comuna y estacionamiento | solo estacionamiento |
| Verificador (base en los dos) | propone Â«200 m de ToescaÂ» y luego Â«propioÂ» con una frase que no habla del tema | propone Â«propioÂ» con evidencia Â«â€¦**estaciÃ³n** de metro Toesca: 200 mÂ» |
| `comprobar` | rechaza las dos | **acepta** |
| Veredicto | rechazado (correcto) | **aprobado indebidamente** |

```bash
python3 -m agents.show results/agents_ft_real_e3/real_b1_008.trace.jsonl --aviso REAL-38 --roles
python3 -m agents.show results/agents_v2_real_e3/real_b1_008.trace.jsonl --aviso REAL-38 --roles
```

**Mecanismo.** AquÃ­ el Lector ajustado lee *mejor* que el base y el sistema responde *peor*. Hay
dos defectos que ya estaban en la E3 y que el azar tapaba:

1. La herramienta decide si un texto Â«habla de estacionamientoÂ» con la expresiÃ³n `estac`, que
   tambiÃ©n calza con Â«**estac**iÃ³n de metroÂ». Por eso `dudas` manda al Verificador un aviso que no
   menciona estacionamiento, y por eso `comprobar` acepta como evidencia la frase del metro.
2. El Verificador (modelo base, sin ajustar) inventa Â«propioÂ» en vez de responder que el dato no
   estÃ¡.

En la E3 el Verificador recibÃ­a dos campos dudosos y su propuesta para estacionamiento venÃ­a con
una evidencia que `comprobar` rechazaba. Al arreglar la comuna, el mensaje que recibe el Verificador
cambia (un solo campo), su respuesta cambia, y esta vez cita la frase que pasa el filtro. El control
few-shot cae en lo mismo, paso por paso, asÃ­ que no es un efecto de los pesos sino de cambiar la
entrada de un agente que no se tocÃ³.

**QuÃ© enseÃ±a.** Ajustar un agente cambia lo que ven los demÃ¡s, y la evaluaciÃ³n tiene que ser del
sistema completo: a nivel del Lector este aviso es una mejora. El arreglo es de una lÃ­nea en la
herramienta (`estacionam` en vez de `estac`); no se aplicÃ³ porque cambiarÃ­a el sistema de la E3
despuÃ©s de ver los resultados de un set de evaluaciÃ³n.

## 8. Reproducir

Ver la secciÃ³n E4 del [README](../README.md#entregable-4-fine-tuning-del-lector). En corto:

```bash
python3 -m pytest tests -q                                       # sin Ollama ni red
bash scripts/run_e4.sh tablas                                    # todas las tablas desde results/ (sin modelo)
python3 -m agents.show results/agents_ft_hard_test/ht_09.trace.jsonl --aviso HT-0906 --roles   # caso de fallo
# con el adaptador publicado (ver README): base y ajustado sobre el mismo aviso
python3 -m agents.comparar --split hard_test --caso ht_09 --aviso HT-0906
bash scripts/run_e4.sh datos && bash scripts/run_e4.sh entrenar  # regenerar datos y reentrenar (~3,5 h en un M4)
```
